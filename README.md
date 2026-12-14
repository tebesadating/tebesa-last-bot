# Tebesa Dating — Telegram Mini App (@tebesadating_bot)

`index.html` is the whole Mini App: one file, no build step.

**Live:** GitHub Pages from branch **`supabase-wiring`** → https://tebesadating.github.io/tebesa-last-bot/
Every push to `supabase-wiring` goes live for all bot users at once. `main` is kept equal to it.

BotFather (@tebesadating_bot): *Configure Mini App* and *Menu Button* both point to the address above. Undo = put the old address back there.
The named Mini App `login` (`t.me/tebesadating_bot/login?startapp=…`) is separate and is used by the Android app and admin sign-in.

## Settings inside `index.html`
| Constant | Meaning |
|---|---|
| `SB_URL` | Supabase project (`wisemrodjophhzcnkmst`) |
| `ADMIN_APP` | Admin panel opened by the Admin button (only shown when the server says `is_admin`) |
| `CARD_PAYMENTS` | `false`: card (Polar) hidden; Telebirr receipt + Telegram Stars only |
| `STRINGS` | All text in 6 languages (en, am, ti, ar, om, so) |

Opened outside Telegram (in a normal browser) it shows built-in sample data and does not call the server.

## Server functions it calls
`rapid-processor` (profiles, discover, likes, Plus, receipts), `tebesa-chat`, `tebesa-photos`, `tebesa-location` (GPS), `tebesa-mod` (verified marks), `tebesa-gateway` (adding an email), `tebesa-pay` (Stars, via the bot webhook). Sign-in is the Telegram `initData`, checked on the server. Details: `tebesa-last-web/supabase/README.md`.

Related repos: `tebesa-last-web` (web app, admin panel, website source), `tebesa-last-app` (Android).
