# Share a service with Cloudflare Tunnel

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel-zh-CN)

This experimental feature is off by default on Windows, macOS and Linux in Usque v0.4.1. Use it to share a service you administer through Cloudflare. If you only need to reach an existing private network, follow [Zero Trust private network settings](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS#reach-a-zero-trust-private-network) instead.

## Decide who can connect

Open **Settings → Cloudflare Tunnel → New host**. Choose the smallest audience and port range you need.

| Host | What to enter | Who can connect |
| --- | --- | --- |
| Private network | A directly attached private address or subnet, protocol and ports | Devices routed through your organization, subject to Gateway policies |
| Website with Cloudflare Access | Hostname, local IP and port, team and allowed emails. Include the application AUD for an existing tunnel. | Allowed users with a valid Access token |
| Public website | Hostname, local IP and port | Anyone on the Internet, without signing in |

Keep admin panels, open proxies and credential services private. Saving a host leaves sharing off.

## Prepare and start

1. Choose **Download signed connector**. Usque checks the separate `.utb` package against the app version, OS and CPU. Download it again after upgrading. If verification fails, check the version and platform before retrying.
2. Use a dedicated, remotely managed tunnel with its Tunnel Token, or choose **Create dedicated Cloudflare resources**. For the latter, review the proposed resources and provide a temporary API token limited to the required account and zone. Follow the [host and permissions guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CLOUDFLARE_TUNNEL.md) for routing, DNS, Access and token requirements. Keep tokens private.
3. Review the connection path. **Through WARP only** requires an active compatible CONNECT-IP session and stops if it loses that path. **Physical network** contacts Cloudflare directly on port 7844.
4. Choose **Start sharing**. Check the audience, destinations, ports and tunnel before confirming. **Connector online** confirms registration. **Local service reached** confirms a connection to the origin. Check access from a second authorized device. For Access sites, also confirm signed-out users are denied.

## Stop sharing

Choose **Stop sharing** or **Stop all sharing**. Closing to the tray keeps sharing active. Quitting stops local forwarding. Cloud resources and other connectors can remain active. For managed resources, review **Delete cloud resources** separately after stopping. If cleanup is uncertain, keep the record and check Cloudflare before retrying.
