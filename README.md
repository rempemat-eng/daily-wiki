# Daily Wiki

One random Wikipedia article a day, in the language and reading length you choose.
Three articles are drawn each day: one is shown and two stay hidden as re-rolls.
After reading, a short gap-fill quiz is built from the article's own sentences.

Live at https://rempemat-eng.github.io/daily-wiki/

## Install on an iPhone

1. Open https://rempemat-eng.github.io/daily-wiki/ in Safari.
2. Tap Share, then "Add to Home Screen".
3. Open Daily Wiki from the home screen.

## How it works

- `index.html` holds the whole app. It calls the Wikipedia API directly from the browser.
- `sw.js` keeps the app shell available so it opens without a connection.
- Optional topics use Wikipedia's own article-topic search, in random order, so no AI is involved in the draw.
- Settings, today's draws, quiz answers, streak and the last 30 days are stored in the browser only.
- The site is served from the `gh-pages` branch, which mirrors `main`.

Article text and images come from Wikipedia and are available under CC BY-SA 4.0.
