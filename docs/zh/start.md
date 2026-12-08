# 快速上手

所有对话都在 ChatGPT 中进行。你在 ChatGPT 里发送消息、查看回复。ChatGPT 调用 DeskChatGPT 时，DeskChatGPT 按本机权限执行任务，并把工具结果返回给 ChatGPT。

目录访问权限在 DeskChatGPT 中管理。「操作记录」可以查看本机执行了哪些操作，完整对话在 ChatGPT 中查看。

## 1. 安装并启动

从 [最新发布页](https://github.com/jiangxinlei/DeskChatGPT/releases/latest) 下载与你的 Mac 芯片匹配的 DMG。系统需要 macOS 26 或更新版本。将 DeskChatGPT.app 拖到「应用程序」并打开。安装包使用本地证书签名，未经 Apple 公证，首次打开时可能出现 macOS 安全提示。发布页列出了校验值和已完成的测试。

## 2. 创建 Tunnel 与受限运行密钥

1. 打开 [OpenAI Platform → Tunnels](https://platform.openai.com/settings/organization/tunnels)，选择所属组织并创建 Tunnel，关联 ChatGPT 工作区。
2. 复制 `tunnel_` 开头的 Tunnel ID。
3. 在 [OpenAI Platform → API keys](https://platform.openai.com/settings/organization/api-keys) 创建只具备 **Tunnels → Read + Use** 的运行密钥。不要发到聊天里。

## 3. 在 App 中连接电脑

进入「连接设置」，填写 Tunnel ID 并选择连接；运行密钥只在 Mac 原生确认窗口输入。勾选「记住密钥」后，App 将其加密保存并由 macOS 钥匙串保护。确认显示「电脑已连接」。

## 4. 在 ChatGPT 安装自定义 MCP 工具

打开 [ChatGPT 插件设置](https://chatgpt.com/plugins)，在关联工作区添加自定义 MCP 服务器。名称填写 DeskChatGPT，连接方式选择 Tunnel，使用同一 Tunnel ID；本机授权仍由 DeskChatGPT 管理。之后在 Chat 模式通过 `@` 选择该工具。

## 5. 添加目录

在「工作台」点击「添加目录」，选择一个**没有敏感内容的测试文件夹**，再在 Mac 上确认授权。新目录默认是「直接读写」，授权后可直接创建、修改、移动和删除文件。若只需读取，在「管理权限」中选择「关闭修改权限」。

## 6. 首次读取与修改

可在测试目录创建一个 `README.md`，然后在 ChatGPT 中发送：

> 使用 DeskChatGPT 读取测试文件夹里的 README.md，并把内容显示给我。

接着可以请 ChatGPT 修改测试文件，再到「操作记录」查看结果。直接读写模式下，修改无需再次确认。删除的文件不会进入废纸篓。

## 7. 查看结果与撤销授权

在「操作记录」检查改动和回执；在工作台找到目录，使用「管理权限」调整读写权限或「停止访问此目录」。如需停止 Tunnel，在「连接设置」操作。终端、浏览器、桌面权限是独立开关，不能用目录授权代替。

详细规则见 [授权与安全](safety.md) 和 [数据与隐私](privacy.md)。

## 安装 Chrome 扩展

DeskChatGPT 的独立浏览器会打开新会话，使用独立的 Cookie 和登录状态，无需安装扩展。Chrome 扩展用于操作日常 Chrome 已打开的标签页，并沿用该标签页的登录状态。

以下步骤需要 DeskChatGPT v0.5.1、Chrome 扩展 0.4.0 和 Chrome 116 或更新版本。

1. 下载 `DeskChatGPT-Browser-0.4.0.zip`，解压到固定位置。[v0.5.1 发布页](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.5.1)
2. 在 DeskChatGPT 的「连接设置」打开「安装 Chrome 扩展」，点「注册本机连接」，并确认该连接的「浏览器」权限已开启。
3. 在 Chrome 打开 `chrome://extensions`，开启「开发者模式」，点「加载已解压的扩展程序」，选择含 `manifest.json` 的解压目录。
4. 在 ChatGPT 的 Chat 模式选择 DeskChatGPT，指明要操作的 Chrome 标签页。扩展会自动发现符合网站访问权限的已加载页面，无需逐页点击工具栏图标。

ChatGPT 可以切换标签页、读取内容、点击、输入、在同一站点内导航及截图。扩展安装时会请求网站访问权限，页面文字和截图可能作为工具结果发送给 ChatGPT。右键扩展图标可停止操作当前标签页。在 DeskChatGPT 的「连接设置」关闭「浏览器」，可撤销当前连接的浏览器访问。
