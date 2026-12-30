# 《致命之夜》Deadly Night 简体中文补丁

[下载汉化补丁 ZIP（33.0 MiB）](https://github.com/newbility/Deadly_Night_CN/releases/download/v1.0.0/DeadlyNightCN-1.0.0.zip) · [SHA-256 校验文件](https://github.com/newbility/Deadly_Night_CN/releases/download/v1.0.0/DeadlyNightCN-1.0.0.zip.sha256) · [正式发布页](https://github.com/newbility/Deadly_Night_CN/releases/tag/v1.0.0)

请下载上方安装包。GitHub 自动生成的 Source code 压缩包只含说明和截图。

**正式发布版 v1.0.0**　适用于 [Steam Windows 版《Deadly Night》](https://store.steampowered.com/app/2026880/) 1.2.1，Build 9830982。内含玩家已试用的 0.1.0-dev.4 构建，安装器和状态信息仍显示该版本号。已安装这版的玩家无需重装。

## 汉化内容

- 主菜单《致命之夜》标题、界面、剧情对白、回复选项、调查提示、日记和便条。使用匯文明朝體 GBK 1.001，放大对白、姓名、回复和提示，长回复按框缩放。
- 部分场景标识、街机与掌机画面、录像机播放提示、两部电视电影的片名、片尾标题及滚动职员表。人名、商标和部分难辨小字保留原貌。
- 保留原配音、音乐和音效。已有字幕沿用游戏原有时序。旅馆电视新增 30 条、加油站电视新增 12 条，靠近播放中的电视时显示。另补充 1 条角色喊声字幕。歌曲不加歌词。


## 游戏画面

以下为隔离副本中的实机截图，部分场景由测试工具触发。标题画面沿用上一构建截图。

![中文主菜单](screenshots/title.png)

![对话和回复选项](screenshots/dialogue.png)

![调查提示](screenshots/inspect.png)

![电视字幕显示示例](screenshots/tv.png)

## 安装与恢复

1. 退出游戏，备份重要存档。需 Windows 和 .NET Framework 4.x。安装新增约 51 MiB，另需约 1 MiB 临时空间。建议游戏盘预留 100 MiB，另为下载和解压留出 100 MiB。
2. 将 ZIP 完整解压到游戏目录之外，保留所有同级文件。运行 `DeadlyNightCN.exe`，选择或粘贴包含 `Deadly Night.exe` 的目录，先检查状态，再点击「安装汉化」。
3. 从 Steam 正常启动。简体中文占用英语语言槽，若显示西班牙语，请在游戏内切换语言。
4. 保留安装包及游戏目录里的 `.DNChinese-0.1`。恢复时先退出游戏，用安装时的同版安装器选择原目录，点击「恢复原版」。升级前先用旧版安装器恢复，再安装新版。中断后先检查状态，遇到冲突请保留备份，勿强制覆盖。

## 兼容性与问题反馈

安装器核对游戏主程序集、七个运行依赖和 Unity 资源包。主程序集或必要组件不匹配时拒绝安装。资源包不同时，只有通过基础结构检查且明确接受风险后才能试装。试装可能出现漏译、显示异常或无法运行。其他构建、平台及商店版本未确认兼容。

如需兼容日志，在解压目录打开 PowerShell，将下方路径换为游戏目录。检查命令只读取状态。

```powershell
.\DeadlyNightCN.exe check "D:\SteamLibrary\steamapps\common\Deadly Night" *> .\compatibility.txt
```

请在 [Issues](https://github.com/newbility/Deadly_Night_CN/issues) 提供游戏版本、出错场景、截图及已去除个人路径的日志。

## 测试范围与已知限制

本次沿用玩家试用反馈与 dev.4 隔离副本记录，发布时仅更新随包文档，未重新运行游戏或安装测试。已有记录包括三种分辨率的界面抽查、43 条新增字幕的定点显示检查及 17 项安装和恢复测试。未知版本仅做过模拟测试。

已对 379 条游戏音频和 7 条影片音轨做本地双路检测。新增台词依据语音识别、分段复核和波形校时，未逐句人工听校。电影专名、低声和失真对白可能有误或遗漏。电视字幕根据播放状态计时，切出、暂停、卡顿或重播可能偏移。片尾深色字幕底会覆盖部分画面。未完整验证所有分支、通关、Steam 成就、云同步及存档往返。

[译文协议全文](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有；中文译文采用 CC BY-NC-SA 4.0（署名—非商业性使用—相同方式共享 4.0 国际）；字体使用匯文明朝體 GBK 1.001，遵循随附的字体作者授权声明（LICENSE-user-provided.txt）。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。

译文署名请注明 newbility / Deadly_Night_CN 并保留项目链接。译文协议仅适用于可授权的中文译文。字体授权允许自由转发，禁止单独转卖。Mono.Cecil 0.11.6 采用 MIT 许可，见 Mono.Cecil-MIT.txt。
