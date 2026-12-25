# Common problems and updates

[Guide home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)

This guide covers Usque v0.4.1. When a problem occurs, note your device, Usque version and the error shown on screen.

## Back up before updating

**Back up before the first launch of v0.4.1.** Usque migrates settings to schema 31 so it can save a VPN Gate country. v0.4.0 and earlier cannot read the migrated settings. Reinstalling an older app cannot reverse the migration. Windows also rejects installer downgrades.

1. Back up the old installation and your user data, including the credentials protected by your operating system. If you need a way back, confirm the restore procedure for your device with the maintainer before updating.
2. A `config.json` export can move one WARP account. Keep a full backup for settings, other accounts and recovery records. A diagnostic bundle also cannot restore the installation. [Move a WARP account](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer)
3. Use the in-app update or choose the matching package from the [v0.4.1 downloads](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.4.1). For a manual update, verify the file and signer. On Linux use the same package format. Allow for a brief disconnection during the update. [Upgrade compatibility](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#configuration-compatibility-when-upgrading)

If the update fails, keep the data and recovery records. Changing a version field or deleting a recovery record can make restoration harder.

## I cannot connect

1. Check that the device itself can go online and that your WARP account is ready under **Profiles → Manage accounts**.
2. To test ordinary WARP, open [the exit picker on Home](https://github.com/GeorgeXie2333/usque-app/wiki/Choose-an-exit) and choose **WARP → Default** if you are comfortable using that exit. This replaces a chain or region and reconnects immediately if connected.
3. Read the error on Home or the relevant page. If a settings result is unconfirmed, choose **Refresh status** before retrying; do not submit the same action repeatedly.
4. If needed, open **Settings → Tools → Network quality → Run network diagnostics** and read the results. Standard checks read local state. Deep checks send test requests after you confirm, and can be cancelled.

## Connected, but an app cannot go online

- On **Proxy**, check that the VPN/TUN or local proxy you need is enabled.
- Use the active proxy listener shown on **Proxy**. A new port in the editor takes effect after **Apply changes**. [Mac setup](https://github.com/GeorgeXie2333/usque-app/wiki/Mac-setup)
- If a Windows program lost direct access after a reconnect, check the active count and approve it again. [Windows per-app routing](https://github.com/GeorgeXie2333/usque-app/wiki/Windows-per-app-routing)
- On Android, check which apps are included in the active VPN mode. If **Block connections without VPN** is enabled, Android blocks unchecked apps in **Proxy only selected apps** and checked apps in **Bypass selected apps**. [Android per-app VPN](https://github.com/GeorgeXie2333/usque-app/wiki/Android-per-app-VPN)
- Check for direct or blocking rules. After a change, read the apply result and reopen the site.
- For Proton or VPN Gate, check **Current connection** on the chain proxy page. If no eligible server remains in the selected country, choose another exit. [VPN Gate country selection](https://github.com/GeorgeXie2333/usque-app/wiki/VPN-Gate)

## Keep Android apps blocked after the VPN ends

The in-app protection cannot keep working after the VPN process ends. To keep blocking connections without a VPN, enable both **Always-on VPN** and **Block connections without VPN** in Android's system settings. You can open them from Usque's **Settings → Connection & protection → Open Always-on VPN settings**. System prompts may differ by device.

System blocking can also prevent apps outside the VPN from going online. A local proxy alone does not provide a system-wide VPN kill switch.

## Installation or removal fails

- If the file or signature does not match, do not continue or disable system security features to bypass the warning.
- **Windows.** Uninstall keeps personal data unless you choose to delete it. If Usque reports that it could not remove its firewall rules, removal stops. Keep the error and recovery records and use the uninstall window’s details when reporting the problem. Some other cleanup can finish after a restart or a later reinstall. [Windows uninstall](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md#uninstall)
- **Android.** Uninstall removes the app’s private data and credentials. Export an account beforehand if you want to import it again. On Linux, an installed AppImage background service must be removed separately. [Move a WARP account](https://github.com/GeorgeXie2333/usque-app/wiki/WARP-account-transfer) · [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup)
- If removal or network restoration fails, keep the error and recovery records. Do not delete services, network settings or recovery records yourself. See the [installation and removal instructions](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/docs/INSTALLATION.md).

## Get help

Search existing [Issues](https://github.com/GeorgeXie2333/usque-app/issues) first. Include the device, version, whether you use VPN or a local proxy, the steps and an error message you have reviewed.

Diagnostic bundles are saved locally and are not uploaded automatically. Review them before sharing. Never post passwords, private keys, complete VPN configurations, verification details or raw diagnostic bundles. Report suspected privacy leaks or security problems privately using the [security policy](https://github.com/GeorgeXie2333/usque-app/blob/v0.4.1/SECURITY.md).
