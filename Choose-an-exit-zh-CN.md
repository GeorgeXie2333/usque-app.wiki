# 在首页选择出口

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit) · **简体中文**

在 Usque v0.4.1 的**首页**，点击连接状态下方的出口。桌面端也可按 **Ctrl+L**，Mac 上按 **⌘L**。例如，想使用日本的 WARP 地址，就在 **WARP** 下选择日本。想让日本的志愿者服务器转发流量，就在**链式代理 → VPN Gate** 下选择日本。

| 选项 | 建连后，谁转发流量？ |
| --- | --- |
| **WARP → 默认** | Cloudflare 根据你的网络位置分配出口，无需辅助节点。 |
| **WARP → 选择国家或地区** | 辅助节点帮你建立 WARP 连接后就会断开，后续流量由 Cloudflare 转发。 |
| **链式代理** | 流量先经过 WARP，再由选中的节点转发。节点运营者能看到目标地址和未加密的内容。 |

一次只能使用一个出口。已连接时更换出口会**立即重连**，应用可能短暂断网。未连接时会保存选择，下次连接生效。正在连接或重连时，请等状态稳定后再切换。直连规则和分应用排除设置仍然生效。

## 选择 WARP 出口地区

1. 如果出现引导，设置 [Proton VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN) 账号，或在 [VPN Gate](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate-zh-CN) 下点击**下载服务器列表**。准备好其中一项即可，仅有内置 IPv6 预设还不能完成引导。下载失败时，可以先连接默认 WARP 再试。
2. 在 **WARP** 下按国家名称或两位代码（如 `JP`）搜索，选择国家并阅读首次确认提示。智能选择可能同时尝试内置 IPv6 预设、Proton VPN 和志愿者节点。此时 Usque 临时使用一条 MASQUE HTTP/3 CONNECT-IP 连接。
3. 在首页查看尝试次数和剩余时间。两分钟内最多尝试五个节点。如果想自己选辅助节点，进入**代理 → WARP 出口地区 → 指定节点**。这种方式只指定建连时的辅助节点，最终出口可能在其他国家。

## 确认实际出口

**WARP 先开始转发流量，随后才核验出口国家。** 在此期间，流量可能短暂从其他国家的 WARP 出口离开。核验期间首页 WARP 标记旁显示的是你选择的国家。

- 国家相符后，会加入本机的**最近使用**，最多保留五个已确认的国家。
- 国家不符时，Usque 暂停 WARP 流量并尝试其他节点。全部尝试失败后会断开连接。要恢复普通 WARP，可选**改用默认出口并重连**。
- 如果多次查询后 Cloudflare 仍未返回位置，连接会保持，出口国家尚未确认。不同网站对同一 IP 的定位也可能不同。

## 切换链式出口或恢复默认

在**链式代理**下选择已保存的配置、Proton 节点或 VPN Gate 国家。需要添加配置时，打开**管理链式代理**。每份配置会记住自己的端点或 Proton 节点。选择 **WARP → 默认** 即可回到普通 WARP，已保存的链式配置会保留。

[在场景中保存出口](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes-zh-CN) · [WARP 出口地区详解](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/WARP_EXIT_REGION.md)
