# GitHub Wiki Setup

This directory is ready to use as the content of a GitHub Wiki repository.

Typical workflow after enabling the Wiki on GitHub:

```bash
git clone <repository>.wiki.git
cp -R Power-Dynamics-v4.wiki/* <repository>.wiki/
cd <repository>.wiki
git add .
git commit -m "Build Power Dynamics v4 wiki"
git push
```

GitHub uses `Home.md` as the wiki landing page and `_Sidebar.md` / `_Footer.md` for global navigation.

Before pushing into an existing wiki, review any local pages you want to preserve.
