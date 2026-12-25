# Mac setup

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)

Usque v0.4.1 supports macOS 13 and later. Use system-wide VPN for traffic covered by your routing rules, the system proxy for apps that follow macOS proxy settings, or a local proxy for an individual app.

> **Upgrading from v0.4.0 or earlier?** [Back up before updating](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades#back-up-before-updating). The first launch migrates settings to schema 31. Older versions cannot read them. Keep the old installation, user data and system-protected credentials. A `config.json` export alone cannot restore them.

## 1. Download and install

1. Open Apple menu → **About This Mac** and check whether your Mac has Apple silicon or an Intel processor.
2. Open **Assets** on the [v0.4.1 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1). Download the macos-arm64 DMG for Apple silicon, or macos-x86_64 DMG for Intel.
3. Follow the [installation instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing) to verify the file and signature. Do not open it if they do not match.
4. Open the DMG, drag Usque to Applications, then open it from Applications.

The DMG uses the project’s self-signed certificate and has no Apple notarization. Verify the file and the project signer first. If macOS then asks for permission, use the confirmation in System Settings. Leave system security features enabled. [Verify the macOS signature](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/CODE_SIGNING.md#configure-and-verify-macos-release-signing)

## 2. Set up and connect

### Use system-wide VPN

1. During first setup, install the macOS background service from the permissions page. If you skipped it, open **Settings → macOS background service → Authorize and install**. Approve the macOS administrator prompt. Usque reopens after the first installation.
2. Set up a personal WARP account or [import an existing account](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer). In **Proxy → Device traffic**, turn on **TUN**.
3. Choose **Connect** on **Home**. Wait for **Connected**, then open a website in a browser covered by your routing rules. If the TUN switch is unavailable, check the service status in Settings. After updating the service, reopen Usque.

### Use the macOS system proxy

Install the same background service, then enable both **HTTP proxy** and **System proxy** on the **Proxy** page and connect. Apps that follow macOS proxy settings can now use Usque. You can leave TUN off if you only want the system proxy.

### Set up a local proxy in one app

Local HTTP and SOCKS5 proxies work even if you skipped the background service. Set up your WARP account, enable the proxy you want in **Proxy**, then connect from Home. Enter the matching address in the app’s proxy settings.

| Enabled in Usque | Address in the app | Port |
| --- | --- | --- |
| SOCKS5 proxy | 127.0.0.1 | 1080 |
| HTTP proxy | 127.0.0.1 | 8080 |

These are the defaults. If you changed them, use the values shown on Usque's **Proxy** page. For SOCKS5, enable the app's option to resolve names through the proxy if it offers one. If an app cannot be configured to use a proxy, these steps will not make it use the local proxy automatically.

### Example: Firefox

1. Enable the **HTTP proxy** in Usque and keep Usque connected. The default port is 8080.
2. In desktop Firefox, open Settings, search for “proxy” and open the connection settings. [Firefox connection settings](https://support.mozilla.org/en-US/kb/connection-settings-firefox)
3. Select Manual proxy configuration, enter 127.0.0.1 for the HTTP proxy and 8080 for its port, and select “Also use this proxy for HTTPS”. If you changed Usque's address or port, enter those values instead.
4. Save and open a website in Firefox. Firefox may be unable to connect when Usque is closed or disconnected. When you no longer need the proxy, restore the Firefox setting you used before.

## 3. Check

Open a site in an app using the VPN or proxy. You can check the public address of that request at [ip.me](https://ip.me). If it is unexpected, check your direct-routing rules. For the system proxy, also check that the app follows macOS proxy settings. For a local proxy, check its address and port.

Apps not configured to use the local proxy may still use the ordinary network. Proxy-only use also does not provide a system-wide VPN kill switch. One website check does not verify other apps or all network requests.

On Mac, Proton supports ordinary account sign-in and authenticator codes. If it asks for browser verification, use a Proton WireGuard or OpenVPN configuration. The Mac app does not include a guest sign-up or verification browser. [Import a Proton WireGuard configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE)

For help, see [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).
