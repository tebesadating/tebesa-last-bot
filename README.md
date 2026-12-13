# Tebesa Last: Telegram bot (mini app)

`index.html` is the Telegram mini app screen, in the same Tebesa theme as the website, Android app and PC view.
Related repos: `tebesa-last-app` (Android), `tebesa-last-web` (website, PC view, admin).

## Security note for connecting the bot

This mini app is a preview with sample data. It only uses Telegram's `initDataUnsafe` to name its local save. When it talks to the server, send the raw `Telegram.WebApp.initData` and have the server verify its hash with the bot token (and reject old `auth_date` values) before trusting the user id. Never trust `initDataUnsafe` or a user id sent by the page, and keep the bot token on the server only.
