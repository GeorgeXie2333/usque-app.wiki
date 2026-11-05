# 排障与升级

[Wiki 首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) · **简体中文**

适用于 **Usque v0.3.3 正式版**。先确认安装版本、平台、输出模式、所选链式出口和脱敏后的准确错误。

## 1. 找到失败环节

| 现象 | 下一步检查 |
| --- | --- |
| 普通 WARP 无法连接 | 确认账号准备完成，首次测试保持端点／传输自动并阅读连接错误。先检查本地诊断；比较 H3 与 H2 时需明确应用并重连。 |
| WARP 能连，链式出口失败 | 检查链式页面的“当前连接”和行内错误，保存配置不等于出口运行。确认来源、账号、节点，应用选择并使用兼容传输；WireGuard／Proton 不支持 L4。 |
| 显示连接，浏览器仍显示运营商出口 | 检查 VPN／虚拟网卡开关、仅代理时浏览器是否使用代理、Android 是否勾选浏览器，以及测试目标是否 DIRECT；重新发起请求。 |
| IP 可用，域名无法解析 | 按路径检查直连 DNS、WARP DNS 或最终链式 DNS。导入的 WireGuard 保留服务商 DNS、地址及 AllowedIPs，不要通过删除 DNS 强迫回退物理网络。 |
| Android 部分应用可用，其他应用断网 | 分应用代理开启后只有勾选应用使用 VPN；系统“屏蔽未使用 VPN 的所有连接”会阻止其他应用。新装应用需手动勾选。 |
| 设置已保存但未生效 | 阅读待应用／应用结果，按提示重连。 |
| Proton 验证无法打开或完成 | 检查行内错误及兼容 WebView2／WebKitGTK／系统 WebView；游客被拒、密码错误、限流和网络故障不同，详见原生 Proton 指南。 |
| Linux 无法读取凭据或访问服务 | 解锁会话 Secret Service 钥匙串、检查依赖，页面提供时安装／修复服务并重启 Usque，详见 Linux 入门。 |

具体步骤见[快速开始](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)、
[分流与 DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN)、
[原生 Proton](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)
或 [Linux 入门](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)。
L4 是实验性 TCP 代理模式，自动不会选用；未使用受支持的 OpenVPN TCP 链式出口时，不支持普通 UDP。

出现**暂时无法确认网络设置是否已生效**时，点击**刷新状态**。
这是本地设置确认，不等于网站可达性检查；刷新不会重复保存或重新连接。
持续提示时，按界面说明退出、重新打开并核对设置，不要假设丢失回复的操作已经成功。
详见[设置结果确认](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/NETWORK_SETTINGS.md#unconfirmed-settings--设置结果未确认)。

## 2. 运行网络诊断

1. 打开**设置 → 工具 → 网络质量 → 运行网络诊断**，标准检查会进入诊断页；本版首页没有诊断快捷入口。
2. 阅读各项结果和建议。标准检查只读取本地状态，不向外请求，也不修改网络设置。
3. 需要额外连通性检查时，等待本次结束，选择**深度**并启动诊断。
   阅读确认框中的外部请求说明后再运行深度检查，不希望发出请求时可取消。
4. 使用**导出诊断包**查看范围并保存本地报告，不会自动上传；分享前先检查内容。

**不可用**、**已跳过**或**未知**不等于通过，也不等于零读数。HTTP/2 的丢包率和 PMTU 不可用。
连接活动中、正在启动／停止或无法确认安全断开时，深度 QUIC 探测会跳过。
详细说明见[网络诊断参考](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/network-doctor.md)。

![诊断页先列出需要处理的问题，展开后可查看说明和建议。](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/diagnostics-zh.png)

诊断页先列出需要处理的问题，展开后可查看说明和建议。

## 3. 升级与备份安排

仅下载[已验证的正式安装包](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3)。
应用内更新在下载和安装前需要确认：Windows 使用平台安装程序，Android 请求系统安装确认，
Linux 要求相同架构／格式并验证签名清单。

**v0.3.3 使用配置 schema 26**；v0.3.1 为 24，v0.3.0 为 23，v0.2.9 为 21。
新版本首次启动会保存迁移结果，v0.3.1 及更早版本无法读取。Windows 恢复日志版本 6 也有兼容限制。
Windows 安装器不支持降级，也不提供逆向迁移。

如果可能需要旧版，请在升级前安排旧安装及用户数据的完整备份，包括平台保护的凭据，
并向维护者询问对应设备的恢复步骤。复制配置、导出诊断包或导出 WARP Secret 都不等于完整备份。
重装旧包不会撤销迁移，不要修改 `schema_version` 或删除恢复记录绕过兼容检查。
详见[升级配置兼容性](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#configuration-compatibility-when-upgrading)。

## 4. 处理安装与恢复错误

- **Windows 发布者警告：**1.0 前使用项目固定自签名身份，需按 Release 核对文件哈希及证书 SHA-256。
  不要关闭杀毒／防火墙或仅为隐藏警告而导入证书；文件或签名者不一致时不能使用。
- **断开后仍有网卡：**Windows 会保留以供复用，完整退出应用后才开始移除；明确的移除／恢复错误需要调查。
- **恢复或卸载失败：**保留错误与恢复记录，不要删除服务、网卡、恢复日志、路由或防火墙状态强行移除。
  v0.2.4 无法卸载时，安装指南提供先升级到已验证的 v0.2.5 或更新正式包再卸载的步骤。
- **个人数据：**Windows 卸载默认保留数据，须明确勾选才删除；Linux 软件包也保留数据。
  Android 卸载会删除应用私有数据及 Keystore 项；重装后无法向 Usque 导入已导出的 Secret。

完整操作见[安装与卸载](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md)。
普通问题请先搜索 [Issues](https://github.com/GeorgeXie2333/usque-app/issues)，只分享版本、平台、
输出／链式模式、脱敏错误或经过检查的选定证据。不要公开原始诊断包、凭据或真实配置。
疑似泄漏或漏洞请按[安全策略](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/SECURITY.md)私密报告。
