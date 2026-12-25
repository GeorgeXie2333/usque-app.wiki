# Routing and DNS

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN)

This guide covers Usque v0.4.1. Routing lets you choose whether a particular website is accessed directly, blocked, or sent through the Usque connection. Leave the defaults alone unless you need a change.

## Add a rule for a website

1. Open **Settings → Bypass settings → Custom routing rules**.
2. Add a domain name, such as `example.com`. Enter only the domain, without `https://`, a path or a port.
3. Choose an action:
   - **Direct:** try to reach it without using the Usque connection.
   - **Block:** block access.
   - **Through Usque:** use Usque's current connection.
4. Choose **Apply changes** and read the result. Reconnect if the page asks you to.
5. Reopen the site in a browser using Usque and check the result.

For example, you can send `example.com` directly while blocking `ads.example.com`. The more specific name takes priority. Conflicting actions for the same target cannot be saved together.

Direct is a path preference and does not guarantee that a failed direct attempt can never use the Usque connection. Block does not use another path. Direct rules still apply when you use another exit or scene.

## Search a long list and check when a rule takes effect

You can save up to **4,096 domain rules** and **4,096 IP address or network rules**. All targets together can use up to 384 KiB after normalization. Lists with over 50 rules have a search field and show 100 entries at a time.

On a stable connection, applying a custom rule changes new traffic as soon as the page confirms it. For example, an existing download can keep its old path while a fresh connection follows your new rule. If the page reports a pending change, follow its prompt before checking again. On Android, these rules only apply to apps using Usque. [Choose which Android apps use the VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

For Windows programs, see [per-app routing](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing). If you want to change the WARP exit country for traffic inside the tunnel, [choose an exit on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit). Country direct rules send matching traffic outside the tunnel.

## Block ads

In **Settings → Bypass settings**, enable **Ad and tracker blocking** and apply. The first use downloads rules. If that fails, check the page status and retry; turning on the switch alone does not mean blocking is working.

If a site is blocked by mistake, add a **Through Usque** rule for it, apply it and reopen the site. Choose **Direct** only if you want the site to avoid the Usque connection.

Usque can download compressed routing and ad-blocking rules. If an update fails, the last installed rules remain active. Open rule details to check the status and retry.

## Send a country or region directly

To try accessing destinations in a particular country or region directly, open **Bypass settings → Countries**, download the needed rules, turn on that country and apply. Downloading alone does not enable the choice. Check the page status and reconnect if asked. Destinations that cannot be identified continue to use Usque.

## Reach devices at home

To reach a printer or other device on the same network, open **Settings → Advanced network settings → Routing & protection → Allow local network**, apply, and reconnect if asked. This does not automatically allow other devices to use your local proxy.

## What is DNS, and should I change it?

DNS is the service that looks up an address for a website name. New users usually do not need to change it.

Direct rules use the current network's DNS by default, so its provider may see the website names being looked up. If this matters to you, choose an encrypted option under **Settings → Advanced network settings → Direct DNS**, fill in the provider's details and apply. Read the [Direct DNS guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/encrypted-direct-dns.md) first.

**WARP DNS**, under **Settings → Advanced network settings → WARP DNS**, controls lookups using WARP. Another exit may have its own DNS settings; changing WARP DNS does not change those.

Make a new request after applying changes. Some apps handle website names themselves, so domain rules may not apply as expected. If a problem starts after a change, undo that change and see [Common problems](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades). More details are in the [routing reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/ROUTING.md).

## Use IPv4 only for WARP

Open **Settings → Advanced network settings → WARP exit IP version**, choose **IPv4 only** and **Apply changes**. Standalone WARP reconnects. This setting applies across accounts and scenes. Use DNS reachable over IPv4. IPv6-only sites become unreachable through WARP. Direct rules and chain exits keep their own settings. To restore the default, choose **Dual stack (IPv4 and IPv6)** and apply. [IP version details](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/NETWORK_SETTINGS.md)

## Reach a Zero Trust private network

For an organization that already routes the remote network, select your Zero Trust account. Use CONNECT-IP VPN, Kill Switch, tunnel DNS and remote proxy DNS with chain proxy off. Under **Settings → Advanced network settings → Zero Trust private network**, enter the approved subnet in CIDR form. On another line, enter the DNS suffix and private resolver IP separated by a space. Apply and wait for reconnection.

These experimental rules stay with this account on this device. Keep incoming WARP-to-WARP connections off if you only initiate connections. [Private routing, DNS and inbound access](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/ZERO_TRUST_EXPERIMENTAL.md#reach-a-private-network) · [Share a service from a desktop](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel)
