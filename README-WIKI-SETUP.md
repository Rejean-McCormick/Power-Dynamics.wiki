# GitHub Wiki Setup — v6.2

This directory is ready to be used as the separate Git repository behind the `Power-Dynamics` GitHub Wiki.

## Publication flow

1. Enable Wiki in the main repository.
2. Clone the wiki repository created by GitHub, normally `Power-Dynamics.wiki.git`.
3. Replace its contents with this directory.
4. Commit and push.

GitHub Wiki uses `Home.md` as the landing page and `_Sidebar.md` / `_Footer.md` as navigation chrome.

## GitHub Wiki link rule

Keep files as `.md`, but internal wiki links **must not include `.md`**:

```md
[Power Surface](Power-Surface)
[Political Power](Political-and-Constitutional-Power)
```

Rendered URL:

```text
https://github.com/Rejean-McCormick/Power-Dynamics/wiki/Power-Surface
```

Do not link rendered navigation to `Power-Surface.md`, and do not use `raw.githubusercontent.com` when you want formatted Markdown.

## Canonical-source rule

The main Power Dynamics repository remains canonical. The wiki is the reader-facing synthesis layer. Update canonical definitions in the repo first, then propagate them here.

## v6.2 front door

The recommended public entry sequence is:

> **Why kOA Is Immensely Powerful → Power Surface → Power Show → Power Routing → Constitution**


## v6.2 academic layer

The wiki includes a reader-facing [Academic Lineage](Academic-Lineage) synchronized from the canonical repo `Academic-Lineage/` directory. Keep canonical research claims in the main repository first, then propagate changes here.
