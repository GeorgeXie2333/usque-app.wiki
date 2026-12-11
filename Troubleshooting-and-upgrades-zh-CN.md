# 常见问题与升级

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) · **简体中文**

本页适用于 Usque v0.4.0。遇到问题时，先记下设备类型、Usque 版本和页面显示的错误。

## 升级前先备份

如果从 v0.3.5 升级，请在**首次启动 v0.4.0 之前**备份。首次启动会把设置从格式 28 迁移到 30。以后要退回 v0.3.5，需要恢复用旧版时做的备份。Windows 安装程序也会拒绝降级安装。

1. 备份旧版安装和用户数据，包括由操作系统保护的账号凭据。如果需要保留退回旧版的办法，请在升级前向维护者确认适合你设备的恢复步骤。
2. 导出 `config.json` 可以迁移一个 WARP 账号。设置、其他账号和恢复记录仍需完整备份，诊断包也不能用于恢复安装。[迁移 WARP 账号](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN)
3. 使用应用内更新，或从 [v0.4.0 下载页面](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.0) 选择与设备匹配的安装包。手动更新前核对文件和签名。Linux 用户请继续使用原有的安装格式。更新期间，连接可能会短暂中断。[升级兼容性说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/INSTALLATION.md#configuration-compatibility-when-upgrading)

如果升级失败，请保留数据和恢复记录。自行修改版本字段或删除恢复记录会增加恢复难度。

## 无法连接怎么办？

1. 确认设备本身可以联网，并在**配置 → 账号管理**中检查 WARP 账号是否准备完成。
2. 第一次尝试时，保留默认连接设置；如果开启过链式代理，先关闭并应用，确认普通 WARP 能否连接。
3. 阅读首页或相关页面的错误提示，再按提示重试。如果设置结果显示待确认，先点击**刷新状态**，不要反复提交同一操作。
4. 仍无法解决时，打开**设置 → 工具 → 网络质量 → 运行网络诊断**，查看检查结果和建议。标准检查读取本机状态；深度检查会在确认后发送测试请求，可选择取消。

## 显示已连接，但应用无法上网

- 在**代理**中确认所需的 VPN／虚拟网卡或本地代理已开启。
- 仅使用本地代理时，确认该应用已填写正确地址和端口。Mac 用户请看 [Mac 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)。
- Android 开启 **屏蔽未使用 VPN 的所有连接** 后，**仅代理选中的应用** 模式下未勾选的应用会被阻止联网，**绕过选中的应用** 模式下则是已勾选的应用会被阻止联网。[Android 分应用 VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN-zh-CN)
- 检查是否设置了直连或拦截规则。改完设置后阅读应用结果，再重新打开网站。
- 使用 Proton 或 VPN Gate 时，到链式代理页面查看 **当前连接** 中的服务器。VPN Gate 断开时，先看错误，再换一台服务器重试。[选择 VPN Gate 出口](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate-zh-CN)

## Android 断开后仍想阻止联网

应用内保护无法在 VPN 进程结束后继续工作。如需在此情况下仍阻止未使用 VPN 的连接，请在 Android 系统设置中同时开启**始终开启的 VPN**和**屏蔽未使用 VPN 的所有连接**。可从 Usque 的**设置 → 连接与保护 → 打开“始终开启的 VPN”设置**进入；不同设备的系统提示可能不同。

开启系统阻止后，不使用 VPN 的应用也可能无法联网。仅使用本地代理不能提供系统级 VPN 断网保护。

## 安装或卸载失败

- 安装文件或签名核对不一致时，不要继续安装，也不要关闭系统安全功能来绕过警告。
- **Windows** 默认保留个人数据，除非你选择一并删除。如果卸载程序提示无法移除 Usque 防火墙规则，卸载会停止。保留错误和恢复记录，报告问题时可以使用卸载窗口的详情。部分其他清理操作可在重启或以后重新安装时完成。[Windows 卸载说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/INSTALLATION.md#uninstall)
- **Android** 卸载时会删除应用私有数据和凭据。若要重新导入账号，请在卸载前先导出。Linux 如果安装过 AppImage 的后台服务，则需单独移除服务。[迁移 WARP 账号](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer-zh-CN) · [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)
- 如果卸载或恢复网络失败，请保留错误和恢复记录，不要自行删除服务、网络设置或恢复记录。详细步骤见[安装与卸载说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/docs/INSTALLATION.md)。

## 寻求帮助

先搜索已有的 [Issues](https://github.com/GeorgeXie2333/usque-app/issues)。报告时写明设备、版本、使用 VPN 还是本地代理、操作步骤和经过检查的错误信息。

诊断包保存在本机，不会自动上传；分享前请检查内容。不要公开密码、私钥、完整 VPN 配置、验证信息或原始诊断包。疑似隐私泄露或安全问题请按照[安全说明](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.0/SECURITY.md)私下报告。
