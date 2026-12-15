# Netflix-clone

A tutorial-style practice project: a static Netflix-like home page in HTML, CSS and JavaScript (2023). It is not affiliated with Netflix.

## What it does
- `index.html` and `index.js` load a trending row and genre rows from an external movie API and show them on a Netflix-style page.
- A trailer search calls the YouTube search API.
- `main.html` is a landing and sign-in screen.

## Open it
Open `main.html` or `index.html` in a browser. **Not working as shipped:** the movie and YouTube calls need your own API keys, set at the top of `index.js`, and `main.html` points to a Font Awesome path that does not exist (`path/to/font-awesome/...`). I opened both pages in a headless browser on 4 Dec 2026: they loaded, but the external calls could not be checked.

## What it shows
Basic front-end layout and calling a REST API from JavaScript.
