# CHEF survey page

Source of the information page of CHEF, the Cosmic Himalayas Extended Field, served by GitHub Pages from the `main`
branch at https://cosmic-himalayas.github.io/chef/. Plain HTML, CSS and one small script with no build step: `index.html` is the page; `assets/style.css` the
style; `assets/theme.js` the theme switch (night by default; a visitor's day or night choice is kept in localStorage);
the header also links the collaboration viewer on CHEF2026 v1.0 (https://chef-collab.yoemanastro.workers.dev/, behind a
Cloudflare Access sign-in by e-mail); `assets/field.js` draws the sky map of the first screen from `assets/field.json`, a random sample of 7,000
bright objects shown by the public sky viewer and the positions of the 11 quasars of Liang et al. (2025). The sky viewer (https://chef-sky.yoemanastro.workers.dev/) is linked twice in `index.html`, from the two "Open the
sky viewer" buttons.

Local preview: `python3 -m http.server 8782`, then open http://127.0.0.1:8782/.

## Visitor analytics

`index.html` includes the cookie-free Cloudflare Web Analytics beacon for `cosmic-himalayas.github.io` (ingest-only token; reports are visible only in the owner's private Cloudflare account).

## arXiv links of CHEF I and CHEF II

Until the papers have arXiv numbers, the "(arXiv)" links of CHEF I and CHEF II search arXiv for the paper title (2026-12-02). Replace them with `https://arxiv.org/abs/<number>` once posted.
