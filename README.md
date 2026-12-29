# rupakpaul23.github.io

Personal portfolio built with [Hugo](https://gohugo.io). Content is Markdown in `content/`; the theme is self-contained in `layouts/` and `assets/css/main.css`, so there is no theme dependency to break.

## Run locally

```bash
hugo server -D      # -D also shows drafts, including the example case study
```

## Publish (first time)

1. On GitHub, create a **public** repository named exactly `rupakpaul23.github.io`.
2. Push this folder to its `main` branch.
3. In the repo, open **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Every push to `main` now builds and deploys (see `.github/workflows/hugo.yml`).

## Before you publish: checklist

- [ ] Edit `hugo.toml` → `[params]`: email, LinkedIn, ORCID, Google Scholar, tagline.
- [ ] Rewrite `content/_index.md` and `content/about.md` (remove the TODO comments).
- [ ] Add `static/cv.pdf` (the CV link appears automatically).
- [ ] Add two or three case studies:
      `hugo new projects/your-project.md`, then set `draft: false` and `featured: true`.
- [ ] Add alt text to every image; state the test method next to every measurement.
- [ ] Optional: put a 1200x630 image at `static/og.png` and set `ogImage = "/og.png"`.
- [ ] Run Lighthouse in Chrome DevTools on the home page and one case study.

## Keep URLs stable

Project URLs are `/projects/<filename>/`. Rename a file and its URL changes, which breaks every link and citation to it. If you must move a page, add `aliases: ["/projects/old-name/"]` to its front matter.

## Show or hide sections

- **Publications** and **Writing** are drafts. Set `draft: false` in `content/publications.md` or `content/writing/_index.md` and the nav link appears.
- Make a repo citable: enable it at zenodo.org (GitHub integration), tag a release, then paste the DOI into the project's `doi:` field.

## Redesigning later

All visual decisions live in `assets/css/main.css` (colour tokens at the top) and `layouts/`. Your content does not depend on them. To adopt another Hugo theme, keep `content/` and `hugo.toml` params and replace `layouts/` and `assets/`.

## Custom domain later

Add the domain in Settings → Pages and set `baseURL` in `hugo.toml`. GitHub redirects the old `github.io` address to it.
