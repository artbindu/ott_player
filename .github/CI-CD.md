# CI/CD

## Workflows

| File | Role |
|------|------|
| `ci-cd.yml` | Push/PR: build test; optional Pages on `ott_player` repo and Netlify |
| `auto-release.yml` | Manual on `main`: version bump, tag, GitHub Release → dispatches `deploy.yml` |
| `deploy.yml` | Release or manual (tag): `npm run build` → push full `dist/` to `artbindu/live/ott-player` |

## Live URL

[https://artbindu.github.io/live/ott-player/](https://artbindu.github.io/live/ott-player/)

Player gallery on the same site: [https://artbindu.github.io/live/ott-player-lab/](https://artbindu.github.io/live/ott-player-lab/)

## Secret

Set **`LIVE_REPO_DEPLOYMENT`** on this repository (same PAT as `ott_player_integration`: Contents read/write on `artbindu/live`).

## Manual deploy

Run **Deploy OTT Player to live** with an existing tag (e.g. `v1.0.0`), or run **Auto Release and Deploy** on `main`.