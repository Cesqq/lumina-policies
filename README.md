# Lumina Automations — Policy Site

Static site hosting the Privacy Policy and Terms of Service for Lumina Automations. Deployed to GitHub Pages.

## Files

- `index.html` — landing page with links to both policies
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `style.css` — shared stylesheet (system-ui font, max-width 720px)

No JavaScript. No analytics. No external scripts.

## Live URLs

After deploy, the site lives at:

- Landing: `https://cesqq.github.io/lumina-policies/`
- Privacy: `https://cesqq.github.io/lumina-policies/privacy.html`
- Terms: `https://cesqq.github.io/lumina-policies/terms.html`

## Updating

Edit the HTML, commit, push to `main`. GitHub Pages redeploys automatically on push.

```bash
git add .
git commit -m "Update policies"
git push
```

## Things to fill in

- **Governing-law jurisdiction** in `terms.html` — currently `[STATE/JURISDICTION TO BE FILLED]`. Replace with your state (e.g. "the State of Texas").
- **Contact email** is set to `lumina.automations@gmail.com` across all files. If you want a branded address (e.g. `hello@luminaautomations.com`), search-and-replace it in `index.html`, `privacy.html`, and `terms.html`.
