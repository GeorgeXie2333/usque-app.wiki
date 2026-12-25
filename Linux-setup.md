# Linux setup

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)

Usque v0.4.1 supports Ubuntu 22.04+, Debian 12+ and supported Fedora versions with systemd. Its system proxy works in GNOME, KDE, Cinnamon and DDE (deepin). For a minimal or customized installation, check the requirements in the Linux reference below.

> **Upgrading from v0.4.0 or earlier?** [Back up before updating](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades#back-up-before-updating). The first launch migrates settings to schema 31. Older versions cannot read them. Keep the old installation, user data and system-protected credentials. A `config.json` export alone cannot restore them.

## 1. Download a package

1. Open the [v0.4.1 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1) and expand **Assets**.
2. Choose the file for your device: linux-amd64 for a standard 64-bit PC, or linux-arm64 for an ARM computer.
3. Ubuntu and Debian users normally choose deb; Fedora users normally choose rpm. AppImage is another option. Keep using the same format for updates. Remove the existing system installation before changing formats.
4. Before installing or running it, verify the file and signature using the [Linux instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/LINUX_DESKTOP.md#choose-and-verify-a-package). If verification fails or you are unsure how to do it, ask someone familiar with Linux before running the file or granting administrator permission.

## 2. Install and open

- **Fedora Atomic** (Silverblue or Kinoite) uses rpm-ostree. Follow the [Atomic desktop instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/LINUX_DESKTOP.md#fedora-atomic-desktops) to layer the verified RPM, reboot into the deployment and check the service. Use rpm-ostree for updates too. Disconnect, wait for recovery and quit Usque before changing the deployment.
- **deb or rpm on other systems** — open the verified file with your system's software installer and follow its prompts. Then open Usque from the applications menu.
- **AppImage:** allow the verified file to run as a program, then open it. Local proxy use does not require installing the background service. To use VPN/TUN, choose **Background service → Install service** in setup or Settings and approve the system prompt. Restart Usque afterwards.

If a required component is missing, follow the on-screen prompt or the [Linux instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/LINUX_DESKTOP.md#install-and-start). You can also retry after cancelling permission.

## 3. Set up and connect

1. If asked, unlock the keyring in your desktop session. It protects account information; installing the background service does not unlock it.
2. Register a WARP account or [import a trusted account file](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer). Start Usque as your logged-in desktop user.
3. Open **Proxy** and enable **TUN** or a local proxy, as needed.
4. Choose **Connect** on Home and follow [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start#4-connect-and-check) to check the result.

If other apps or virtual machines lose network access, first disconnect TUN and consult the [Linux guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/LINUX_DESKTOP.md). TUN can affect networking for containers and virtual machines.

To use the desktop’s system proxy, enable both **HTTP proxy** and **System proxy**. If the desktop tray disappears, Usque keeps its window visible. Your saved close-to-tray preference takes effect again when the tray returns.

## 4. Repair, update and remove

If there is a background service problem and the page offers it, choose **Repair service**, then restart Usque. For deb or rpm, you can also reinstall the verified package of the matching version with the system package manager.

For an update, choose the same device and installation format and verify the file. Use the system package manager to remove deb or rpm. If you installed the AppImage background service, follow the [Linux removal instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/LINUX_DESKTOP.md); deleting the AppImage alone does not remove that service. Removal normally keeps personal data; clearing data is a separate action.

If network restoration or removal fails, keep the error and recovery records. Do not delete them or clear the firewall yourself. See [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).
