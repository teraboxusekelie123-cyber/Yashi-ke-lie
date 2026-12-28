# For Yashi 💌

A single-page romantic website: an envelope that opens into a letter, a "together since" counter and a few small surprises.

## Features

- Tap-to-open envelope with a self-typing letter
- Live counter since 28 July 2026
- Tap-to-reveal reasons and a wishing night sky
- A "No" button that runs away
- Three themes: Rose night, Sunset, Deep sea
- Mobile menu and scroll animations

- Letter read aloud and soft generated music
- Story timeline, scratch card, coupons, hold-to-fill heart, date planner
- Photo album: upload `photo1.jpg` to `photo8.jpg` next to `index.html`

## Tech

One `index.html` file with HTML, CSS, vanilla JavaScript and Tailwind (CDN). Tailwind and Google Fonts need an internet connection. No build step.

## Run locally

Download `index.html` and open it in a browser.

## Deploy on GitHub Pages

1. Create a public repository.
2. Upload `index.html` and `README.md`.
3. Go to Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
4. Open the link shown there after a minute or two.

## Customise (edit `index.html`)

| Change | Look for |
|---|---|
| Letter | `const letter=` (`\n` starts a new line) |
| Reasons | `const why=` |
| Star wishes | `const wishes=` |
| Start date | `new Date(2026,6,28)` (months start at 0, so 6 is July) |
| Theme colours | `:root` and `body[data-s=...]` |

## Privacy

A GitHub Pages site and a public repository are visible to anyone. Don't add private details or photos you wouldn't want strangers to see.
