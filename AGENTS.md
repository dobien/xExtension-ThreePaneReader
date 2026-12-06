# AGENTS.md — rules for agents in this repository (ThreePaneReader fork)

Upstream: https://github.com/caglaryalcin/xExtension-ThreePaneReader
Working branch: `dobien/dev`.

## LOCAL-CHANGES.md

The repository root contains **`LOCAL-CHANGES.md`** — a list of all deviations
of this fork from `upstream/main` (what was changed, in which files, and why).

**Requirement:** every behaviour change relative to upstream must be reflected
in `LOCAL-CHANGES.md` in the same commit (or the next one). When merging
upstream, re-read the file and update it: upstream may touch the same places
(`_resize` in `inoreader.js`, `.flux_header` / `.item.search` in
`inoreader.css`), and our changes may need to be re-applied.

## Syncing with upstream

```
git fetch upstream
git merge upstream/main
```

Merge only, never rebase: the fork history is shared and already published.

## Other rules

- Make changes on the `dobien/dev` branch, not on `main`.
- Do not touch the FreshRSS core — customization only through this extension
  and the Reed theme (see the root AGENTS.md of the rss-hub repository).
- Keep the UI/typography consistent with the Reed theme; do not hardcode
  colors in this extension.
