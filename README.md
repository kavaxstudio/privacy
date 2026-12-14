# Kavax Privacy

Public, static hosting for the privacy policies of Kavax mobile apps.
No build step, no JS — every page is self-contained HTML (inline CSS only).

## Layout

```
index.html                 landing page (list of all apps)
apps/<app-name>/index.html per-app policy
```

Each app's page URL is `https://<username>.github.io/privacy/apps/<app-name>/`
(or `https://<username>.github.io/privacy/apps/<app-name>.html` if you use a
single file instead of a folder).

## Adding a new app

1. Create `apps/<app-name>/index.html`.
2. Add a link in `index.html` (commented template is in the list).
3. Push — GitHub Pages picks it up automatically.

## Rules

- **Self-contained**: inline CSS, no external scripts/fonts/CDNs, so the page
  renders on any static host and survives offline-ish.
- **One page per app** — never one page covering several apps (Play Console
  wants the app name + a contact reachable from that specific URL).
- Every page must contain: app name, effective date, data collected / shared,
  and a contact email.
- When you change a policy, bump the "Effective / Last updated" dates on the page.

## Hosting: GitHub Pages

1. Push this repo to GitHub: `git remote add origin git@github.com:Kavax/privacy.git`
2. Repo → Settings → Pages → **Deploy from a branch** → branch `main`, folder `/ (root)` → Save.
3. After ~1 minute the site is live at `https://Kavax.github.io/privacy/`.

Optional: a custom domain (e.g. `privacy.kavax.app`) — add a `CNAME` file
containing the domain at the repo root, and point an A/AAAA record at GitHub
Pages; then use the custom URL in Play Console.
