# FuyaoColorLock 项目规则

按下列主题先读[专项约定](agent-guides/topics.md)相关二级节，含调用方、测试和构包。真实写入必须符合现有显式授权和身份校验，原生模式与 EDID 共用 DisplayMutationGate。自动测试用隔离替身、临时目录和非特权模式，不写真实设置。
- 原生模式、切换、回读与恢复
- 锁定、唤醒与重连
- 设备身份、数据来源与 EDID 匹配
- EDID override、安装及恢复
- 面板、自动选屏和外观

## 版本号与升级规则
Verify baseline, batch & repo exceptions. Explicit target wins. Unpadded decimal Y.M.P. New Y=(target year+1)%100. Existing Y changes only by explicit annual/target request. Annual +1 resets M,P. Judge maturity, cumulative unreleased behavior, architecture/data compatibility, impact, risk & checks, never counts/labels.
M: present reviewable changes, old/new, basis & impact. Ask unless preapproved. Only with approval M+1,P=0. Pending: continue authorized work without bump or patch substitution. Small deliverable fix: auto P+1. Highest bump once/batch, higher fields unchanged, 9→10. No bumps for builds, retries, commits or non-product changes.
Sync manifests/locks via canonical tools. Flag conflicting automation, never bypass approval. Keep build counters/trains, versionCode, protocol/API, content and dependency versions independent. Align new release titles/commits/logs and tags. Display may omit only zero P. Preserve history. Report before/after or unchanged, authority/rationale & verification.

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

- 项目许可证为 GNU Affero General Public License v3.0（`AGPL-3.0-only`）；根目录 `LICENSE` 保留完整原文，中英文 README 许可声明保持一致。
- 产品版本遵循本文件“版本号与升级规则”；已记录版本基线为 1.0，`CFBundleVersion` 单调递增，已记录构建号为 7；版本判断与构建计数分别维护。
- 每个已验证阶段建立范围明确的英文 Conventional Commit；默认不 push、不发布 Release，不提交 build、反编二进制、日志或真实设备数据。

Public-safe rules only: relative paths, sanitized examples. Keep personal settings, credentials, device IDs, internal endpoints and ops notes out. Check diff and references before commit. Preserve safety checks.
