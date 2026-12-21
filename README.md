# Windows 应用下载

适用于 Windows 11 x64。选中应用名称可查看使用说明。下载 ZIP 后先完整解压，再启动程序。

| 应用 | 用途 | Windows 下载 | 校验 |
| --- | --- | --- | --- |
| [双语同传](BilingualLive/) | 法语、英语实时字幕转简体中文，支持悬浮字幕和双栏阅读 | [下载 v1.0.0](https://raw.githubusercontent.com/ruyueque/app/main/BilingualLive/BilingualLive-Windows-x64.zip) | [SHA-256](BilingualLive/SHA256SUMS.txt) |
| [Red in Focus](Red-in-Focus/) | 桌面色差滤镜，支持预览和快捷键切换 | [下载 v1.3.3](https://raw.githubusercontent.com/ruyueque/app/main/Red-in-Focus/RedInFocus-1.3.3-win-x64.zip) | [SHA-256](Red-in-Focus/SHA256SUMS.txt) |

**使用前请注意**

- 双语同传首次运行需要联网配置环境。GPT 模式通过本人登录的 Codex 发送定稿字幕到 OpenAI，并消耗账号额度。请先确认有权记录和处理相应内容。
- Red in Focus 在本机处理捕获的桌面图像。它是一款显示工具，请勿用作诊断或治疗。
- 两款程序均未签名。可以在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 .\文件名.zip`，对照各自的校验文件。

本仓库公开提供编译好的程序与使用说明。应用源码不公开。第三方组件适用各自的许可。
