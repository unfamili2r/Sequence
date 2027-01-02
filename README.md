<p align="center">
  <img src="assets/sequence.svg" width="100%" alt="Sequence · Windows 音乐工作台">
</p>

<p align="center">
  <a href="https://github.com/unfamili2r/Sequence/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/unfamili2r/Sequence?label=Release&amp;color=ee6947"></a>
  <a href="https://github.com/unfamili2r/Sequence/releases"><img alt="发行附件累计下载量" src="https://img.shields.io/github/downloads/unfamili2r/Sequence/total?label=Downloads&amp;color=477baa"></a>
  <img alt="Windows 10 / 11 x64" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-363b49">
</p>

<p align="center"><strong>把本地音乐和喜欢的歌单放在一起。听歌时看同步歌词，工作时把歌词吸附到任务栏。</strong></p>

<p align="center">
  <a href="#下载">下载</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="#第一次使用">第一次使用</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="https://github.com/unfamili2r/Sequence/issues">反馈问题</a>
</p>

## 下载

**Sequence 0.39.0**　·　Windows 10 / 11（64 位）　·　免费使用，无需注册 Sequence 账号

| 选择一个版本 | 启动方式 | 以后如何更新 |
| :--- | :--- | :--- |
| **[下载安装版 · EXE](https://github.com/unfamili2r/Sequence/releases/download/v0.39.0/Sequence-Setup-0.39.0-x64.exe)**　推荐 | 运行安装程序，按提示完成安装 | 可在应用内下载更新，暂停播放后确认重启安装 |
| **[下载免安装版 · ZIP](https://github.com/unfamili2r/Sequence/releases/download/v0.39.0/Sequence-Portable-0.39.0-x64.zip)** | 把整个 ZIP 解压到新文件夹，打开 `Sequence.exe` | 收到提醒后下载新版 ZIP，解压到另一个文件夹 |

[最新正式版与更新说明](https://github.com/unfamili2r/Sequence/releases/latest)　·　[校验文件](https://github.com/unfamili2r/Sequence/releases/download/v0.39.0/SHA256SUMS.txt)　·　[历史版本](https://github.com/unfamili2r/Sequence/releases)

> 只需下载上表中的一个文件。GitHub 自动生成的 **Source code** 存档是这个说明仓库的快照，不含播放器。当前程序未使用 Windows 代码签名证书，请从本仓库下载并核对文件校验值。

## 界面预览

### 按封面找歌单

把本机歌单分到不同文件夹，按封面浏览，或在歌单中搜索曲名、专辑和歌手。

[![本机歌单封面墙](assets/library.png)](assets/library.png)

<table>
<tr>
<td width="50%"><a href="assets/playlist.png"><img src="assets/playlist.png" alt="歌单详情与歌曲列表"></a></td>
<td width="50%"><a href="assets/lyrics.png"><img src="assets/lyrics.png" alt="沉浸播放与逐行高亮的歌词"></a></td>
</tr>
<tr>
<td><strong>歌单整理</strong><br>在本机歌单中查找歌曲、批量收藏曲目，或逐首拖动调整顺序。</td>
<td><strong>沉浸播放</strong><br>跟着歌词定位到某一句。切回工作时，可改用桌面歌词。</td>
</tr>
</table>

<sub>截图来自 0.39.0 的实际界面，使用原创演示封面、曲名和歌词。点击图片可查看大图。</sub>

## 第一次使用

1. **添加本地音乐**：新建歌单时点「创建并选歌」，已有本机歌单点「添加歌曲」。进入「本地文件 → 选择音频文件或歌单」，可以同时选中与歌曲同名的 LRC 歌词文件。本地播放不需要登录音乐平台。
2. **导入已有歌单**：点击「导入歌单」，在「共享链接」中粘贴受支持的公开分享链接，或在「曲目清单」中选择 TXT、CSV、TSV 文件。导入的是歌单信息，不会自动下载平台的音频。
3. **查看歌词**：播放时点击底部歌曲封面进入沉浸模式。在「设置 → 桌面歌词」中打开「显示桌面歌词」，按需选择「始终置顶」或「吸附到任务栏」。
4. **备份和换机**：进入「设置 → 备份与迁移」，导出工作台备份。升级或换版本前从托盘完全退出，避免两个程序同时写入资料。

## 常见问题

<details>
<summary><b>选免安装版，资料会跟着文件夹一起移动吗？</b></summary>

不会。安装版和免安装版共用本机当前 Windows 用户的资料目录 `%LOCALAPPDATA%\Sequence\Lab`。搬到另一台电脑时请使用工作台备份，不要复制账号缓存。切换版本时不要把两个版本的文件合并。

</details>

<details>
<summary><b>Apple Music 登录后停在 0:00 怎么办？</b></summary>

先确认同一账号在 Apple Music 官方页面能播放这首歌，然后检查 Windows 是否有 WebView2 运行时。换一首歌试试，必要时完全退出 Sequence 后重新打开。进度停在 0:00 不一定意味着登录过期。若仍无法播放，请反馈系统版本、曲目地区、等待时间和错误提示，不要附上登录资料。

</details>

<details>
<summary><b>为什么能导入歌单，但部分歌曲不能直接播放？</b></summary>

公开链接提供的歌单信息与音频播放权限是两回事。公开发行版不提供个人实验版中的社区扫码、账号同步和播放适配器。Apple Music 的可播放内容取决于账号、订阅和地区。Sequence 不是任何音乐平台的官方客户端。

</details>

<details>
<summary><b>怎么收到更新提醒？检查更新时提示 GitHub 请求受限怎么办？</b></summary>

打开「设置 → 关于与更新」。默认启动时及运行期间约每 12 小时检查一次，可以关闭。软件完全退出后不驻留检查；也可以在本仓库的 Watch → Custom 中订阅 Releases。

如果 0.39.0 提示请求受限，可以稍后重试或打开 [最新正式版](https://github.com/unfamili2r/Sequence/releases/latest) 手动下载，无需填写 GitHub 令牌。0.38.x 用户需要先手动升级一次。

</details>

<details>
<summary><b>如何检查下载的文件是否完整？</b></summary>

在下载文件所在目录打开 PowerShell，按照下载的版本任选一条命令，把输出与同次发布的 [SHA256SUMS.txt](https://github.com/unfamili2r/Sequence/releases/download/v0.39.0/SHA256SUMS.txt) 对照。若不一致，请勿运行。

~~~powershell
Get-FileHash .\Sequence-Setup-0.39.0-x64.exe -Algorithm SHA256
Get-FileHash .\Sequence-Portable-0.39.0-x64.zip -Algorithm SHA256
~~~

应用内下载安装更新还会验证更新签名。这与 Windows 发布者证书是两种不同的校验。

</details>

## 反馈与说明

[提交问题](https://github.com/unfamili2r/Sequence/issues/new) 时，请注明 Sequence 版本、安装版或免安装版、Windows 版本和复现步骤。请勿上传验证码、二维码、账号凭据、工作台备份或含私人资料的截图。

[隐私说明](PRIVACY.md) · [第三方声明](THIRD_PARTY_NOTICES.md) · [版本记录](CHANGELOG.md)

Sequence 是免费的个人项目。本仓库用于分发软件、发布使用说明和收集反馈，暂不公开应用源码。
