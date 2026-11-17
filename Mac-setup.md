# Mac setup

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup-zh-CN)

Usque v0.3.5 supports macOS 13 and later. The release provides local proxies; it does not provide a system-wide VPN.

## 1. Download and install

1. Open Apple menu → **About This Mac** and check whether your Mac has Apple silicon or an Intel processor.
2. Open **Assets** on the [v0.3.5 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.5). Download the macos-arm64 DMG for Apple silicon, or macos-x86_64 DMG for Intel.
3. Follow the [installation instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.5/docs/INSTALLATION.md#verify-before-installing) to verify the file and signature. Do not open it if they do not match.
4. Open the DMG, drag Usque to Applications, then open it from Applications.

The package uses the project's signature and is not notarized by Apple, so macOS may ask you to explicitly confirm opening it. Verify the file and source before deciding to continue. Do not disable system security features to install it.

## 2. Set up and connect

1. Open Usque and follow the prompts to set up a WARP account.
2. Open **Proxy** and enable the **SOCKS5 proxy** or **HTTP proxy**.
3. Return to **Home**, choose **Connect**, and wait for **Connected**.
4. In each app you want to use with Usque, open its network or proxy settings and enter the matching address:

| Enabled in Usque | Address in the app | Port |
| --- | --- | --- |
| SOCKS5 proxy | 127.0.0.1 | 1080 |
| HTTP proxy | 127.0.0.1 | 8080 |

These are the defaults. If you changed them, use the values shown on Usque's **Proxy** page. For SOCKS5, enable the app's option to resolve names through the proxy if it offers one. If an app cannot be configured to use a proxy, these steps will not make it use the local proxy automatically.

### Example: Firefox

1. Enable the **HTTP proxy** in Usque and keep Usque connected. The default port is 8080.
2. In desktop Firefox settings, find Proxy settings under Privacy & Security and choose Configure proxy. If you cannot find it, see [Firefox's instructions](https://support.mozilla.org/en-US/kb/connection-settings-firefox).
3. Select Manual proxy configuration, enter 127.0.0.1 for the HTTP proxy and 8080 for its port, and select “Also use this proxy for HTTPS”. If you changed Usque's address or port, enter those values instead.
4. Save and open a website in Firefox. Firefox may be unable to connect when Usque is closed or disconnected. When you no longer need the proxy, restore the Firefox setting you used before.

## 3. Check

Open a website in the app you configured. You can also visit [ip.me](https://ip.me) to see the address shown for that request; the site receives the request. If the website fails, check that Usque is connected, the matching proxy is enabled, and the address and port match.

Apps not configured to use the local proxy may still use the ordinary network. Proxy-only use also does not provide a system-wide VPN kill switch. One website check does not verify other apps or all network requests.

Proton account sign-in on Mac is experimental. Guest registration and the built-in verification window are unavailable. If sign-in asks for browser verification, cancel and [import a Proton configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE) instead. Real account and network use remains under validation.

For help, see [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).
