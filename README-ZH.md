# Video Grabber 发布包

此目录提供 Video Grabber Chrome 扩展的两个版本，以及 YouTube 版本使用的本地组件安装包。

## 选择扩展版本

- `video-grabber-youtube.zip`：支持 YouTube 媒体检测，并支持配合本地组件下载 YouTube 视频。
- `video-grabber-no-youtube.zip`：不包含 YouTube 检测、YouTube cookies 读取或本地组件集成。
- `video-grabber-youtube.crx`、`video-grabber-no-youtube.crx`：对应版本的 Chrome CRX 安装包。

通常建议从 Chrome 网上应用店安装扩展。若需手动安装 ZIP 包，请解压后在 Chrome 打开 `chrome://extensions`，启用“开发者模式”，点击“加载已解压的扩展程序”并选择解压目录。CRX 是否可直接安装取决于 Chrome 的安装策略；Chrome 网上应用店发布请使用对应的 ZIP 包。

## 本地组件

`host/` 目录包含 Windows、macOS 和 Linux 的本地组件安装包。它仅供 YouTube 版本配合使用；无 YouTube 版本不需要安装。

Windows 安装包包含 `install-dependencies.ps1`，可通过 WinGet 一键安装 Python、yt-dlp、ffmpeg 和 Deno。也可以运行 `install.ps1`，在检测到缺少依赖时按提示自动调用该脚本。安装依赖后请重新打开 PowerShell，再运行 host 安装程序完成注册。

## 隐私与权限

扩展会读取当前网页媒体元素和媒体网络请求，用于展示可检测的媒体。YouTube 版本使用本地组件下载 YouTube 内容时，可能会将 Chrome 中的 YouTube cookies 交给本机组件；本机组件随后按需向 YouTube 发出请求。详见 [隐私政策](https://video-grabber-web.vercel.app/privacy.html)。

请仅下载你有权保存的内容。

## 私钥说明

`release/keys/` 中的 PEM 文件是用于签名 CRX 的私钥，**不属于公开发布内容，切勿上传或分享**。这些密钥需要安全备份；对应密钥用于后续生成相同扩展 ID 的 CRX 更新。公开仓库仅发布本目录中的扩展包、`host/` 安装包和说明文档。
