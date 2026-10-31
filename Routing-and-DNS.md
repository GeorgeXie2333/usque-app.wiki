# Routing and DNS

[Wiki Home](https://github.com/GeorgeXie2333/usque-app/wiki/Home) · **English** · [简体中文](https://github.com/GeorgeXie2333/usque-app/wiki/Routing-and-DNS-zh-CN)

Applies to **Usque v0.3.3 official release**. Routing and DNS settings are shared
across WARP accounts. A chain exit does not override explicit direct rules or
Android app exclusions.

## 1. Add a custom rule

Open **Settings → Bypass settings → Custom routing rules**. Add an entry or
use **Paste rules**, with one domain, IP or CIDR per line. Select the action
for the entry or batch, then choose **Apply changes**:

| Action | Intended path | Example |
| --- | --- | --- |
| Direct (DIRECT) | Protected TCP/UDP direct egress outside the tunnel | `example.com` to bypass WARP and the chain for this name and its subdomains |
| Block (REJECT) | Refuse matching destinations | `ads.example.com` to block that subdomain |
| Through Usque (PROXY) | Current tunnel and selected chain exit | `service.example.com` to override a broader direct rule or an Ads match |

These are fictional targets for explaining rules. Enter the target alone and
choose its action in the UI; do not paste an action prefix, URL, path, port,
wildcard or regular expression into the target field.

More-specific domains and longer IP prefixes win; list order does not matter.
For example, a `REJECT ads.example.com` rule can coexist with a broader
`DIRECT example.com`. Conflicting actions for an identical normalized target
prevent saving. Correct the highlighted rows; identical rules are merged.
An explicit IP REJECT still blocks that connection address even when a domain
exception permits the name.

After editing custom rules, read the apply result and pending message, and reconnect when required. Saving a rule does not
prove it is active. Country, LAN and DNS changes also follow their apply and
reconnect requirements. See the [v0.3.3 routing reference](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/ROUTING.md).

DIRECT is a routing preference, not a guarantee that a failed direct attempt
will never use the tunnel. The release retains its protected tunnel fallback
for applicable failures; a known unavailable physical address family fails
locally. REJECT does not fall back to another route.

![Choose Direct, Block or Through Usque for each target; more-specific rules take priority.](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/routing-en.png)

Choose Direct, Block or Through Usque for each target; more-specific rules take priority.

## 2. Enable country direct rules or LAN access

Under **Bypass settings → Countries**, download the desired country's GeoIP
data, enable its switch and apply. Country GeoSite domain categories are
optional; without them, IP targets still use GeoIP but there is no country
domain match. Unknown destinations keep the tunnel route. Downloading data
alone does not enable a country. Missing/corrupt required data prevents use;
a failed update keeps the last valid cache.

For local devices, open **Settings → Advanced network settings → Routing &
protection → Allow local network**, then apply and reconnect when requested.
This selects a direct path to local-network destinations across supported
outputs. It does not expose your local proxy listener to other devices.
Explicit routing rules and Ads still take priority for traffic entering Usque.

## 3. Enable Ads or add an exception

Under Bypass settings, turn on **Ad and tracker blocking**, then apply.
Missing rules download and validate automatically. If the first download fails,
the preference can be saved while blocking remains inactive; read the status
and use **Retry**. **Rule details** shows sources, times and **Update now**.

While enabled, the app checks for updates at the relevant startup/connection
events when due, every seven days after success; failed checks retry after an
hour. It does not wake a closed app. Ads maintenance updates GeoSite, not country
GeoIP. Valid Ads changes apply to new requests without reconnecting; established
flows and applications' DNS caches are not forcibly cleared.

For a false positive, add a custom **PROXY** domain rule to keep the site in the
tunnel, or **DIRECT** if you intentionally want direct access. Apply that custom
rule using the normal v0.3.3 flow. A domain exception does not override an explicit
IP rejection. An unavailable Ads ruleset is not proof that blocking is active.

## 4. Choose the DNS setting for the path

| DNS setting | Location | Controls |
| --- | --- | --- |
| Direct DNS | **Settings → Advanced network settings → Direct DNS** | Names matched by country/custom-domain DIRECT rules; System is the default and sends matching queries outside the VPN |
| WARP DNS | **Settings → Advanced network settings → WARP DNS** | WARP tunnel DNS and chain-underlay hostname queries; Plain DNS, DoH or DoT |
| Final chain exit DNS | The selected chain configuration/provider | Final-exit queries; changing WARP DNS does not replace this policy |

![Configure WARP DNS and Direct DNS separately; enter the DoH URL, then Apply changes.](https://raw.githubusercontent.com/wiki/GeorgeXie2333/usque-app/images/v0.3.3/dns-en.png)

Configure WARP DNS and Direct DNS separately; enter the DoH URL, then Apply changes.

For encrypted **Direct DNS**, choose DoH or DoT, fill in your provider's fields,
then apply. DoH needs a full HTTPS URL, such as
`https://cloudflare-dns.com/dns-query`. DoT needs a certificate name such as
`one.one.one.one` and port `853`. Both require 1–8 bootstrap IPs belonging to
that resolver, such as `1.1.1.1` and `2606:4700:4700::1111` for Cloudflare.
New encrypted drafts prefill Cloudflare; existing values are retained. The
default stays System until you select and apply another mode. The encrypted
provider sees the names; connection failure does not fall back to plaintext.
See the [Direct DNS field guide](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/encrypted-direct-dns.md).

For **WARP DNS**, select Plain DNS, DoH or DoT and **Apply changes**. Changing
DNS on an established session reconnects it. Local proxies normally resolve
through the current exit; older saved local/server DNS overrides keep their
behavior. The Proxy page no longer provides DNS settings. See
[WARP DNS](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/WARP_DNS.md).

For **HTTP/SOCKS5 chain exits**, the default is verified Cloudflare DoH through
that proxy; explicit custom/non-default inherited DNS retains TCP. This is a
final-exit policy, not a physical-DNS fallback. See
[chain DNS choices](https://github.com/GeorgeXie2333/usque-app/blob/v0.3.3/docs/CHAIN_PROXY.md#http-and-socks5-exits--http-与-socks5-出口).

Apps using their own encrypted DNS can hide names from Usque, leaving IP rules
to classify captured traffic. These controls are not a system-wide firewall.
Test with a fresh request and follow [Troubleshooting](https://github.com/GeorgeXie2333/usque-app/wiki/Troubleshooting-and-upgrades)
if settings are pending or DNS fails.
