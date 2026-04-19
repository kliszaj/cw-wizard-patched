# cw-wizard-patched

Patched fork of [BenSouchet/cw-wizard](https://github.com/BenSouchet/cw-wizard) — a Python script that scans your Cardmarket wantlist and finds the best seller bundles (minimize shipping by buying more cards from the same seller).

The upstream project stopped working in 2024–2025 due to Cloudflare changes and DOM drift on Cardmarket. This fork patches it back to working order (as of April 2026).

## What's different from upstream

| Problem | Fix |
| --- | --- |
| Cloudflare 403 on every request | Swapped `requests` for [`curl_cffi`](https://github.com/lexiforest/curl_cffi), which impersonates Firefox's TLS ClientHello (JA3/JA4). Plain Python `requests` is unmaskable at the TLS layer no matter the headers. |
| Fresh login via `/Login` fails | Script now reuses the browser's existing session (via `browser_cookie3`) instead of attempting a temp-session login. If you're logged into Cardmarket in your browser, you're logged in here. |
| Wantlist parse crash on empty `buyPrice` | Tolerate missing `<span>` in the max-price cell (N/A fallback). |
| `sr-only` spans no longer found | Cardmarket migrated Bootstrap 4 → 5; `sr-only` renamed to `visually-hidden`. Both are now accepted. |
| Offer parse crashes on card page | Condition moved out of the first `<a>` — now read from `<a class="article-condition" title="...">`. Language now targets `data-original-title` attr directly. |
| `assets/template.html` not found when run from other cwd | Template path now resolves relative to `core.py`. |

## Requirements

- Python 3.9+
- `pip install curl_cffi beautifulsoup4 browser-cookie3 requests`
- Be logged into Cardmarket in your browser (Firefox, Chrome, etc.). The script reads your browser cookies — it does **not** do a fresh login.

2FA on your Cardmarket account is still unsupported (same as upstream).

## Usage

```bash
git clone https://github.com/kliszaj/cw-wizard-patched.git
cd cw-wizard-patched
python3 cw-wizard.py -b firefox -u https://www.cardmarket.com/en/Magic/Wants/<YOUR_WANTLIST_ID> -m 20
```

Flags:
- `-b` — browser you're logged into (`firefox`, `chrome`, `edge`, `brave`, `vivaldi`, `safari`, `chromium`, `opera`, `opera_gx`).
- `-u` — wantlist URL(s). Pass multiple separated by spaces.
- `-m` — max sellers to show in the output (default 20).
- `-w` — continue on non-fatal warnings.
- `-c` — include seller comments in the output.

Output is written to `result.html` in the current directory — open it in your browser.

Expect ~3–5 min per 80-card wantlist (throttled to avoid Cardmarket's rate limit).

## Credits

All the actual work is [Ben Souchet's](https://github.com/BenSouchet). This fork is a maintenance patch — MIT-licensed, same as upstream.
