# 通过 Cloudflare Tunnel 共享服务

[使用指南首页](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN) · [English](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel) · **简体中文**

Usque v0.4.1 在 Windows、macOS 和 Linux 上提供这项实验性功能，默认关闭。它通过 Cloudflare 共享你有权管理的服务。如果只想访问已有的远端私网，请看[Zero Trust 私网设置](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN#访问-zero-trust-私网)。

## 确定谁可以访问

打开**设置 → Cloudflare Tunnel → 新建主机**。只允许必要的访问者和端口。

| 类型 | 需要填写 | 谁可以访问 |
| --- | --- | --- |
| 私网 | 本机直连的私网地址或网段、协议和端口 | 通过组织路由且符合 Gateway 策略的设备 |
| 受 Cloudflare Access 保护的网站 | 域名、本地 IP 和端口、团队和允许访问的邮箱。已有隧道还需填写应用 AUD。 | 名单内持有效 Access 令牌的用户 |
| 公开网站 | 域名、本地 IP 和端口 | 互联网上的任何人，无需登录 |

请勿公开管理后台、开放代理或凭据服务。仅保存主机不会启动共享。

## 准备并启动

1. 点击**下载已签名的连接器**。Usque 会检查单独下载的 `.utb` 包是否与应用版本、系统及处理器匹配。升级应用后请重新下载。如果校验失败，先检查版本和平台再重试。
2. 使用专门为此服务准备的远程托管隧道及其 Tunnel Token，或选择**创建专用 Cloudflare 资源**。选择后者时，先核对拟创建的资源，再提供仅限所需账号和区域的临时 API 令牌。路由、DNS、Access 和令牌要求见[主机与权限指南](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CLOUDFLARE_TUNNEL.md)。请妥善保管令牌。
3. 核对连接方式。**仅通过 WARP** 需要兼容且已连接的 CONNECT-IP 会话，该路径失效后停止转发。**物理网络**通过端口 7844 直连 Cloudflare。
4. 点击**开始共享**，核对访问者、目标、端口和隧道后再确认。**连接器在线**表示注册成功，**已连通本地服务**表示已连接到源站。请用另一台获授权的设备检查能否访问。使用 Access 的网站还需确认未登录时会被拒绝。

## 停止共享

点击**停止共享**或**停止所有共享**。关闭到托盘会保持共享，退出应用会停止本机转发。云端资源和其他连接器可能仍然有效。对于由应用管理的资源，停止后可单独检查并选择**删除云端资源**。清理结果不明确时，请保留记录，先在 Cloudflare 核实再重试。
