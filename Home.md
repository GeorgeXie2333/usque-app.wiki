# Usque Wiki

**English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Home-zh-CN)

Usque is an unofficial Cloudflare WARP client for **Windows, Linux, Android and
Android TV**. It combines system VPN/TUN, SOCKS5 and HTTP outputs in a native
Flutter interface powered by a Rust MASQUE engine.

These guides describe the **v0.3.3 official release**. Download verified packages
from [that release](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3).
Product references below are pinned to its tag. Development-branch features,
including local connection scenes and live custom-rule application, are outside
these guides. Check your installed version before following instructions.

## Start here

| Device | Minimum system | Package |
| --- | --- | --- |
| Windows | Windows 10 2004, build 19041; x86-64-v2 CPU for x64 | Native x64-v2 or ARM64 EXE; MSI is reserved for in-app updates |
| Linux | Ubuntu 22.04+, Debian 12+, supported Fedora; systemd | Generic amd64 or arm64, in AppImage, deb or rpm format |
| Android / Android TV | Android 8.0, API 26 | arm64-v8a, x86_64 or armeabi-v7a APK; universal APK if the ABI is unknown |

1. Choose an official package and verify its hash and signing identity before
   installing. Linux also requires its signed manifest check.
2. Complete setup and register a Consumer WARP account. A WARP License Key is
   optional; new WARP Secret imports are not supported.
3. Open **Proxy**, choose the VPN/TUN or local proxy outputs, then connect from
   Home. A connected WARP session, an enabled output and an application using
   that output are three separate things.

Follow [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start)
for the controls, defaults and a connection check. For installation, upgrades
and removal, see [the v0.3.3 installation guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md).

## Choose an optional chain exit

```text
Application → WARP / MASQUE → selected chain exit → Internet
```

Open **Proxy → Chain proxy** for OpenVPN, WireGuard, WARP via WireGuard,
Proton VPN, VPN Gate, HTTP or SOCKS5. The chain is off by default. Saving a
configuration or browsing a source does not establish a connection; select,
apply and check **Current connection**. Explicit direct rules still apply.

For Proton VPN, choose the guide matching your workflow:

- [Native Proton VPN (experimental)](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN):
  guest/account preparation, manual verification and server selection. Live
  authentication and complete native-tunnel validation remain limited.
- [Import a Proton WireGuard configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE):
  download your own `.conf`, import it under **WireGuard**, then select and apply.

Neither WireGuard path supports experimental L4. See
[the chain reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md)
for other exits and their DNS and traffic limits.

## Find a guide

| Task | Guide |
| --- | --- |
| Make your first connection or use a local proxy | [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start) |
| Install Linux, unlock the keyring or set up its service | [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup) |
| Choose direct, blocked or tunneled destinations; configure DNS | [Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS) |
| Investigate a connection, upgrade or recovery problem | [Troubleshooting and upgrades](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades) |
| Generate or import a WARP WireGuard exit | [WARP via WireGuard](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/WARP_WIREGUARD.md) |
| Understand TCP-only experimental L4 | [L4 reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/L4_PROXY.md) |
| Find technical references | [v0.3.3 documentation index](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/README.md) |

## Protection and help

Proxy-only operation covers applications configured to use the proxy and does
not provide a system-wide VPN Kill Switch. On Android, blocking after the VPN
process ends requires both system **Always-on VPN** and **Block connections
without VPN**. See [Android setup](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#android-and-android-tv).

For ordinary bugs, search [Issues](https://github.com/GeorgeXie2333/usque-app/issues)
and provide the version, platform, output mode and sanitized error. Never post
private keys, real VPN configurations or raw diagnostic bundles. Report
suspected leaks, credential exposure or vulnerabilities privately under the
[security policy](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/SECURITY.md).
Contributors should follow the [current contribution rules](https://github.com/GeorgeXie2333/usque-app/blob/main/CONTRIBUTING.md).

Usque is independent of Cloudflare and Proton. A successful connection check
does not prove leak protection or better performance. macOS is not built or
released, and this release has no iOS app.
