# research-forge-physics-site

Public static website mirror for **research-forge-physics** — part of the
[research-forge](https://github.com/ARtoRiAs10/research-forge-core) platform.

- **Live site:** https://artorias10.github.io/research-forge-physics-site/
- **Private source code:** https://github.com/ARtoRiAs10/research-forge-physics
- **Account:** ARtoRiAs10 (SSH host `github-ARtoRiAs10`)

## Automation

- `.github/workflows/pages.yml` deploys the site to GitHub Pages on every push.
- `.github/workflows/update.yml` runs **daily at 06:00 UTC** (or manually via
  *Run workflow*): it clones the private source and core engine using
  `FORGE_SYNC_TOKEN`, incrementally fetches newly published papers
  (`research-forge update --refresh`), adds eligible prototypes only for new
  papers, pushes the rebuilt site here, and commits prototypes plus
  `data/update_status.json` back to the private source repo.

Latest run metadata is published at
`/api/v1/status.json` and machine-readable endpoints under `/api/v1/`.

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE).
