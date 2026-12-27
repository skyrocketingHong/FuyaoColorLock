<p align="center"><a href="README.md">English</a> · 简体中文</p>

<h1 align="center">Fuyao Color Lock</h1>

<p align="center">
  原生 macOS 菜单栏工具，用来查看和切换外接显示器的连接格式。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-13.0%2B-000000?logo=macos" alt="macOS 13.0+">
  <img src="https://img.shields.io/badge/version-27.0.1-4F6B00" alt="版本 27.0.1">
  <img src="https://img.shields.io/badge/Swift-6-FA7343?logo=swift&amp;logoColor=white" alt="Swift 6">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue" alt="AGPL-3.0"></a>
</p>

Fuyao Color Lock 读取 macOS 上外接显示器的实时连接模式，并通过系统原生显示 API 切换支持的色彩格式，不需要安装 BetterDisplay。弹出面板把当前实时模式、驱动上报的能力表和 macOS WindowServer 历史记录分开展示，方便区分真正生效的状态。

只有与当前分辨率、刷新率、HDR 和 VRR 状态一致的原生模式可以切换，其余项目只读展示。切换成功以系统连续两次回读一致为准，代表系统层面确认，不等同于对 HDMI 物理信号或面板色域的实测。应用不修改 ICC 描述文件，也只会在你明确开启某台显示器的模式锁定时才自动恢复格式。

## 功能

- **跟屏定位的菜单栏面板**：在哪台外接显示器上点菜单栏图标，就自动展示那台屏幕的信息；面板固定外框、内部滚动。想看别的屏幕时，用右上角“其他显示器”切换，不会改任何显示设置。
- **原生切换连接格式**：通过 QuartzCore 的 `CADisplay` 和完整 64 位模式 ID 切换兼容格式（例如从 YCbCr 或 RGB Limited 切到 RGB Full），并做回读确认。
- **按屏独立锁定**：开启后在唤醒、重连或格式漂移时自动恢复已保存目标（前提是时序仍兼容）；未锁定的显示器在刷新时严格只读。
- **可选“优先使用 RGB”EDID 覆盖**：支持改写预览、导出 plist、通过 macOS 管理员授权安装（自动备份原文件）以及一键还原。
- **零第三方依赖**：全部基于 AppKit、SwiftUI、CoreGraphics、IORegistry、QuartzCore 与 ServiceManagement 实现，内置简体中文和英语。

## 环境要求与构建

需要 Apple Silicon Mac、macOS 13.0 及以上，以及通过 `xcode-select` 或 `DEVELOPER_DIR` 指定好的 Xcode 工具链。打包时写入版本信息和运行可选的 EDID 脚本需要 Python 3，应用运行时不依赖 Python。

```bash
scripts/build-app.sh
open build/FuyaoColorLock.app
```

`scripts/build-app.sh` 通过 `xcrun` 调用当前 SDK（已用 macOS SDK 27.2 与 Swift 6.4.2 验证），构建优化后的 `arm64` 应用（版本 `27.0.1`），校验 ad hoc 签名通过后才会替换旧包。应用未公证。较新 macOS 会启用原生玻璃控件，macOS 13 自动回退到兼容控件。

默认构建正式渠道。运行 `FUYAO_BUILD_PHASE=beta scripts/build-app.sh` 可生成支持调试的 `build/FuyaoColorLock Beta.app`，并在同一目录保留对应的 `.dSYM` 符号包。Beta 保留 Swift 的 `DEBUG` 编译条件。Beta 的包名以 `.beta` 结尾，构建号在 Build Train 后加 9。

运行 `python3 scripts/stamp-build.py --lint` 可预览两个渠道的版本和构建号。M 从 0 起依次对应 A、B、C，Z 之后是 AA。补丁保留原字母，Beta 沿用上次正式版本。发布前取全正式标签，执行 `python3 scripts/stamp-build.py --release`。基线、字母或计数不符时，先核对上一正式包的 `Info.plist`。

## 快速上手

1. **切换格式**：在目标外接屏幕上点开菜单栏图标，核对“色彩模式”，在“切换模式”里点目标格式旁的“应用”。屏幕可能会黑一两秒，等提示“系统回读已确认。”即可。
2. **开启锁定**：确认当前模式无误后，打开该屏的“锁定色彩模式”并保持应用运行（需要开机自启可在“应用设置”里打开“登录时启动”）。关闭开关只会停掉自动恢复，不会改动当前显示模式。
3. **可选 EDID 覆盖**：在“安装配置”里用“优先使用 RGB”导出预览、备份并安装，或恢复原文件；安装和恢复后都需要重新插拔显示器。也可以用命令行只生成文件、不直接安装：

```bash
python3 scripts/patch-edid.py --name "你的显示器名称" --outdir build/edid-override
```

面板各项字段含义、模式锁定的唤醒与退避逻辑、EDID 改写范围以及手动核验命令（`log show`、`system_profiler`、显示器 OSD、`plutil -lint`），见[使用与验证指南](docs/GUIDE_ZH.md)。

## 架构与仓库结构

界面由 AppKit `NSPopover` 承载 SwiftUI 内容。CoreGraphics 枚举显示器，IORegistry 提供时序表和 EDID，SkyLight 与 CoreDisplay 关联 framebuffer 和历史记录，QuartzCore 私有 `CADisplay` / `CADisplayMode` 负责实时读取和切换。每次操作前都会校验运行时 ABI 并刷新原生模式列表，不支持的接口保持只读。

| 路径 | 说明 |
| --- | --- |
| `Sources/FuyaoColorLock/` | 显示器目录、原生模式桥接、模式锁定、EDID 改写、设置与界面 |
| `Resources/` | `Info.plist` 与中英文本地化文案 |
| `scripts/build-app.sh` | 本地构建 `arm64` Beta 与正式版应用并校验 ad hoc 签名 |
| `scripts/test.sh` | 全部离线回归测试入口 |
| `scripts/patch-edid.py` | 可选的命令行 EDID override 生成工具 |
| `Tests/` | Swift 与 Python 离线回归用例及样本 |
| `docs/` | 使用指南、私有 API 调研依据与验证报告 |

## 相关文档

- [使用与验证指南](docs/GUIDE_ZH.md)（[English](docs/GUIDE.md)）——面板解读、模式锁定规则、EDID 覆盖说明及手动核验步骤
- [原生显示模式实现依据](docs/PRIVATE_DISPLAY_API_ZH.md)（[English](docs/PRIVATE_DISPLAY_API.md)）——`CADisplay` 静态与运行时证据、缓存刷新和安全校验
- [验证与验收](docs/VALIDATION_ZH.md)（[English](docs/VALIDATION.md)）——已完成的自动检查、实现复核与人工验收清单

## 隐私与许可

所有显示器信息与偏好只保存在本机，不上传任何设备标识。EDID 导出和安装只响应你的明确操作，管理员授权由 macOS 处理，原文件备份放在 override 目录旁的 `.FuyaoColorLock` 里。

项目遵循 [AGPL-3.0](LICENSE)（`AGPL-3.0-only`）开源许可。

## AI 辅助开发

本项目在开发过程中使用生成式 AI 协助编码。

[![Vibe PR](https://raw.githubusercontent.com/fenxer/llm-things/main/stickers/vibe-pr.svg)](https://github.com/fenxer/llm-things/blob/main/stickers/vibe-pr.svg)
