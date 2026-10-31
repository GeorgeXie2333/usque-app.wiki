# Linux setup

[Wiki Home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Linux-setup-zh-CN)

Applies to **Usque v0.3.3 official release** on Ubuntu 22.04+, Debian 12+ and
supported Fedora, with systemd and GNOME/KDE on X11 or Wayland. See the
[Linux guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/LINUX_DESKTOP.md) for further installation and maintenance details.

## 1. Choose one package format

| Machine | Architecture in filenames | Formats |
| --- | --- | --- |
| Generic x86-64 | `amd64` | AppImage, deb for Debian/Ubuntu, rpm for Fedora |
| ARM64 | `arm64` | AppImage, deb for Debian/Ubuntu, rpm for Fedora |

Linux amd64 uses generic x86-64; the Windows x64-v2 CPU requirement does not
apply. Obtain files from [the v0.3.3 release](https://github.com/GeorgeXie2333/usque-app/releases/tag/v0.3.3).
For example, choose `usque-v0.3.3-linux-amd64.deb`. Do not mix AppImage service,
deb and rpm installations. Change format only after removing the existing
system installation through its supported removal path.

## 2. Verify before running or authorizing

Compare the complete package SHA-256 with `SHA256SUMS` and GitHub's asset
digest. Also verify the architecture's Ed25519 manifest and compare the exact
package's hash and size with its entry. For amd64, obtain:

- `usque-v0.3.3-linux-amd64.manifest.json`;
- `usque-v0.3.3-linux-amd64.manifest.json.sig`;
- the trusted [release-public-key.hex](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/packaging/linux/release-public-key.hex).

Save the public key's raw text as `release-public-key.hex`, not the GitHub HTML
page. With those files in the current directory, verify without launching the
AppImage or installing a package:

```shell
python3 -c 'from pathlib import Path; key=Path("release-public-key.hex").read_text().strip(); assert len(key)==64; Path("usque-public.der").write_bytes(bytes.fromhex("302a300506032b6570032100"+key))'
openssl pkeyutl -verify -pubin -keyform DER -inkey usque-public.der -rawin -in usque-v0.3.3-linux-amd64.manifest.json -sigfile usque-v0.3.3-linux-amd64.manifest.json.sig
sha256sum usque-v0.3.3-linux-amd64.AppImage
```

Require `Signature Verified Successfully` and matching package hash and size.
Replace `amd64` with `arm64`, and the final package suffix with `deb` or `rpm`
as appropriate. Do not accept a replacement public key from an untrusted
download. The AppImage's own first-run verifier cannot authenticate itself
before execution; finish this independent check before administrator approval.

## 3. Install and prepare the service

- **deb/rpm:** install the verified file with your distribution's package
  manager. It installs the root-owned service and a normal user desktop app.
  Launch Usque as your desktop user. Installing the service does not connect.
- **AppImage:** make the verified file executable and launch it as your desktop
  user. Account/local-proxy work does not require copying a service into the
  system. For VPN/TUN, choose **Background service → Install service** in setup
  or Settings and approve the administrator request. Restart Usque afterward
  so it uses the matching Engine from `/usr/lib/usque`.

AppImage service setup requires `nftables`, `systemd`, and `libsecret-1-0`
(Debian/Ubuntu) or `libsecret` (Fedora), plus a compatible session keyring.
Missing dependencies and cancelled authorization can be fixed and retried;
the installer does not install dependencies automatically. Without FUSE, extract
the verified AppImage as your normal user and launch `squashfs-root/AppRun`;
see the tagged guide for extracted-image update limits.

![For AppImage, install the background service from Settings, then restart Usque.](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/linux-service-en.png)

For AppImage, install the background service from Settings, then restart Usque.

## 4. Unlock credentials and connect

Unlock a Secret Service keyring in your desktop session, such as GNOME Keyring
or compatible KWallet. It protects credentials and imported chain profiles.
Installing the root service does not unlock your keyring, and Usque does not
fall back to plaintext. Retry after unlocking a missing/locked keyring.

Complete account setup, choose outputs in Proxy and connect explicitly from
Home using [Quick start](https://github.com/GeorgeXie2333/usque-app/wiki/Quick-start).
System proxy requires HTTP output and supported GNOME/KDE session settings.
If a compatible tray host is absent, the window stays visible and close-to-tray
is disabled. Wayland window placement is controlled by the compositor.

**TUN affects container and VM networks:** its session guard drops forwarded
IPv4/IPv6 traffic, including Docker/Podman/libvirt bridge traffic, independently
of the Kill Switch setting. Use local proxies for those workloads or disconnect
TUN; do not flush the firewall to bypass the guard.

## 5. Repair, update or remove

Use **Background service → Repair service** when offered, then restart Usque.
For a missing/incompatible deb/rpm service, reinstall the matching verified
package through its package manager. After system library replacement followed
by an Agent restart, restart Usque before reconnecting TUN.

Updates require confirmation, matching architecture/format and signed-byte
verification. Remove deb/rpm through the package manager. For AppImage service
removal, follow the installed maintenance helper's authorized removal procedure
in the tagged Linux guide; deleting the AppImage alone leaves the service.
Packages preserve personal data; **Clear all data** is a separate explicit action.

Recovery must finish before service removal. On failure, keep the error and
`/var/lib/usque` recovery records. Do not delete journals, flush nftables, reset
routes or overwrite `/etc/resolv.conf`. Follow [Troubleshooting](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades).
