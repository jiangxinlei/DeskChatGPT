# 更新日志

## [v0.5.1](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.5.1)

### 改进

- Chrome 扩展 0.4.0 自动发现符合网站访问权限的已加载标签页，切换、读取和操作标签页无需逐页点击扩展图标。
- 支持同时登记更多 Chrome 标签页，修复已有标签页较多时，部分页面因 12 个登记名额已满而无法使用的问题。
- 保留当前连接的「浏览器」权限开关，并支持通过扩展菜单停止操作单个标签页。

### 安装包

- 同一发布页提供 Apple 芯片和 Intel 版 DMG、Chrome 扩展 ZIP 及 SHA-256 校验文件。

## [v0.5.0](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.5.0)

### 新增

- Chrome 扩展支持切换已授权的现有标签页，读取页面、点击、输入、同源导航和截图。
- DeskChatGPT 菜单新增「检查更新」，发现新版本时可打开 GitHub 发布页。

### 修复

- 修复从菜单刷新界面后可能出现白屏的问题。
- Chrome 扩展安装弹窗提供发布页下载入口和「注册本机连接」，移除 App 内部目录路径。

### 安装包

- Apple 芯片 DMG、Intel DMG、Chrome 扩展 ZIP 和 SHA-256 校验文件在同一个发布页。扩展需要 Chrome 116 或更新版本，下载后通过开发者模式加载解压目录。

## [v0.4.9](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.9)

### 修复

- 连接前后保留同一行输入框和按钮，减少状态切换时的闪动。短时探测失败时保留已确认的连接状态。窗口隐藏后暂停页面轮询，后台继续检查 Tunnel。
- 原生终端的风险说明移入 App，选择继续后由 macOS 验证身份。修复进程组已退出时可能误报清理失败的问题，保留当前任务的清理检查和历史记录核对。
- 新增目录默认直接读写。权限菜单移除逐项确认选项，已有目录保留原授权。取消添加目录时直接返回，目录身份变化时提示如何重新授权。
- 清理本机操作记录和截图各使用一次 App 内确认，广告图片四周增加 12 px 内边距。

### 安装包

- 提供 macOS 26 及以上的 Apple 芯片版和 Intel 版 DMG、SHA-256 校验文件、中英文 EULA 和第三方组件许可证。两份安装包均采用本地临时签名，未经 Apple 公证。

## [v0.4.8](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.8)

### 修复

- Tunnel 启动及重连时，自动读取 macOS 为 OpenAI 控制面选择的代理。支持直连及手动配置的 HTTP CONNECT 代理。
- 连接诊断摘要会显示控制面使用系统代理还是直连，并提示解析失败或不受支持的代理配置。

### 安装包

- 提供 macOS 26 及以上的 Apple 芯片版和 Intel 版 DMG、SHA-256 校验文件、中英文 EULA 和第三方组件许可证。两份安装包均使用本机证书签名，未经 Apple 公证。

## [v0.4.7](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.7)

### 修复

- 修复历史任务清理未确认或服务中断的记录阻塞原生执行模式切换的问题。DeskChatGPT 保留历史记录，并在 Mac 上提示风险，确认后可继续切换。
- 本次切换涉及的任务清理未确认时，仍阻止切换。确认期间如果历史清理状态发生变化，需要重新确认。

### 安装包

- 提供 macOS 26 及以上的 Apple Silicon 和 Intel DMG、SHA-256 校验文件、中英文 EULA 和第三方组件许可证。两份安装包均使用本地证书签名，未经 Apple 公证。

## [v0.4.6](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.6)

### 更新

- 「连接设置 → 终端与 Git → 执行模式」新增原生执行，供 SwiftPM、Xcode 等需要自行启用沙箱的工具使用。默认使用受保护执行，原生执行需要在 Mac 上确认身份，仅对当前连接和服务会话生效。
- 终端任务详情可显示活跃任务及当前可见子进程的内存占用。关闭任务所属上下文或撤销目录授权时，DeskChatGPT 会停止相关任务，并报告清理未确认的情况。

### 安装包

- 提供 macOS 26 及以上的 Apple Silicon 和 Intel DMG、SHA-256 校验文件、中英文 EULA 和第三方组件许可证。两份安装包均使用本地证书签名，未经 Apple 公证。

## [v0.4.5](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.5)

### 修复

- 修复 Tunnel 客户端意外退出后，先前发起的连接检查可能取消自动重连的问题。
- 连接检查会区分本机服务无响应和远端轮询停滞，避免仅因诊断数据暂时不可用就将连接标为中断。
- 自动重连前再次检查 Tunnel，避免重启已经自行恢复的连接。

### 安装包

- 提供 macOS 26 及以上的 Apple Silicon 和 Intel DMG，以及 SHA-256 校验文件。两个安装包均使用本地证书签名，未经 Apple 公证。
- Apple 芯片版通过本机桌面回归。Intel 版在 Rosetta 下完成同一组桌面操作约需 99 秒，超过测试默认的 60 秒时限，延长等待后全部断言通过。Intel 实机及 Mac 睡眠唤醒后连回原 Tunnel 仍待验证。

## [v0.4.4](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.4)

### 修复

- 修正 Tunnel 连接状态和诊断时间，准确显示最近一次成功连接的时间。
- 调整睡眠唤醒后的连接恢复判断，避免检查间隔过长时反复重置失败计数。
- 合并界面和后台的重复连接检查，避免重复计数和重复触发恢复。

### 安装包

- 提供 macOS 26 及以上的 Apple Silicon 和 Intel DMG，以及 SHA-256 校验文件。
- 两份镜像均使用本地证书签名，包含中英文 EULA 和第三方组件许可证，未经 Apple 公证。
- Apple 芯片版通过本机桌面回归，Intel 版通过 Rosetta 桌面回归。Intel 实机和 Mac 实际睡眠唤醒后的连接恢复仍待验证。

## [v0.4.3](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.4.3)

### 功能
- 在 ChatGPT 对话中使用经过授权的本机文件、终端与 Git、独立浏览器和 macOS 桌面工具。
- 目录支持只读、逐项确认和直接读写；记录任务状态、变更回执与适用的恢复操作。
- 支持为不同 Mac 配置独立 Tunnel，并在 ChatGPT 中选择目标电脑。
- 提供中英文界面、使用文档和通过 `ads.json` 配置的广告位。

### 改进
- 优化 Tunnel 连接监测、异常恢复和原生桌面授权体验。
- 发布 macOS Apple Silicon 与 Intel x64 安装包及 SHA-256 校验文件。
- 空广告位支持手形光标，点击打开 [Canofold](https://canofold.dev/)。

安装包完整性检查不代表全部实机、权限和 ChatGPT 端到端验收已通过；实际发布内容以对应 GitHub Release 为准。
