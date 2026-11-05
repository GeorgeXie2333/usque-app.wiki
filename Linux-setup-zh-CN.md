# Linux 入门

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup) · **简体中文**

适用于 **Usque v0.3.3 正式版**。支持 Ubuntu 22.04+、Debian 12+ 和受支持的 Fedora，
需要 systemd，桌面为 X11／Wayland 下的 GNOME／KDE。
更多安装与维护说明见 [Linux 指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/LINUX_DESKTOP.md)。

## 1. 选择一种安装格式

| 设备 | 文件名中的架构 | 格式 |
| --- | --- | --- |
| 通用 x86-64 | `amd64` | AppImage，Debian／Ubuntu 使用 deb，Fedora 使用 rpm |
| ARM64 | `arm64` | AppImage，Debian／Ubuntu 使用 deb，Fedora 使用 rpm |

Linux amd64 使用通用 x86-64，不要求 Windows x64-v2 的 CPU 指令集。
从 [v0.3.3 Release](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3)下载，
例如 `usque-v0.3.3-linux-amd64.deb`。不要混用 AppImage 后台服务、deb 与 rpm 安装；
更换格式前，先通过原格式支持的卸载方式移除系统安装。

## 2. 运行或授权前校验

将完整安装包 SHA-256 与 `SHA256SUMS` 及 GitHub 文件校验值比对，
再验证对应架构的 Ed25519 签名清单，核对其中该安装包的哈希与大小。以 amd64 为例，准备：

- `usque-v0.3.3-linux-amd64.manifest.json`；
- `usque-v0.3.3-linux-amd64.manifest.json.sig`；
- 可信的 [release-public-key.hex](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/packaging/linux/release-public-key.hex)。

将公钥原始文本保存为 `release-public-key.hex`，不要保存 GitHub HTML 页面。
文件位于当前目录时，可在不运行 AppImage、不安装软件包的情况下验证：

```shell
python3 -c 'from pathlib import Path; key=Path("release-public-key.hex").read_text().strip(); assert len(key)==64; Path("usque-public.der").write_bytes(bytes.fromhex("302a300506032b6570032100"+key))'
openssl pkeyutl -verify -pubin -keyform DER -inkey usque-public.der -rawin -in usque-v0.3.3-linux-amd64.manifest.json -sigfile usque-v0.3.3-linux-amd64.manifest.json.sig
sha256sum usque-v0.3.3-linux-amd64.AppImage
```

必须显示 `Signature Verified Successfully`，并且安装包哈希、大小都匹配。
ARM64 将 `amd64` 替换为 `arm64`，最后一行按实际安装包改为 `deb` 或 `rpm` 后缀。
不要接受不可信下载附带的替代公钥。AppImage 首次运行时的自校验不能在执行前证明自身可信，
因此授予管理员权限前要先完成上述独立校验。

## 3. 安装并准备服务

- **deb／rpm：**用发行版的软件包管理器安装已验证文件，会安装 root 所有的服务与普通用户桌面应用。
  用当前桌面用户启动 Usque，安装服务本身不会连接 VPN。
- **AppImage：**将已验证文件设为可执行，用当前桌面用户启动。账号和本地代理操作不要求先向系统
  复制服务；使用 VPN／虚拟网卡时，在引导或设置的**后台服务 → 安装服务**中授权。
  完成后重新启动 Usque，以使用 `/usr/lib/usque` 中版本匹配的引擎。

AppImage 服务安装需要 `nftables`、`systemd`，以及 Debian／Ubuntu 的 `libsecret-1-0`
或 Fedora 的 `libsecret`，并需要兼容的会话钥匙串。依赖缺失或取消授权后可以修正并重试，
安装器不会自动安装依赖。没有 FUSE 时，可用普通用户解压已验证 AppImage，再启动
`squashfs-root/AppRun`；解压运行时的更新限制见标签下指南。

![AppImage 用户可在“设置 → 后台服务”安装服务，完成后重启 Usque。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/linux-service-zh.png)

AppImage 用户可在“设置 → 后台服务”安装服务，完成后重启 Usque。

## 4. 解锁凭据并连接

在桌面会话中解锁支持 Secret Service 的钥匙串，例如 GNOME Keyring 或兼容的 KWallet。
它保护账号凭据及导入的链式配置；安装 root 服务不会解锁用户钥匙串，也不会降级为明文保存。
钥匙串缺失或锁定时，先处理并解锁，再重试操作。

完成账号设置，在代理页选择输出，再按[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)
从首页主动连接。系统代理要求 HTTP 输出及受支持的 GNOME／KDE 会话设置。
缺少兼容托盘宿主时，窗口保持可见并禁用关闭到托盘；Wayland 窗口位置由合成器决定。

**虚拟网卡会影响容器和虚拟机网络：**会话保护会丢弃 IPv4／IPv6 转发流量，包括
Docker／Podman／libvirt 桥接流量，不受 Kill Switch 开关影响。这些工作负载应使用本地代理，
或断开虚拟网卡连接；不要通过清空防火墙绕过保护。

## 5. 修复、更新与卸载

页面提供时使用**后台服务 → 修复服务**，之后重启 Usque。
deb／rpm 服务缺失或不兼容时，通过软件包管理器重装匹配的已验证安装包。
系统库被更新替换且 Agent 又重启后，重新连接虚拟网卡前也应先重启 Usque。

更新需要确认、匹配架构与安装格式，并验证签名字节。deb／rpm 用软件包管理器卸载；
AppImage 后台服务按标签下 Linux 指南中已安装维护程序的授权卸载流程移除，
仅删除 AppImage 不会移除服务。软件包默认保留个人数据，**清除全部数据**是独立的明确操作。

移除服务前必须完成网络恢复。失败时保留错误及 `/var/lib/usque` 中的恢复记录，
不要删除恢复日志、清空 nftables、重置路由或覆盖 `/etc/resolv.conf`。
后续步骤见[排障指南](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)。
