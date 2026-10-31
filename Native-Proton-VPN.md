# Native Proton VPN (experimental)

[Wiki Home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN-zh-CN)

This guide describes **Usque v0.3.3 official release**. Open **Proxy → Chain
proxy → Proton VPN** to prepare a guest/account session and choose a WireGuard
exit after WARP. If you already have a provider-issued `.conf`, use the separate
[WireGuard import guide](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE).

Native Proton VPN is experimental. Guest access and eligible servers depend on
Proton. See the [Proton VPN guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/PROTON_VPN.md) for full setup details.

## 1. Prepare the Proton account

1. Under **Proton accounts**, choose **Continue as guest** or **Sign in to
   Proton**. If an account is already saved, use **Add account**. Preparation
   does not require a WARP identity or an active WARP connection.
2. For sign-in, enter your username and password in the app dialog. The password
   is used for authentication and is not saved. If requested, enter the six-digit
   **Authenticator code**. TOTP is supported; other required second-factor
   methods produce an unsupported error.
3. If verification is required, finish the official puzzle yourself. Android
   opens the window automatically; desktop offers **Complete verification**.
   Accepted verification closes the window and resumes setup. To cancel, use
   Android's **X**/Back or desktop **Cancel**.
4. Wait for the saved account and server list. Preparation alone does not select
   the account, apply the chain or start a VPN. If the result is unconfirmed,
   refresh status before starting another setup task.

Guest access and server eligibility depend on Proton. A rejected guest request
does not establish that account sign-in also fails. Do not keep retrying a rate
limit or treat a visible directory as completed VPN authorization.

![Choose Proton VPN in Chain proxy, add an account, then open its Server row.](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/proton-en.png)

Choose Proton VPN in Chain proxy, add an account, then open its Server row.

## 2. Select, apply and connect

1. Use the account's **Server** row to search by name, country or city, or choose
   **Automatic**. **Refresh list** updates the catalogue while disconnected.
2. Select the Proton account. This enables chain proxy in the draft. Select a
   registered WARP account for the outer connection and use Auto, HTTP/3 or
   HTTP/2 CONNECT-IP. **L4 cannot carry this WireGuard exit**.
3. Choose **Apply changes**, or **Apply and reconnect** when offered. If
   disconnected, connect explicitly from Home afterward. A server change can
   interrupt existing application connections.
4. Check **Current connection** and the account's running state, then test a
   fresh application request through an enabled output. Follow the
   [connection check](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start).

Choosing a server while connected requires Engine support. If unavailable,
disconnect first, choose and apply the server, then reconnect. Where
supported, the current connection stays in use until Apply; cancelling the
picker or discarding the draft does not switch it. Manual server unavailability
reports an error; choose another server or Automatic.

![Search by server name, country or city, or use Automatic.](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/proton-servers-en.png)

Search by server name, country or city, or use Automatic.

```text
Application → WARP / MASQUE → Proton VPN / WireGuard → Internet
```

All enabled outputs share the final exit. DIRECT and platform/app exclusions
retain their meaning. A saved account, a server list or a WireGuard handshake
alone does not establish final authorization.

## 3. Understand setup and verification traffic

Guest creation, sign-in, manual directory refresh and sign-out **first use system
HTTPS and DNS**. They follow current OS routes, an existing VPN and supported
environment proxy settings. Network failures may switch the task once to WARP;
wrong credentials, verification rejection and rate limiting do not trigger that
switch. WARP fallback needs an existing enrolled WARP account or a usable
underlay. It does not create an account or install a temporary system VPN.

On WARP fallback, verification uses a task-scoped local proxy and must pass its
preflight. Unsupported routing stops verification instead of silently using a
different path. Do not assume all account setup already travels through WARP.

Windows verification needs an installed compatible WebView2 runtime and supports
the offered CAPTCHA path. Linux needs compatible system WebKitGTK 4.1/4.0;
Android uses the system WebView. A missing runtime is an error. Complete the
puzzle manually; do not copy challenge URLs or credentials into an Issue.

## 4. Recover or remove

For an account/session error, read the inline message and reauthenticate if
requested. A failed connection is not a successful chain, and Usque does not
silently continue in WARP-only mode after terminal chain failure. To return to
ordinary WARP intentionally, turn off chain proxy and apply.

Refresh, sign-in and removal require the Proton account to be disconnected.
Choose **Remove account → Sign out and remove** to revoke this app's sessions
and remove local records. Failed revocation retains the local handles for an
explicit retry. **Forget locally** removes only local records without promising
remote revocation; revoke through Proton separately when needed. These actions
do not sign out other devices.

Proxy-only operation has no system-wide VPN Kill Switch. Android blocking after
the VPN process ends requires both system Always-on VPN and Block connections
without VPN. See [Troubleshooting](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades)
and the [chain reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md).
