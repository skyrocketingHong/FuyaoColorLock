# FuyaoColorLock 项目规则

按下列主题先读[专项约定](agent-guides/topics.md)相关二级节，含调用方、测试和构包。真实写入必须符合现有显式授权和身份校验，原生模式与 EDID 共用 DisplayMutationGate。自动测试用隔离替身、临时目录和非特权模式，不写真实设置。
- 原生模式、切换、回读与恢复
- 锁定、唤醒与重连
- 设备身份、数据来源与 EDID 匹配
- EDID override、安装及恢复
- 面板、自动选屏和外观

## 版本号与升级规则
- 核对最近正式发布、当前批次、指定目标、冻结与项目特例。声明公开 API，按 [SemVer 2.0.0](https://semver.org/) 校验 `Y.M.P[-预发布][+元数据]`，首段改用年度，首个稳定版确立公开 API。沿用传统 SemVer 的项目以 0.y.z 为初期开发，1.0.0 确立公开 API。新建或获准换年按目标发布日期取 Y，1–5 月取当年末两位，6–12 月取次年末两位。既有 Y 仅明确换年或指定目标才改，换年清零 M、P。破坏兼容须说明影响与迁移方案，确认新年度或保持兼容，不得降作 M/P。
- 三段非负十进制，不补零、不进位。后缀由非空标识以点分隔，仅含 ASCII 字母、数字、连字符，纯数字预发布段禁前导零。三段逐项按数值比较，同版本预发布低于正式，预发布逐段比较，数字按值且低于非数字，其余按 ASCII，同前缀段多者高，忽略元数据。仅无后缀的展示值逐级省略末尾零段，至少保留 Y。已发布内容不可覆盖。
- 按成熟度、累计未发布行为变化、架构与数据兼容性、影响、风险及验证定级，不按数量或标签。每批只升最高一级一次。兼容新增或弃用公开功能升 M，重大内部改进可提议升 M。先给可审查变更、前后版本、依据与影响，获准才 M+1、P 清零。已授权不重问，待批继续授权工作，保持原版，禁改升 P。仅兼容修复在发版或获准升版时自动 P+1。提交、构建、重试及非产品改动不触发升版。
- 发布后未要求发版或升版，修复、开发及提交只推进适用的构建编号。上次正式 Build Train T、序号 r，后续第 k 批（从 1 起，同批只计一次）n=r+k−1。Beta 的 Build Number 拼接 T、标记 9、n。正式版去标记，升 P 沿用 T 和 n（至少 r+1），升 M 字母递增（Z 后 AA），换年数字加一并回到 A，升 M 或换年序号为 n−r+1（至少 1）。
- 按渠道识别标记，不凭数字含 9 判断。Beta 用独立包名后缀 `.beta` 和应用名后缀 ` Beta`，仅替换 Debug 对外名称，保留调试能力、诊断与签名隔离。末版 Beta 和正式版使用同一份业务源码，正式版关闭调试。Android versionCode 后缀对应构建号数字部分（含 Beta 标记 9），同包递增，跨包不强求递增。
- 用项目权威工具同步清单、锁与派生文件，核对新发布标题、日志、提交与标签。项目特例优先，自动化冲突先说明。协议、API、数据、内容与依赖版本独立。交代前后版本或未改、依据与验证。

## 定位和边界

- 仓库和目录名为 `FuyaoColorLock`，应用名称为 **Fuyao Color Lock**。这是原生 macOS 菜单栏工具，用于查看和显式设置外接显示器连接格式，不是 ICC 校色或面板色域测量工具。
- 保持零第三方运行时依赖，使用 AppKit、SwiftUI、CoreGraphics、IOKit、QuartzCore、ServiceManagement 和系统工具。不要求安装或运行 BetterDisplay。
- 显示器事件、唤醒、启动和轮询默认只刷新数据；仅当用户明确开启某台显示器的模式锁定后，才允许自动恢复其已保存目标。未开启锁定时，真实显示设置只响应明确的应用或 EDID 安装操作。
- 不支持实际应用的格式和规格继续展示，但不能提供可点击的应用动作；不得把保存偏好、驱动支持列表或历史记录称为应用成功。

- UI 和真实显示器切换的视觉验收由用户完成，默认不启动应用、截图或更改实际显示设置。

## 构建和验证

- `scripts/build-app.sh` 生成 `build/FuyaoColorLock.app`，arm64、macOS 13.0 起；工具路径通过 `xcrun` 动态解析。构建先完成暂存包及 ad hoc 签名校验，再替换旧产物。
- 链接时显式分开最低系统版本和当前 SDK 版本，最低版本读取 `LSMinimumSystemVersion`，SDK 读取 `xcrun --show-sdk-version`。本工具链仅传 `swiftc -sdk` 会把 Mach-O 的 SDK 标记退回部署版本；修改构建流程后检查 `LC_BUILD_VERSION`，不能把最低 macOS 13 误当成 SDK 版本。
- 应用可能直接从 `build/` 运行；重建磁盘上的包不会更新已加载的旧进程。用户要求替换运行版本时，核对进程路径和启动时间，正常退出后从已验证的新包重启，并确认新 PID 和启动完成状态；不能仅凭磁盘上的版本号判断运行版本。
- `scripts/test.sh` 聚合离线回归；改动范围小且已有有效检查时不重复完整套件。修改枚举后额外执行只读目录探测，输出仅包含匿名计数和必要技术规格。
- 修改 EDID 算法后校验完整扩展、DTD、checksum 和 plist；Swift 与 Python 对相同合成数据应输出相同字节。安装恢复测试只能指向临时目录。
- 详细验证边界和人工验收步骤维护在 `docs/VALIDATION.md` 与 `docs/VALIDATION_ZH.md`。构建通过不代表真实模式切换、管理员授权或物理 HDMI 输出已验收。

## 版本和发布

- M 从 0 起依次对应 A、B、C 至 Z、AA，P 不换 Train。发布后首批把上次正式版本、完整构建号和数字计数写入 `FuyaoBuildBaseline`，同批复用计数。用 `python3 scripts/stamp-build.py --lint` 预检两渠道，发版前取全正式标签并执行 `--release`，签名后用 `--verify <包内 Info.plist>` 核对实际渠道。

- 项目许可证为 GNU Affero General Public License v3.0（`AGPL-3.0-only`）；根目录 `LICENSE` 保留完整原文，中英文 README 许可声明保持一致。
- 独立 macOS 应用以 `Resources/Info.plist` 为源。用 `CFBundleShortVersionString` 保存 Y.M.P，`CFBundleVersion` 为每批递增的 Apple 数字编号，`FuyaoBuildBaseline` 按版本、Build Number、平台计数记录发布或迁移基线。新一批更新计数，重建同批或切换渠道不重复计数。
- 用 `FUYAO_BUILD_PHASE=beta scripts/build-app.sh` 或 `FUYAO_BUILD_PHASE=release scripts/build-app.sh`（默认正式渠道）。两者共用业务源码，Beta 使用 `-Onone -g -D DEBUG`，符号包与应用并列，正式版使用 `-O`。`scripts/stamp-build.py` 在签名前更新暂存 Info.plist 的 `FuyaoBuildTrain`、标识和名称。核验两个包的独立身份、版本、构建号、架构和签名。迁移到新应用时替换品牌、正式包名及基线。
- 每个已验证阶段建立范围明确的英文 Conventional Commit；默认不 push、不发布 Release，不提交 build、反编二进制、日志或真实设备数据。

Public-safe rules only: relative paths, sanitized examples. Keep personal settings, credentials, device IDs, internal endpoints and ops notes out. Check diff and references before commit. Preserve safety checks.
