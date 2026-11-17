# Linux 入门

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup) · **简体中文**

本页适用于 Usque v0.3.5。支持 Ubuntu 22.04、Debian 12 和受支持的 Fedora 及更新版本，并需要常用的 GNOME 或 KDE 桌面环境。如果使用精简或特别定制的系统，请先查看下方安装说明中的系统要求。

## 1. 下载安装包

1. 打开 [v0.3.5 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5)，展开 **Assets**。
2. 选择设备对应的文件：普通 64 位电脑选择名称含 linux-amd64 的文件；ARM 电脑选择 linux-arm64。
3. Ubuntu／Debian 用户通常选择 deb，Fedora 用户通常选择 rpm；也可以选择 AppImage。以后更新时继续使用同一种格式；更换格式前先移除原来的系统安装。
4. 安装或运行前，按 [Linux 安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/LINUX_DESKTOP.md#choose-and-verify-a-package)核对文件和签名。核对失败或不知道如何核对时，请先求助熟悉 Linux 的人，不要直接运行或授予管理员权限。

## 2. 安装并打开

- **deb 或 rpm：**使用系统的软件安装程序打开已核对的文件，按提示安装。安装完成后从应用菜单打开 Usque。
- **AppImage：**允许已核对的文件作为程序运行，然后打开它。只使用本地代理时不必先安装后台服务；需要使用 VPN／虚拟网卡时，在引导或**设置 → 后台服务**中选择**安装服务**并同意系统授权。完成后重新打开 Usque。

如果提示缺少所需组件，请按提示或 [Linux 安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/LINUX_DESKTOP.md#install-and-start)补齐后重试。取消授权也可以稍后重试。

## 3. 设置账号并连接

1. 如果系统提示解锁钥匙串，请在当前桌面会话中解锁。它用于保护账号信息；安装后台服务不会自动解锁它。
2. 按引导设置 WARP 账号。
3. 打开**代理**，根据需要开启**虚拟网卡**或本地代理。
4. 回到首页点击**连接**，并按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN#4-连接并检查)检查结果。

如果其他应用或虚拟机因此无法联网，可先断开虚拟网卡连接，再查看 [Linux 安装说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/LINUX_DESKTOP.md)。使用虚拟网卡时，容器和虚拟机的部分联网可能受到影响。

## 4. 修复、更新与卸载

后台服务有问题时，可在页面提供选项时使用**修复服务**，完成后重新打开 Usque。deb／rpm 用户也可通过系统软件管理器重新安装同版本的已核对安装包。

更新时选择相同设备和安装格式并核对文件。卸载 deb／rpm 使用系统的软件管理器。AppImage 如果安装过后台服务，还需要按 [Linux 卸载说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/LINUX_DESKTOP.md)移除服务；仅删除 AppImage 文件不够。默认卸载保留个人数据，清除数据是另外的操作。

如果恢复网络或卸载失败，保留错误信息，不要自行删除恢复记录或清空防火墙。参见[常见问题与升级](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
