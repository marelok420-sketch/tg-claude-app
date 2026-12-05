# tg-claude-app

A Telegram Mini App panel: one static page (`index.html`), served by GitHub Pages.

The page holds no data, keys or code of any other project. The Telegram bot that opens it puts a snapshot of
its state into the part of the link after `#`, which browsers never send to the server; taps in the panel go
back to the bot as Telegram `web_app_data` messages. The only external script is Telegram's own
`telegram-web-app.js`.
