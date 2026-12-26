# Shadowrocket RULE-SET Lists

Sanitized, credential-free Shadowrocket `RULE-SET` `.list` files used by a slim static `.conf` skeleton.

> **Security notice**: This repository intentionally contains **only** generic public routing rules. No proxy credentials, server addresses, subscription URLs, or personal/work private domains are stored here.

## Rule-Set Files & Recommended Order

Add these rules **in this exact order** (after Tailscale, `DOMAIN,raw.githubusercontent.com,DEFAULT`, bootstrap/local private rules, and selective QUIC reject rules, and before `GEOIP,private` / `GEOIP,CN` / `FINAL`):

| Order | File | Suggested Policy | Options | Purpose |
| --- | --- | --- | --- | --- |
| 1 | `rules/telegram.list` | `TELEGRAM` | `no-resolve` | Telegram domains & IP ranges |
| 2 | `rules/google-static.list` | `DEFAULT` | — | Google static CDN & ads/analytics (kept off dedicated chain IP) |
| 3 | `rules/chain.list` | `CHAIN` | — | AI services, Google core/auth, and Bitwarden |
| 4 | `rules/apple-proxy.list` | `DEFAULT` | — | Apple proxy exceptions (must precede `direct.list`) |
| 5 | `rules/fast.list` | `RELAY` | — | Bandwidth-heavy social/media sites |
| 6 | `rules/direct.list` | `DIRECT` | `no-resolve` | China / direct domains & IP ranges |
| 7 | `rules/proxy.list` | `DEFAULT` | `no-resolve` | Common overseas domains & IP ranges |

## Shadowrocket Snippet

```ini
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/telegram.list,TELEGRAM,no-resolve
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/google-static.list,DEFAULT
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/chain.list,CHAIN
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/apple-proxy.list,DEFAULT
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/fast.list,RELAY
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/direct.list,DIRECT,no-resolve
RULE-SET,https://raw.githubusercontent.com/DevinAlmond/shadowrocket-rules/main/rules/proxy.list,DEFAULT,no-resolve
```
