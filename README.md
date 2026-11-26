# MiniFetch

用于 macOS 的 SSH 文件下载器。复制远端文件的完整路径，下载到本机「下载」文件夹。支持断点续传、SHA-256 校验和下载历史。

## 安装

在 [最新正式版](https://github.com/BombPea/MiniFetch/releases/latest) 下载 `MiniFetch-macOS.zip`，解压后将 MiniFetch 拖到「应用程序」。支持 Apple Silicon 和 macOS 13 或更高版本，液态玻璃使用 macOS 26 或更高版本的系统材质。

## 使用

先在终端确认可以用密钥 SSH 登录目标 Mac，并确认其主机指纹。打开 MiniFetch，点右上角齿轮填写 SSH 别名或主机地址。用户名和端口留空时沿用本机 SSH 配置。复制远端文件的完整路径，点「剪贴板」和「下载」。远端需提供 Perl、Digest::SHA 和 MIME::Base64。

## 更新

MiniFetch 默认自动检查更新，发现新版本时标题栏右侧会显示「更新」按钮。也可以在齿轮设置的「软件更新」中，或从 MiniFetch 菜单选择「检查更新…」立即检查。

点「安装并重新启动」后，MiniFetch 会从这个仓库的 Releases 下载安装包，核对 SHA-256 和开发者签名，替换当前应用并重新打开。正在进行的下载会暂停，重新打开后可以继续。如果 MiniFetch 尚未移入「应用程序」等可写位置，则改为下载安装包，由你手动替换。1.3.1 及更早版本需要手动下载一次 1.4.0。

连接配置、下载路径和任务历史保存在本机。
