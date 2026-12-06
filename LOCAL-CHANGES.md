# LOCAL-CHANGES

 deviations of this fork from [upstream main](https://github.com/caglaryalcin/xExtension-ThreePaneReader)
(merged up to upstream `0761f58`, release v1.17.1).

> **AGENTS: keep this file up to date.** Every commit that changes behaviour
> relative to upstream must be reflected here. See `AGENTS.md` in this repo.

## Theme / palette

- **Reed owns the palette** (`b73f389`): removed hardcoded dark background/colours
  from `static/inoreader.css`; colours come from the Reed FreshRSS theme.

## FreshRSS 1.30 compatibility

- **Null-guard `menuForm` in `_resize`** (`5d21abb`): FreshRSS >= 1.30 removed
  `#mark-read-aside` (later re-added as `.mark-read-aside`); `_resize` must not
  crash when it is absent.
- **Preview pane fix from upstream v1.17.1** (`d004697`, merge): accept both
  `#mark-read-aside` and `.mark-read-aside` in `_resize` (`inoreader.js`) and CSS.

## Search box relocation

- **Header search box moved into the sidebar** (`19ef41a`): JS
  (`static/inoreader.js`, right after `_started = true`) moves the native
  FreshRSS `header.header .item.search` node after
  `.aside_feed .stick.configure-feeds`.
- **Styles scoped to the sidebar location** (`f25f286`): since the node leaves
  `<header>`, `header.header .item.search` selectors stop matching; the box is
  styled as `.aside_feed > .item.search` with the same insets as the feed tree
  (`margin: 0.25rem 0.5rem 0.5rem`, full width).

## Behaviour changes

- **`sticky_post` disabled in three-pane view** (`4ff803b`):
  `window.context.sticky_post = false` set in `_load` (normal view, >= 800px
  only). FreshRSS core otherwise scrolls the whole page to "stick" the opened
  article to the top (`toggleContent` in `p/scripts/main.js`), which makes the
  three-pane layout jump; the article opens in the side panel instead.
- **Feed link in the stream header is non-clickable** (`cfdc93a`):
  `.flux_header .item.website a` gets `pointer-events: none` so clicking the
  feed name opens the article like clicking anywhere else in the row.

## Merge procedure

```
git fetch upstream
git merge upstream/main   # merge, never rebase (fork history is shared)
```

After merging upstream, re-check this file: upstream edits touching the same
areas (`_resize`, `.flux_header`, `.item.search`) may need our changes
re-applied.
