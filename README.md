# Megapower Energy Solutions website

A single-page website: `index.html` plus the `img/` folder. No build step — edit `index.html` and commit.

## Structure

- `index.html` — the whole page (styles, content and script). Product, range and spotlight data sit in the `D` object near the bottom of the file.
- `img/p/` — logo-free product cut-outs (WebP, transparent)
- `img/r/` — range scene images
- `img/s/` — "In focus" spotlight images
- `img/hero.webp`, `img/showroom.webp`, `img/logo*.svg`

## Deploying to the host

**Automatic (GitHub Actions, any host with FTP):** add these repository secrets under *Settings › Secrets and variables › Actions*:

| Secret | Value |
| --- | --- |
| `FTP_SERVER` | FTP host from Jamhuriyya Tech |
| `FTP_USERNAME` | FTP username |
| `FTP_PASSWORD` | FTP password |
| `FTP_DIR` | Optional. Site folder, ending in `/` (defaults to `public_html/`) |

Every push to `main` then uploads the changed files. Until the secrets exist the workflow just logs a reminder and does nothing.

**cPanel Git™ Version Control:** clone this repo in cPanel, then use *Update from Remote* and *Deploy HEAD Commit*. `.cpanel.yml` copies the site into `public_html`.
