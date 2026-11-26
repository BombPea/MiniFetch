# MiniFetch

用于 macOS 的 SSH 文件下载器。复制远端文件的完整路径，下载到本机「下载」文件夹。支持断点续传、SHA-256 校验和下载历史。

## 安装

在 [最新正式版](https://github.com/BombPea/MiniFetch/releases/latest) 下载 `MiniFetch-macOS.zip`，解压后将 MiniFetch 拖到「应用程序」。支持 Apple Silicon 和 macOS 13 或更高版本，液态玻璃使用 macOS 26 或更高版本的系统材质。

## 使用

第一次打开 MiniFetch 时，填写远端 Mac 的地址、用户名和密码，点「连接」。MiniFetch 只用密码登录这一次：它会为你的 Mac 生成一把专属钥匙并装到远端，之后的连接都用钥匙，密码不会保存。远端需要在「系统设置 › 通用 › 共享」中打开「远程登录」。

已经能在终端里用 `ssh 别名` 登录的用户，可以点「改用 SSH 别名…」直接填写别名。之后也可以在齿轮设置或 MiniFetch 菜单里连接新的远端。

连接好后，复制远端文件的完整路径，点「剪贴板」和「下载」。远端需提供 Perl、Digest::SHA 和 MIME::Base64（macOS 自带）。

要停用某台 Mac 的访问，删除远端 `~/.ssh/authorized_keys` 中包含「MiniFetch 该 Mac 名称」的那一行。

## 更新

MiniFetch 默认自动检查更新，发现新版本时标题栏右侧会显示「更新」按钮。也可以在齿轮设置的「软件更新」中，或从 MiniFetch 菜单选择「检查更新…」立即检查。

点「安装并重新启动」后，MiniFetch 会从这个仓库的 Releases 下载安装包，核对 SHA-256 和开发者签名，替换当前应用并重新打开。正在进行的下载会暂停，重新打开后可以继续。如果 MiniFetch 尚未移入「应用程序」等可写位置，则改为下载安装包，由你手动替换。1.3.1 及更早版本需要手动下载一次新版本。

连接配置、下载路径和任务历史保存在本机。
