# POLYGENIK

POLYGENIK is a biotech art collective in San Francisco. This repository is the static site for the collective and its numbered drops.

Live site: [https://polygenik.com](https://polygenik.com)

## Local preview

The site has no build step. Serve the repository root, then open the index page.
Every page loads `view-transitions.css` so same-origin navigations can cross-fade.

```bash
python3 -m http.server 8080
```

Open [http://127.0.0.1:8080/](http://127.0.0.1:8080/).

## Checks

Both checks use the Python standard library. They do not install packages and they do not use the network.

```bash
python3 .github/checks/check_links.py
python3 .github/checks/ste_check.py --fail-over 2.3
```

Netlify publishes this directory as-is. Header and redirect rules live in `netlify.toml`.
