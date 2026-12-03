# LISA Welcome Page — GitHub Pages build

A ready-to-host static build of the LISA Welcome Page. No build step needed.

This repository is only a welcome page for the original [LISA repository](https://github.com/rahulsi386/LISA). For the LISA project, source code, and documentation, visit the original repository.

## Contents
- `index.html` — the page
- `assets/` — scripts, styles, fonts, logo and the demo video (lisa-demo-*.mp4, ~13 MB)
- `favicon.png` — LISA logo
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Publish on GitHub Pages
1. Put the contents of this folder (including the hidden `.nojekyll` file) in your repository:
   - at the root of a branch such as `gh-pages`, or
   - in a `docs/` folder on `main`.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick the branch and folder (`/ (root)` or `/docs`).
4. Save. After a minute the site is live at `https://<user>.github.io/<repo>/`.

Works at a project URL (`https://<user>.github.io/<repo>/`), a user/organisation site root and a custom domain.
It does not need a server: everything, including the demo video, is served from these files.
