# Usque user guide

**English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN)

Usque helps you connect using Cloudflare WARP. These guides cover **Usque v0.4.1**, from installation and your first connection to solving common problems.

Usque is an independent project and is not affiliated with Cloudflare or Proton.

> **Upgrading from v0.4.0 or earlier?** [Back up before updating](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades#back-up-before-updating). The first launch migrates settings to schema 31. Older versions cannot read them. Keep the old installation, user data and system-protected credentials. A `config.json` export alone cannot restore them.

## New here?

1. Open the [v0.4.1 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1) and choose a file for your device.
2. Follow [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start) to install Usque, set up an account and connect.
3. Open a browser or another app and check that it is using the Usque connection.

| Device | System needed | Download |
| --- | --- | --- |
| Windows | Windows 10 2004 or later | Windows x64-v2 EXE for a compatible 64-bit PC, or Windows ARM64 EXE for an ARM PC |
| Mac | macOS 13 or later | macOS arm64 DMG for Apple silicon; macOS x86_64 DMG for Intel |
| Linux | Ubuntu 22.04, Debian 12, a supported Fedora version or later | See [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup) |
| Android phones, tablets and TV | Android 8.0 or later | Choose the APK for your device, or the universal APK if unsure |

For manual Windows installation, use the EXE. Usque uses the MSI for in-app updates. Before installing, match the package against `SHA256SUMS` and verify the signer. [Installation and verification](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing)

> **Mac users** can enable system-wide VPN or the system proxy after installing the background service in setup or Settings. Local HTTP and SOCKS5 proxies are also available for individual apps. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup)

## What would you like to do?

| Task | Guide |
| --- | --- |
| Install and make a first connection | [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start) |
| Switch between default WARP, a WARP country and a chain proxy | [Choose an exit](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit) |
| Let selected Windows programs connect directly for one session | [Windows per-app routing](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing) |
| Share a private service or website from a desktop | [Cloudflare Tunnel](https://github.com/GeorgeXie2333/usque-app/wiki/Cloudflare-Tunnel) |
| Set up system-wide VPN or a local proxy on Mac | [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup) |
| Install and connect on Linux | [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup) |
| Save and switch between favorite settings | [Using scenes](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes) |
| Send some websites directly or block ads | [Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) |
| Move a WARP account to another device | [Import and export an account](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer) |
| Test WARP endpoints and switch from Home | [Endpoint subscriptions](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions) |
| Choose which Android apps use the VPN | [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN) |
| Choose a country or a specific volunteer server | [VPN Gate](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate) |
| Use Proton VPN after WARP | [Sign in to Proton](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) · [Import a Proton configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE) |
| Fix a connection, update or uninstall problem | [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) |

Usque downloads the matching `.utb` connector for Cloudflare Tunnel. The iOS [community port](https://github.com/huangyebiaoke/usque-ios) is maintained separately and requires you to sign the IPA yourself.

## Before you begin

- “Connected” means Usque is connected to WARP. To use that connection in an app, also turn on the appropriate VPN or proxy and check the app's settings.
- A local proxy only handles apps configured to use it. Other apps may continue using the ordinary network.
- Never post passwords, private keys, complete configurations or unchecked diagnostic bundles. Report suspected privacy or security problems privately using the [security policy](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/SECURITY.md).

For more information, see the [v0.4.1 documentation index](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/README.md).
