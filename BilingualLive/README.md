# 双语同传 · Bilingual Live

Windows 11 实时双语字幕工具。把法语或英语系统字幕翻译成简体中文，适合视频、讲座、会议和日常对话。默认法语，可切换英语，也可以只记录原文。

[下载 Windows x64 版](https://raw.githubusercontent.com/ruyueque/app/main/BilingualLive/BilingualLive-Windows-x64.zip) · [SHA-256](https://github.com/ruyueque/app/blob/main/BilingualLive/SHA256SUMS.txt) · [全部应用](https://github.com/ruyueque/app)

## 第一次使用

1. 使用 **Windows 11 22H2 或更新版本，Intel 或 AMD x64**。请完整解压 ZIP 到普通文件夹，双击 **BilingualLive.exe**。安装包未签名，运行前请核对发布页的 SHA-256。
2. 确认安装提示。首次需要联网从 GitHub 和 PyPI 下载 uv、Python 和界面依赖，约 120 MB。它们安装在当前用户的 `%LOCALAPPDATA%\BilingualLive\v1`。不需要预装 Python。以后从同一文件夹双击启动即可。可右键将启动器固定到开始菜单。
3. 按 **Win + Ctrl + L** 打开 [Windows 实时字幕](https://support.microsoft.com/windows/use-live-captions-to-better-understand-audio-b52da59c-14b8-4031-aeeb-f6a47e6055df)。首次使用时，按 Windows 提示安装语音语言包。选择法语或英语并确认系统窗口已经显示原文。需要采集麦克风时，在系统字幕中自行启用。
4. 选择原文语言、引擎和保存目录。使用 **GPT** 前，先安装 [Codex](https://openai.com/codex/) 并用自己的 ChatGPT 账号登录。可以先选 **只存原文** 试用，无需账号。点 **开始翻译** 才会开始读取系统字幕。
5. 点 **结束会话** 后，在保存位置查看原文和译文。默认位置为用户主目录下的 `Documents\双语同传`。通过 **打开记录** 重读历史内容。

## 显示与操作

| 场景 | 操作 |
| --- | --- |
| 边看视频边读字幕 | 在阅读页按 Ctrl + Shift + S 切换到悬浮字幕，双击字幕返回 |
| 防止鼠标误触 | 开启点击穿透，按 Ctrl + Alt + B 恢复 |
| 查找与复制 | 在阅读页用 Ctrl + F 查找，选中单元格后按 Ctrl + C 复制 |
| 连续发言 | 程序根据标点、停顿和短语边界分段，按原文顺序展示译文 |

## 隐私和使用条件

- 本应用读取 Windows 实时字幕窗口。系统字幕可能包含其他应用的声音。开始前请确认可以记录和处理相应内容。
- 在 GPT 模式下，应用把定稿字幕文字通过本机 Codex 分批发给 OpenAI，消耗当前登录账号的额度。应用不上传音频。兼容性取决于本机 Codex 版本、账号及可用模型。未连接时可选择只存原文。连接中断后，界面会提示本场仅保存原文，未完成部分留空。
- 会话文本、事件日志和会话信息以明文保存在所选文件夹。如果选择云同步目录，文件会随该目录同步。请妥善保管记录。
- 下载包没有附带任何账号、离线模型或模型运行库。基础安装提供只存原文和 GPT 接口。界面中的本地翻译和 Argos 供已有兼容组件的高级用户使用。使用 Argos 需要在本应用虚拟环境中安装 argostranslate 及其依赖，并在当前 Windows 用户下安装相应语言包（英语到中文，法语可经英语转译）。没有这些组件时请选择只存原文或 GPT。
- 本工具独立开发，与 Microsoft、OpenAI 无隶属关系。识别和翻译可能出错，专名、数字和否定请与原声核对。

## 运行组件

启动器从 [uv 0.11.19](https://github.com/astral-sh/uv/releases/tag/0.11.19) 获取 x64 版本并校验 SHA-256，再安装独立的 [CPython](https://www.python.org/) 3.12.13 和版本清单中的依赖。界面动态使用 [Qt for Python / PySide6](https://doc.qt.io/qtforpython-6/) 及 Shiboken6 6.8.3，按 [LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html) 使用。可在运行环境的 `env\Lib\site-packages` 中替换兼容库，允许为调试这些修改进行逆向工程。可从 [Qt 归档](https://download.qt.io/archive/qt/6.8/6.8.3/) 和 [Qt for Python 归档](https://download.qt.io/official_releases/QtForPython/) 获取上游源码。压缩包内的 licenses 目录附有 LGPL v3 及 GPL v3 完整条款，适用于相关第三方组件。其他组件包括 [uiautomation](https://pypi.org/project/uiautomation/)、[comtypes](https://pypi.org/project/comtypes/) 和 [psutil](https://pypi.org/project/psutil/)。第三方软件按各自许可提供。

此仓库只提供应用下载和说明。应用源代码未公开。
