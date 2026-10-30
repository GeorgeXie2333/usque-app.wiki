# Quick start

[Wiki Home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

Applies to **Usque v0.3.3 official release** on Windows, Linux, Android and
Android TV. Start with ordinary WARP before adding a chain exit.

## 1. Install and prepare your account

1. Download the correct architecture from [v0.3.3 Releases](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3).
   Check SHA-256 and the signer using the [installation guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#verify-before-installing).
   Windows manual installation uses EXE; Linux users should also follow
   [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup).
2. Open Usque, read the terms and register a Consumer WARP account. The WARP
   License Key is optional. If setup was interrupted, check the saved result
   using the offered check/continue action before registering again.
3. Android setup requests optional notifications. VPN consent is requested only
   when connecting with VPN output and may disconnect another VPN. Proxy-only
   use does not request VPN consent.

v0.3.3 manages WARP identities under **Accounts**. Network settings are shared
across accounts and only one WARP account connects at a time. It does not accept
new WARP Secret imports; exporting a Secret cannot restore an account in Usque.

## 2. Choose outputs in Proxy

| Output | Control and use |
| --- | --- |
| VPN/TUN | **Proxy → Device traffic → TUN** on Windows/Linux, or **VPN** on Android; carries system traffic subject to bypass and per-app rules |
| SOCKS5 | Switch at the top of the **SOCKS5 proxy** section; configure your application for `127.0.0.1:1080` and remote DNS |
| HTTP proxy | Switch at the top of the **HTTP proxy** section; configure your application for `127.0.0.1:8080`; HTTPS uses CONNECT |
| System proxy | Requires HTTP output; affects applications that honor Windows or supported Linux desktop proxy settings |

VPN/TUN, SOCKS5 and HTTP are enabled by default; Windows system proxy is off.
Local listeners also use `[::1]` on the same ports. These outputs share one
WARP connection and may run together. Turning every output off leaves the WARP
connection open without carrying application traffic. Proxy-only operation
does not provide a system-wide VPN Kill Switch.

Output switches take effect immediately. Editing listener addresses, ports or
authentication requires **Apply changes**. Other settings may require
**Apply and reconnect** or remain pending until a manual connection. Read the
apply result: a saved choice is not proof that the running connection uses it.

On Android, **Per-app proxy** off means all apps use the VPN. When on, only
checked apps use it; newly installed apps must be selected. With system
**Block connections without VPN**, unchecked apps are blocked rather than direct.

## 3. Connect and check the application path

Connect from Home and wait for the current connection to report connected.
The v0.3.3 tag includes these English interface previews in the disconnected
state. They illustrate controls and are not live connection-test evidence.

<table>
  <tr>
    <td>Windows</td>
    <td>Android</td>
  </tr>
  <tr>
    <td><img src="https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/assets/screenshots/usque-windows-home.png?raw=true" alt="v0.3.3 Windows Home, disconnected, with Accounts navigation and output controls" width="640"></td>
    <td><img src="https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/assets/screenshots/usque-android-home.png?raw=true" alt="v0.3.3 Android Home, disconnected, with output summary and bottom navigation" width="220"></td>
  </tr>
</table>

For VPN/TUN, open a fresh request in an included browser. For proxy-only use,
configure that browser's proxy first, or on Windows use the default unauthenticated
SOCKS5 listener explicitly:

```powershell
curl.exe --proxy socks5h://127.0.0.1:1080 --noproxy localhost https://ip.me
```

This sends a request to an external IP-check service. Substitute your actual
listener if changed; `socks5h` uses remote DNS and `--noproxy localhost` prevents
an inherited broad `NO_PROXY` setting from bypassing this test. Do not put proxy
passwords into public commands. On Linux, use `curl` with the same arguments.
Android/TV can use a proxy-capable app with remote DNS.

The destination must not match a DIRECT rule. Without a chain, expect the WARP
exit; with a chain, compare the result with **Current connection** and its final
exit. A public IP lookup alone does not prove IPv6, DNS or Kill Switch protection,
and WARP RTT measures only the WARP leg.

## 4. Change settings or add an exit

Keep endpoint selection and transport at **Automatic** for the initial test.
Automatic transport tries HTTP/3 with HTTP/2 fallback; it does not select L4.
For an optional exit, use [native Proton (experimental)](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN),
[Proton WireGuard import](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE)
or the [chain reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md).
For exceptions, use [Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS).

On Android, continued blocking after the VPN process ends requires both system
**Always-on VPN** and **Block connections without VPN**. Open their settings
from **Settings → Connection & protection → Open Always-on VPN settings**.
For connection or apply errors, follow [Troubleshooting and upgrades](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).
