# tracr-phishing-patterns-de

Public phishing pattern list for the [TRACR](https://tracr.app) Android app, curated for the DE / AT / CH market.

The app fetches `patterns.txt` from this repo **once per week** (via `PhishingListUpdateService`), merges the result with the hardcoded baseline shipped in the APK, and uses the combined set to block known phishing domains at the DNS layer — no app update required.

## How to add a pattern

1. Edit `patterns.txt`
2. Add one case-insensitive substring per line
3. Lines starting with `#` are comments; blank lines are ignored
4. Commit to `main`

Every installed Tracr picks up the change within 7 days.

## Format rules

- Max 128 chars per pattern
- No whitespace or control chars inside a pattern
- Max 5,000 patterns per file
- Max 256 KB total file size

Patterns are matched with a case-insensitive `contains()` against the DNS query domain, so prefer specific substrings (`sparkasse-verify`, `dhl-paket-`) over generic ones (`bank`, `paket`).

## What NOT to add

- Legitimate brand domains (`paypal.com`, `amazon.de`) — the heuristic engine handles brand-in-subdomain matching
- Non-phishing malware / trackers — those live in the Steven Black blocklist already

## Verification

The app's `PhishingListUpdateService` rejects:
- Empty responses (keeps previous file as-is)
- Non-200 HTTP status codes
- Responses with no parseable patterns

So a typo or a bad commit here is a no-op, not a bricked install.
