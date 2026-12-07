# Getting started

All conversations take place in ChatGPT, where you send messages and read replies. When ChatGPT calls DeskChatGPT, it runs the task within the permissions set on your Mac and returns the tool result to ChatGPT.

In DeskChatGPT, you manage folder access. Activity shows the operations performed on your Mac. You can view the full conversation in ChatGPT.

## 1. Install and open DeskChatGPT

Download the DMG for your Mac from the [latest release](https://github.com/jiangxinlei/DeskChatGPT/releases/latest). It requires macOS 26 or later. Drag DeskChatGPT.app into Applications and open it. The installers use a local signing certificate and lack Apple notarization, so macOS may show a security prompt. The release page includes checksums and test results.

## 2. Create a Tunnel and limited runtime key

1. In [OpenAI Platform → Tunnels](https://platform.openai.com/settings/organization/tunnels), create a Tunnel and associate it with the correct ChatGPT workspace.
2. Copy the identifier beginning with `tunnel_`.
3. In [OpenAI Platform → API keys](https://platform.openai.com/settings/organization/api-keys), create a restricted key with only **Tunnels → Read + Use**. Never paste it into chat.

## 3. Connect your Mac

Open Connection settings and enter the Tunnel ID. Paste the runtime key only into the native Mac prompt. If you choose to remember it, the app protects the saved encrypted value with macOS Keychain. Continue once the connection status says the computer is connected.

## 4. Install your custom MCP tool in ChatGPT

Open [ChatGPT Plugins](https://chatgpt.com/plugins) in the associated workspace. Add a custom MCP server called DeskChatGPT, select the Tunnel connection and the same Tunnel ID. Local folder and write access are still controlled by the Mac app. Choose the tool in Chat mode using `@`.

## 5. Authorize a folder

In Workbench, choose Add folder, select a disposable test directory without sensitive data, and confirm on your Mac. New folders have direct read/write access by default, allowing files to be created, edited, moved, and deleted. To allow reads only, choose **Disable write access** under **Manage permissions**.

## 6. Read and edit a test file

Create `README.md` in your test folder and ask:

> Use DeskChatGPT to read README.md from my test folder and show me its contents.

Ask ChatGPT to edit the test file and check the result in Activity. Direct read/write access lets edits proceed without another confirmation. Deleted files do not go to Trash.

## 7. Review activity and revoke access

Use Activity to inspect operations and outcomes. In Workbench, adjust or remove folder permissions. Connection, terminal, browser, and desktop capabilities are managed separately.

See [Permissions and security](safety.md) and [Data and privacy](privacy.md) for limitations.

## Install the Chrome extension

DeskChatGPT’s isolated browser starts a fresh session with its own cookies and sign-in state and works without the extension. The Chrome extension introduced in v0.5.0 works with existing tabs in your usual Chrome session and uses their current sign-in state.

To install the extension, you need DeskChatGPT v0.5.0 or later and Chrome 116 or later.

1. Download `DeskChatGPT-Browser-0.3.0.zip` from the [v0.5.0 release](https://github.com/jiangxinlei/DeskChatGPT/releases/tag/v0.5.0) and extract it to a folder you can keep.
2. In DeskChatGPT, open **Connection settings → Install Chrome extension**, choose **Register local connection**, and make sure **Browser** access is enabled for that connection.
3. In Chrome, open `chrome://extensions`, turn on **Developer mode**, and choose **Load unpacked**. Select the extracted folder containing `manifest.json`.
4. Click the DeskChatGPT toolbar icon on each tab you want to authorize. Right-click the icon to stop control of that tab.

ChatGPT can switch between authorized tabs, read page contents, click, type, navigate within the same origin, and take screenshots. Page text and screenshots may be returned to ChatGPT as tool results.
