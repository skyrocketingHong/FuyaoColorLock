<p align="center"><a href="PRIVATE_DISPLAY_API.md">English</a> · 简体中文</p>

# 原生显示模式实现依据

复核日期：2026-10-29。本文把二进制静态证据、只读运行时探测和未实际触发的硬件写入分开记录。

## 背景与静态证据

公开的 [BetterDisplay CLI](https://raw.githubusercontent.com/waydabber/betterdisplaycli/main/betterdisplaycli.swift) 通过 `DistributedNotificationCenter` 发送 JSON 指令；其[命令文档](https://github.com/waydabber/BetterDisplay/wiki/Integration-features%2C-CLI)暴露了 `connectionMode`，真正的切换逻辑在 BetterDisplay 主程序内部。FuyaoColorLock 最早的提交（`cff69aa`）也是这样去调 BetterDisplay；后来去掉该依赖时，一直缺一条独立写入通道。

静态分析用的是官方 [BetterDisplay 5.1.1](https://github.com/waydabber/BetterDisplay/releases/tag/v5.1.1)（2026-10-06 发布；DMG SHA-256 为 `533ce08c91a02e0fdca2bc0e461404968ab18d32bbd9fd3314218e1a8d51c1de`，提取出的主程序 SHA-256 为 `682befb88bb5f199cb2568a4aa91ffc683c7e4141216eba72418a52512e0204e`）。全程未安装也未启动 BetterDisplay。

| ARM64 调用点 | 操作 |
| --- | --- |
| `0x100a89db8` | `+[CADisplay displays]` |
| `0x100a89ed8` | `displayId`，对应 CoreGraphics 显示器 ID |
| `0x100a8953c` | `availableModes` |
| `0x100a8b2c0` | `CADisplayMode.internalRepresentation`（64 位模式 ID） |
| `0x100a8b304` | `setCurrentMode:`，传入原生模式对象 |

找到这条 QuartzCore 路径后，之前“macOS 没有直接切模式的原生通道”的判断被推翻——当时只排查了 CGS、SLS 和 IOConnect，漏掉了 `CADisplay`。

## 只读运行时核对

用只读探针检查方法编码并在三台外接显示器上调用 getter：

- `setCurrentMode:` 的编码是 `v24@0:8@16`，没有返回值。
- 模式 ID、宽、高、位深返回无符号 64 位整数；刷新率返回 `Double`；色彩字段返回对象；VRR 和虚拟屏标志返回 `Bool`。
- 三台显示器的 `availableModes` 分别有 197、295、438 项；按当前分辨率、精确刷新率、HDR 和 VRR 筛选后，各自剩下 6、5、6 个兼容候选。

整个过程只读 getter 并核对 setter ABI，没有调用 setter，也不记录显示器名称、序列号或原始 EDID。

## 刷新 CADisplay 缓存

2026-10-29 的补充静态检查发现，BetterDisplay 在读模式或准备写入前都会显式调一次 `-[CADisplay update]`（同一 5.1.1 ARM64 二进制）：

| `update` 调用点 | 随后对同一显示器对象的操作 |
| --- | --- |
| `0x100a89530` | 先读 `availableModes`（`0x100a8953c`），再读 `currentMode`（`0x100a897b8`） |
| `0x100da53ec` | 读 `currentMode`（`0x100da5410`） |
| `0x100a889bc` | 调用模式设置辅助函数（`0x100a889cc`） |

selector stub `0x100ed3020` 解析到 `update`（本机编码 `v16@0:8`）。BetterDisplay 同时注册了 CoreGraphics 重配置回调，不单靠通知来刷新数据。

检查系统自身实现后确认：`currentMode` 读的是进程内缓存，只有内部 dirty 标志置位时才会触发 `CA::Display::Display::update()`。该函数会从显示服务拉取数据、解包模式列表、替换缓存里的 `ModeSet` 和当前模式并发送 KVO 通知。函数内未见直接切模式调用（间接 provider 和 MIG 路径未做穷尽审计）。内部偏移和标志位属于系统私有实现，FuyaoColorLock 不依赖它们作为 ABI 契约。

因此，桥接层现在在每次原生快照、确认回读和写入预检前，都会先校验签名再调用 `update`。一旦方法缺失或编码不符，直接拒绝本次快照，绝不拿旧缓存当新鲜数据展示。调用 `update` 不会请求切换显示模式。Objective-C mock 回归测试已覆盖当前模式与列表缓存过期、重复刷新，以及在读 getter 前拒绝缺失或错误签名的刷新方法，全程不触碰真实显示器 setter。

由于没有直接抓取运行中 GUI 进程的私有缓存，上述证据能确认缓存机制和此前漏掉的刷新步骤，但不能断言缓存是某一次恢复失败的唯一原因。真实模式切换和唤醒周期验收仍需单独验证。

## 独立实现

`CoreDisplayModes.swift` 动态解析 `CADisplay`、校验运行时 ABI 并读取原生模式对象，不包含任何 BetterDisplay 代码，也不依赖它运行。

每次写入前都会核对稳定的显示器身份、预期当前模式和刚刷新过的可用列表，只把唯一匹配的兼容原生对象交给 setter。能力缺失、CG ID 被复用或目标过期都会被直接拦下；原生切换与 EDID 安装共用同一个修改互斥门。

发出切换请求后，必须在 6 秒窗口内获得两次间隔 0.5 秒、字段完全一致的回读，才算系统确认；后续若发生漂移或断开，确认状态随即失效。这代表系统回读结果，不等同于对 HDMI 物理信号或面板色域的测量。

私有 API 可能随 macOS 升级发生变化，不支持的签名会自动退回只读。真实切换、视觉表现和 HDMI RGB Full Range 验收由人工完成。本地分析产物放在被 Git 忽略的 `build/research/` 中，不进应用包也不进仓库历史。
