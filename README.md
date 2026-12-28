# TrueClick

A Chrome extension that checks whether a button or link really does what it says, and warns you **before** you click.

It looks for three things:

1. **Misleading links**: the text shows one website, but the link goes to another.
2. **Fake dismiss buttons**: an "×" or "No thanks" that actually submits a form or opens a checkout.
3. **Fake countdown timers**: "Offer ends in 04:59" that never counts down.

Everything runs inside the browser. The extension uses no AI and no server, and makes no network calls of its own.

## Try it

1. Download this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and choose the `trueclick/` folder.

## What's inside

- [`trueclick/`](trueclick/README.md): the extension, with a detailed guide and its known limits
- [`tests/`](tests/README.md): automated browser tests (Playwright)

## Background

Built by Ankur as part of a team entry at the GALXECODE 26 hackathon (7 September 2026, Pune).
The team's original repository is [sagar721/galxecode26](https://github.com/sagar721/galxecode26).
