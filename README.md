# League of Liouvillian

A Jekyll blog for GitHub Pages, with a quiet academic notebook style.

## Publish as a personal GitHub Pages site

1. Rename this repository to `alanhe-quantised.github.io` in **Settings → General**. GitHub uses that exact repository name for the personal site at `https://alanhe-quantised.github.io/`.
2. In **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. `_config.yml` is set with `url: "https://alanhe-quantised.github.io"` and an empty `baseurl`, as required for the root personal site.
4. Add any public contact or profile links you want to share to `about.md`.

GitHub Pages builds the site with Jekyll and the built-in Minima theme. The layout is customized in `assets/main.scss`. Write posts as Markdown files in `_posts/` using the filename format `YYYY-MM-DD-title.md` and include a front matter block with `title`, `date`, and `categories`.
