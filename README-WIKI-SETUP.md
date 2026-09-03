# GitHub Wiki Setup

This directory is ready to be used as the separate Git repository behind a GitHub Wiki.

## Recommended publication flow

1. Enable the Wiki in the main `Power-Dynamics` repository.
2. Clone the wiki repository created by GitHub (normally `<repo>.wiki.git`).
3. Copy the contents of this directory into that clone.
4. Commit and push.

GitHub Wiki uses `Home.md` as the landing page and `_Sidebar.md` / `_Footer.md` as navigation chrome.

## Maintenance rule

The main Power Dynamics repository remains canonical. The wiki is a guided reading layer. When terminology changes, update `GLOSSARY.md` in the main repo first, then propagate the reader-facing version here.

The pages include **Canonical repo source** notes to make that relationship explicit.

## GitHub Wiki link rule

Keep page files as Markdown files, for example `Power-Show.md` and `Capability-Spectrum.md`, but link to wiki pages **without** the `.md` suffix:

```md
[Power Show](Power-Show)
[Capability Spectrum](Capability-Spectrum)
```

Rendered public URLs follow the same rule:

```text
https://github.com/Rejean-McCormick/Power-Dynamics/wiki/Power-Show
https://github.com/Rejean-McCormick/Power-Dynamics/wiki/Capability-Spectrum
```

Do not use `.md` in the rendered wiki URL. `raw.githubusercontent.com` is only for the unrendered source file.

