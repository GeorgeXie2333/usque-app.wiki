# Troubleshooting and upgrades

[Wiki Home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades-zh-CN)

Applies to **Usque v0.3.3 official release**. Start by identifying the installed
version, platform, output mode, selected chain and exact sanitized error. Later
development fixes are not part of the v0.3.3 package merely because a source
manifest still has the same version number.

## 1. Find the failing stage

| Symptom | Check next |
| --- | --- |
| Ordinary WARP will not connect | Confirm account setup completed, keep endpoint/transport Automatic for the initial test and read the connection error. Inspect local diagnostics; if comparing H3 with H2, explicitly apply and reconnect. |
| WARP connects but the chain fails | Inspect the chain's Current connection and inline error. A saved configuration is not a live exit. Confirm the selected source, account and server, apply the selection and use a compatible transport. WireGuard/Proton do not support L4. |
| Connected but the browser shows the usual ISP | Check whether VPN/TUN is enabled, the browser uses the local proxy in proxy-only mode, Android includes the browser, and the test destination is not DIRECT. Use a fresh request. |
| An IP works but names fail | Check the DNS setting for the relevant path: Direct DNS, WARP DNS or final chain DNS. For imported WireGuard, preserve the provider's DNS, addresses and AllowedIPs. Do not remove DNS to force physical-network fallback. |
| Android selected apps work but other apps cannot connect | With Per-app proxy on, only checked apps use VPN. With system Block connections without VPN, unchecked apps are blocked. Newly installed apps need selection. |
| Saved settings are not active | Read the pending/apply result and reconnect when requested. v0.3.3 does not include later custom-rule live application. |
| Proton verification cannot open or complete | Check the inline error and compatible WebView2/WebKitGTK/system WebView. Guest rejection, bad credentials and rate limits are separate from network failure; see the native Proton guide. |
| Linux cannot access credentials or the service | Unlock the session Secret Service keyring, check required packages, use Install/Repair service when offered and restart Usque; see Linux setup. |

Follow [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start),
[Routing and DNS](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS),
[native Proton](https://github.com/GeorgeXie2333/usque-app/wiki/Native-Proton-VPN)
or [Linux setup](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup)
for the corresponding steps. L4 is experimental TCP proxy mode; Auto never
selects it, and ordinary UDP is unavailable without the supported OpenVPN TCP chain.

If **Unable to confirm whether network settings have taken effect** appears,
use **Refresh status**. This is local settings confirmation, not a website
reachability result. Refresh does not repeat a save or reconnect. If the warning
persists, follow its quit/reopen guidance and check settings; do not assume the
lost operation succeeded. See [settings confirmation](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/NETWORK_SETTINGS.md#unconfirmed-settings--设置结果未确认).

## 2. Run Network Doctor

1. Open **Settings → Tools → Network quality → Run Network Doctor**. Home has no
   Doctor shortcut in this release. Standard checks open Diagnostics.
2. Read each finding and suggested next step. Standard checks read local state
   without external requests or network-setting mutations.
3. For additional reachability checks, wait for completion, select **Deep**, then
   **Start diagnostics**. Review and confirm the described external requests
   before **Run deep checks**; cancel if you do not want them.
4. Use **Export diagnostic bundle** to review and save a local report. Nothing
   uploads automatically. Review its contents before sharing selected details.

**Unavailable**, **skipped** and **unknown** are not passes or zero measurements.
HTTP/2 loss and PMTU are unavailable. Deep QUIC probing is skipped while a
connection is active/starting/stopping or a safe disconnected state is unknown.
Network Doctor cannot detect physical-network DNS or Kill Switch leaks and does
not certify the full Proton chain. See [Network Doctor](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/network-doctor.md).

## 3. Upgrade and plan backups

Download only [verified official packages](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3).
In-app updates require confirmation before download and installation. Windows
uses its platform installer, Android requests installer approval, and Linux
requires the same architecture/format and verified signed manifest.

**v0.3.3 uses configuration schema 26.** v0.3.1 uses 24, v0.3.0 uses 23 and
v0.2.9 uses 21. Newer configuration is saved on first launch; v0.3.1 and older
cannot read it. Windows recovery journal version 6 also has compatibility
limits. Windows installer downgrades are rejected, with no reverse migration.
The development branch's schema 28 and scenes are not this release's contract.

If you may need an older version, arrange a complete backup of the old
installation and user data, including platform-protected credentials, before
upgrading, and ask the maintainer for device-specific restoration guidance.
A copied config, diagnostic bundle or WARP Secret export is not a complete
backup. Reinstalling an older package does not undo migration. Do not edit
`schema_version` or delete recovery records to bypass compatibility checks.
See [configuration compatibility](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md#configuration-compatibility-when-upgrading).

## 4. Handle installation or recovery errors

- **Windows publisher warning:** pre-1.0 packages use the fixed project
  self-signed identity. Verify the package hash and certificate SHA-256 against
  the release. Do not disable antivirus/firewall or import a certificate merely
  to hide the warning. A mismatched file or signer must not be used.
- **Adapter remains after disconnect:** Windows retains it for reuse; full app
  exit starts removal. An explicit removal/recovery error needs investigation.
- **Recovery or uninstall fails:** keep the error and recovery records. Do not
  delete services, adapters, journals, routes or firewall state to force removal.
  If v0.2.4 cannot uninstall, the installation guide describes upgrading with a
  verified v0.2.5-or-later official package before retrying removal.
- **Data retention:** Windows removal keeps personal data unless its explicit
  delete-data option is selected; Linux packages also preserve it. Android
  uninstall removes app-private data and Keystore entries. Secret exports
  cannot be reimported into Usque after reinstalling.

Full steps are in [Installation and removal](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/INSTALLATION.md).
For ordinary bugs, search [Issues](https://github.com/GeorgeXie2333/usque-app/issues)
and share only the version, platform, output/chain and sanitized error or
selected reviewed evidence. Never publish raw bundles, credentials or private
configurations. Suspected leaks and vulnerabilities go through the private
[security policy](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/SECURITY.md).
