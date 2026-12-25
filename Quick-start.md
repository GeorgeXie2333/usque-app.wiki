# Quick start

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start-zh-CN)

This guide covers Usque v0.4.1. Start with an ordinary WARP connection before trying other features.

> **Upgrading from v0.4.0 or earlier?** [Back up before updating](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades#back-up-before-updating). The first launch migrates settings to schema 31. Older versions cannot read them. Keep the old installation, user data and system-protected credentials. A `config.json` export alone cannot restore them.

## 1. Download and install

1. Open the [v0.4.1 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1) and expand **Assets**.
2. Choose a file for your device:
   - **Windows:** choose the windows-x64-v2 EXE for a compatible 64-bit PC, or the windows-arm64 EXE for an ARM PC. Use the EXE for manual installation. The MSI files are for in-app updates.
   - **Mac:** choose the macos-arm64 DMG for Apple silicon, or macos-x86_64 DMG for Intel. Check the chip in Apple menu → About This Mac.
   - **Linux:** Ubuntu and Debian normally use deb; Fedora normally uses rpm. AppImage is another option. First read [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup).
   - **Android and Android TV:** choose the APK for your device, or android-universal if you are unsure.
3. Follow the [installation instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#verify-before-installing) to verify the file and signature. Do not install if they do not match.
4. Open the file and follow the system prompts. Windows asks for administrator permission; Android may ask to allow installation from the browser or file manager. For a Mac, see [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup).

## 2. Set up a WARP account

1. Open Usque and read the first-use prompts.
2. Register a personal WARP account and enter an optional License Key, or choose **Import config.json** if you already have a trusted account file. [Move a WARP account](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer)
3. If setup is interrupted, use **Check result** or **Continue with saved account** when offered before trying registration again. Avoid repeated registrations.
4. Afterwards, open **Profiles → Manage accounts** to view or manage accounts. One WARP account is used at a time.

An exported `config.json` contains one account’s credentials in plain text. Store it privately.

## 3. Choose how apps use the connection

Open **Proxy** and check the switches you need:

- **Windows and Linux:** turn on **TUN** under **Device traffic** to let device traffic use the connection according to your settings.
- **Android:** turn on **VPN** under **Device traffic**. The system asks for permission when first needed, and may disconnect another VPN.
- **Mac.** Install the background service during setup or in **Settings → macOS background service**, then turn on **TUN** for system-wide VPN. To use the system proxy, enable **HTTP proxy** and **System proxy**. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup)
- **For individual apps:** enable the appropriate **SOCKS5 proxy** or **HTTP proxy**, then enter the address in the app's network settings. The defaults are 127.0.0.1:1080 and 127.0.0.1:8080 respectively. If you changed a port, use the active listening address and port. Choose **Apply changes** to submit any pending edits.

A local proxy only handles apps configured to use it. If all switches are off, Usque can be connected without providing a way for apps to use the connection.

Android can send all apps through the VPN, include only the apps you check, or bypass the apps you check. With Android’s **Block connections without VPN** on, apps outside the VPN are blocked. [Choose which Android apps use the VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)

## 4. Connect and check

1. Return to **Home**, choose **Connect**, and wait for **Connected**.
2. On a device using the VPN, open a browser included in the VPN and visit a familiar website.
3. When using only a local proxy, configure the browser or another app first, then open a website from that app.
4. Check the exit IP and country on Home or in connection details. Usque asks Cloudflare for this information. If the browser uses a different address, check the proxy, per-app selection and direct rules.

Opening a website confirms that one request worked. It does not verify every app, every network request or protection after disconnection.

## 5. Next steps

- [Choose an exit on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit) to switch countries or use a chain. Switching while connected reconnects immediately.
- [Allow a Windows program to connect directly](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing) for this VPN session.
- Save different connection choices with [scenes](https://github.com/GeorgeXie2333/usque-app/wiki/Scenes).
- Compare WARP endpoints and switch from Home using [endpoint subscriptions](https://github.com/GeorgeXie2333/usque-app/wiki/Endpoint-subscriptions).
- Use Proton VPN after WARP by [signing in](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN) or [importing a Proton configuration](https://github.com/GeorgeXie2333/usque-app/wiki/Proton-VPN-over-MASQUE).
- If you cannot connect or a change has not taken effect, see [Common problems and updates](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).

For optional tuning, **Settings → Advanced network settings → MASQUE multiplexed connections** lets you choose 1 to 8 connections; the default is 1. Choose **Apply changes** after editing; an active connection reconnects. More connections use more resources and do not guarantee higher speed, so leave the default if unsure.
