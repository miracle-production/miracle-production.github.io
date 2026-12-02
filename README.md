# Miracle Production — Studio Hub & Privacy Policies

Static studio homepage and centralized Privacy Policy hub for **Miracle Production** apps, designed for GitHub Pages (`https://miracle-production.github.io/`).

## Structure

```text
/
├── index.html                  # Studio homepage & published apps catalog (Google Play Developer Website)
├── 404.html                    # Dark-mode fallback page
├── assets/
│   ├── style.css               # Shared offline-first dark-mode stylesheet (zero external requests)
│   └── icons/
│       ├── mezame.svg          # App icons displayed on the studio catalog & policy pages
│       └── negai.png
├── mezame/
│   └── privacy/
│       └── index.html          # https://miracle-production.github.io/mezame/privacy/
└── negai/
    └── privacy/
        └── index.html          # https://miracle-production.github.io/negai/privacy/
```

## Adding a New App

1. Copy the app icon to `assets/icons/<app>.svg` (or `.png`).
2. Create `<app>/privacy/index.html` using `mezame/privacy/index.html` as a template.
3. Add a card for `<app>` to `index.html`.

## Publishing to GitHub Pages (Organization `miracle-production`)

1. Create the GitHub Organization `miracle-production` at <https://github.com/organizations/plan>.
2. Create the public repository `miracle-production/miracle-production.github.io` and push this repository's `main` branch.
3. GitHub Pages automatically serves `https://miracle-production.github.io/` and `https://miracle-production.github.io/mezame/privacy/`.
