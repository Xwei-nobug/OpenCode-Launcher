## opencode 启动器 v1.1.4

### 变更

- **关闭启动器会一并结束所有 opencode 相关进程**：以前关窗口只退出界面，后台服务（`opencode.exe serve --service`）和它拉起的 pty daemon 会一直留在后台。现在关闭启动器（连同内置 Web 窗口）会结束：
  - 启动器打开的终端会话窗格/窗口；
  - `opencode.exe`（TUI 与后台服务）、`opencode2.exe`；
  - `~/.cache/opencode/bin` 与 `@opencode\cli` 下的 `opencode-pty` daemon 等进程。

### 修复

- **「关闭 opencode」补上此前漏杀的进程**：旧的 `taskkill /IM` 只按 `opencode.exe` / `opencode2.exe` 清扫，漏掉了 `opencode-pty.exe`；现在按进程名 + 安装路径统一扫描，pty daemon 不会再残留。

### 说明

- 通过更新器或卸载退出时不做这项清理，安装包不会被拖慢。
- 想关掉界面、留着会话继续跑，请最小化启动器而不是关闭它。

仅轻量版（Tauri）更新；桌面版（Electron）维持 v1.1.2。
