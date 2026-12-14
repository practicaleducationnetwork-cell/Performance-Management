# PEN Staff Performance Portal — GitHub Pages shell

This is the public-facing launch shell for the PEN Staff Performance Portal. It is tailored to the existing repository:

- GitHub owner/organisation: `practicaleducationnetwork-cell`
- Repository: `Performance-Management`
- Repository URL: https://github.com/practicaleducationnetwork-cell/Performance-Management
- Expected GitHub Pages URL: https://practicaleducationnetwork-cell.github.io/Performance-Management/

The shell hosts the interface only. The existing Google Apps Script deployment remains the application backend for authentication, staff records, reviews, evaluation imports, approvals and evidence storage. GitHub Pages is static hosting and cannot execute Apps Script server functions such as `google.script.run`.

## Public repository safety

This repository must contain only the static shell files. Do not upload `code.gs`, spreadsheet exports, staff registers, passwords, API keys, evaluation workbooks, evidence, Drive IDs or other private PEN data. GitHub Pages sites are publicly accessible, even when Pages is published from a private repository on an eligible plan. GitHub Free and GitHub Free for organizations require a public repository for Pages.

## Files to upload

Upload every file in this folder to the **root** of `Performance-Management`:

- `index.html`
- `config.js`
- `styles.css`
- `favicon.svg`
- `.nojekyll`
- `STRIKINGLY_BUTTON.html`
- `STRIKINGLY_BUTTON_SNIPPET.html`
- `STRIKINGLY_IFRAME.html` (optional; the button is preferred)
- `README.md`

## One-time Apps Script update

Before using the embedded shell, apply the separate private Apps Script patch:

1. In the existing Apps Script project, replace the existing `doGet()` function with the supplied `doGet-embed-mode.gs` implementation.
2. Replace the Apps Script `Index.html` with the supplied private patch version, which removes the old external logo asset.
3. Save and deploy a **new version** of the existing web app.
4. Confirm the existing `/exec` URL still works directly.
5. Do not create a new database or run initialization.

The `?embed=1` route uses Apps Script `ALLOWALL` to permit iframe display. This means the web app can be framed by other sites. Keep authentication and server-side role checks active; never expose a data endpoint without authorization.

## Publish this existing repository with GitHub Pages

1. Open https://github.com/practicaleducationnetwork-cell/Performance-Management.
2. Upload the contents of this folder to the repository root, or use **Add file → Upload files**. Commit them to the repository's default branch (usually `main`).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the default branch (usually `main`) and folder **`/ (root)`**.
6. Save. GitHub will publish the project site at:

   https://practicaleducationnetwork-cell.github.io/Performance-Management/

If GitHub Pages is not available for the current repository visibility/plan, make the repository public (only after confirming it contains only these safe static files), or use an eligible GitHub plan. A public Pages website is visible to anyone.

## Strikingly integration

In Strikingly, edit the existing **Embed & HTML** section. Replace the old direct Apps Script button with the complete contents of `STRIKINGLY_BUTTON_SNIPPET.html`. It opens the GitHub Pages site in a new browser tab, avoiding nested frames inside Strikingly.

## Configuration

`config.js` contains the current Apps Script `/exec` URL supplied for the project and a 42-pixel crop for the Apps Script notice strip. If the Apps Script deployment URL changes, update `appsScriptUrl` only. Do not put secrets in this file.

## Test after publishing

- Visit https://practicaleducationnetwork-cell.github.io/Performance-Management/.
- Confirm the Apps Script notice strip is hidden and the old remote logo image is gone after the private Apps Script patch is deployed.
- Sign in with an employee test account.
- Test password recovery.
- Test employee self-assessment, evidence upload, supervisor review and Director approval.
- Test mobile width and the direct `/exec` fallback.

## Rollback

If the shell does not load, temporarily change the Strikingly button back to the existing Apps Script `/exec` URL. This GitHub shell does not own the database or uploaded evidence.
