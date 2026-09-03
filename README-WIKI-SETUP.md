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
