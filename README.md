# Whal3Core client guide

A static site: one `index.html` plus the images in `shots/`. No build step, no dependencies.

## Deploy on GitHub Pages

1. Create a repository named `Whal3Core-Guide` and put the contents of this folder at its root: `index.html`, `shots/`, `.nojekyll`, `README.md`.
2. Push to the `main` branch.
3. In the repository: Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)`. Save.
4. After a minute the site is live at `https://<account>.github.io/<repository>/`.

From a terminal:

```bash
cd whal3core-guide
git init -b main
git add .
git commit -m "Whal3Core client guide"
gh repo create Whal3Core-Guide --private --source=. --push
gh api -X POST repos/{owner}/Whal3Core-Guide/pages -f "source[branch]=main" -f "source[path]=/"
```

## Notes

- Keep `.nojekyll`. It stops GitHub Pages from processing the files.
- All paths are relative, so the site works from a sub-path or a custom domain without changes.
- A site on GitHub Pages is public to anyone with the link, even when the repository is private (private repositories need a paid GitHub plan for Pages). The guide names a partner platform and shows roadmap dates, so check that is acceptable before sharing the link.
- To update: replace `index.html` and `shots/`, commit and push.
