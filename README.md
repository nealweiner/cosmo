# Cosmo

- **Cosmo (student app):** https://nealweiner.github.io/cosmo/index.html
- **Parent portal:** https://nealweiner.github.io/cosmo/parent-portal.html

Both are single self-contained HTML files. Activity data syncs through a separate
**private** repo (`cosmo-data`) — nothing personal is stored in this repo.

Each browser holds its own Anthropic API key in localStorage; no keys live here.

To publish a change: edit the source files, then run `./setup-cosmo.sh` again.
