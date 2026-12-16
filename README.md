# PEN Staff Performance Portal — GitHub Pages shell

This is the public-facing entry page for the PEN Performance Management application.

Published URL:

`https://practicaleducationnetwork-cell.github.io/Performance-Management/`

## What this repository contains

- `index.html` — branded full-screen portal shell.
- `config.js` — public Apps Script web-app URL and embed parameter.
- `styles.css` — responsive layout and the 42-pixel banner crop.
- `assets/pen-logo.webp` — official PEN logo supplied for this portal.
- `favicon.svg` — browser tab icon.
- `STRIKINGLY_BUTTON.html` — code for the PEN website launch button.

## Important security boundary

This repository must contain only the static shell and other public website assets. Do not upload Apps Script source files, database exports, staff evaluation workbooks, passwords, API keys, Drive evidence or staff records. The existing Apps Script deployment remains the application backend and the Google database remains in its existing location.

## GitHub Pages setup

In repository Settings → Pages, select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.

## Apps Script connection

The shell loads the existing application using the `?embed=1` parameter. In the existing Apps Script project's `doGet(e)`, the output must use `XFrameOptionsMode.ALLOWALL` only when `e.parameter.embed` equals `1`; direct visits should retain `DEFAULT`. The change is supplied separately and must be made in Apps Script, not in this public repository.

The shell crops the top 42 pixels of the embedded view to hide the standard Google Apps Script publisher notice. This is a visual crop only; it does not remove Google's notice from the underlying Apps Script service.

## Strikingly

Paste the contents of `STRIKINGLY_BUTTON.html` into the website's Embed & HTML section, then publish the Strikingly website. The button opens the GitHub Pages portal in a new browser tab.

## Test before staff rollout

Test a staff test account from the GitHub Pages address. Verify login, password reset, evaluation viewing/submission, evidence upload/download, supervisor review, management approval, sign-out and re-login. Also test from mobile. Keep the existing Apps Script `/exec` address as the fallback until all tests pass.
