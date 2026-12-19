# AdGuard Filters

Personal AdGuard Home filter lists: an allowlist that keeps work/streaming/Apple
services working, and a blocklist that catches mobile game ad networks getting
past the main lists. Rules are scoped by client where it matters, so the kids'
and Meg's devices are mostly unaffected.

## Files

### `adguard-allowlist.txt`
Enables:
- **Work**: AWS/Amazon corporate domains, Microsoft 365/Teams/SharePoint, Slack, Ping Identity
- **Streaming/social on Dom's devices**: TikTok, Apple Music, Reddit
- **Apple system services**: push notifications, iCloud, location services, App Store
- **Finance/shopping**: Bank of America, TurboTax/Intuit, Instacart, eBay tracking
- **Child-tagged devices** (`user_child`): game ad/reward SDKs so kids' games function

### `adguard-block-filters.txt`
Blocks mobile ad networks (Amazon APS, TikTok Pangle, Mintegral, InMobi,
Xandr, Unity, AppLovin, ironSource, Chartboost, Vungle, Fyber, Google ad
serving, programmatic exchanges, Taboola/Outbrain, Criteo) **only for
Dom's iPhone and the Tailscale VPN client**.

Deliberately not blocked: `a2z.com` (work), `graph.facebook.com`,
Google APIs/maps, TikTok analytics (allowlisted), `ring.com`,
`sponsored-ads.amazon.com`.

## Installation

Add each file as a custom list so AdGuard Home auto-updates it:

1. **Filters → DNS allowlists → Add allowlist → Add a custom list**
   `https://raw.githubusercontent.com/dadeboni/adguard-filters/main/adguard-allowlist.txt`
2. **Filters → DNS blocklists → Add blocklist → Add a custom list**
   `https://raw.githubusercontent.com/dadeboni/adguard-filters/main/adguard-block-filters.txt`

Alternatively paste the contents into **Filters → Custom filtering rules**.

## Customizing

Many rules use `$client='Name'` to scope them to specific devices. Update the
names to match your AdGuard Home clients (**Settings → Client settings**):

- `Dom\'s Iphone` — note the escaped apostrophe; unescaped quotes can make
  AdGuard Home reject the rule
- `Meg\'s Iphone`
- `Tailscale VPN`
- `192.168.86.27` — a specific device IP

Multiple clients can share one rule: `$client='A'|'B'`.
Child rules use `$ctag='user_child'` — assign that tag under
**Settings → Client tags**, or delete that section.

## Syntax notes

- `@@||domain.com^$important` — allowlist (unblock), takes priority
- `||domain.com^` — block; also matches **all subdomains**, so separate
  `*.domain.com` rules are redundant
- `$client='name'` / `$ctag='tag'` — scope to a client or client tag

## Caution

The Microsoft section allowlists `azurewebsites.net` and `windows.net`
wholesale. Those host arbitrary customer content, so anything hosted there is
unblocked too. Narrow to specific hostnames if nothing breaks. Same idea for
the child-tag section: it intentionally lets ad SDKs through on kids' devices
so games work — delete it if you'd rather block ads there.

## License

Public domain. Use however you'd like.

---

**Last Updated:** December 19, 2026
