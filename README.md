# Sequence · Windows 音乐工作台

面向 Windows 10/11 x64 的本地歌单和音乐播放器。支持本机音乐、歌单管理、封面与歌词缓存、桌面歌词、导入导出以及 Apple Music 官方页面登录。使用 Apple Music 需安装 Windows WebView2 运行时，具体内容、地区及订阅权益由服务方决定。本项目不是音乐平台的官方产品。

## 下载与启动

在 [Releases](https://github.com/unfamili2r/Sequence/releases) 选择一个版本，不要下载 GitHub 的 Source code 存档。
- **安装版**：运行 Sequence-Setup-版本-x64.exe。支持在「设置 → 关于与更新」内下载更新，暂停播放后选择重启安装。
- **免安装版**：把 Sequence-Portable-版本-x64.zip 完整解压至新文件夹，双击 Sequence.exe。收到更新提醒后在发布页下载新的 ZIP；不要只替换主程序或合并两个版本的资源。
- 两版共享本机资料目录，不要同时运行。免安装不是随身携带登录状态。首次切换或回退前请在「备份与迁移」中导出工作台，再从托盘退出。历史 0.38.x 用户需手动升级一次。
- 发布版本不含个人评估的社区扫码、账号同步及播放适配器。保留公开链接导入和本机资料；账号页会提示功能差异。
- 自动检查：默认启动后和后台约每 12 小时，可关闭。正式版不收测试版本。退出软件后不常驻检查；也可在 GitHub Watch → Custom 中订阅 Releases。

## 验证与反馈

下载后在 PowerShell 使用 Get-FileHash 文件路径 -Algorithm SHA256 与同次发布的 SHA256SUMS.txt 核对。应用内安装还会核验发布签名。此签名不是 Windows 代码签名。请只从本项目发布页获取程序。

反馈请使用 [Issues](https://github.com/unfamili2r/Sequence/issues)，注明版本、系统和复现步骤；不要提交真实歌单、密钥、验证码或登录资料。此仓库为发布入口，不提供应用源代码。请查阅随附第三方声明及隐私说明。
