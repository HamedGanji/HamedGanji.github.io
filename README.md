# Hamed F. Ganji

Personal website covering research, engineering, projects, publications and professional experience.

**Website:** [hamedganji.github.io](https://hamedganji.github.io/)

## Development

Built with [Quarto](https://quarto.org/). From the repository root:

```sh
quarto preview
quarto render . --to html
quarto render cv.qmd --to typst
```

The HTML and PDF CV share [cv.qmd](cv.qmd) as their source. Generated files are written to `_site/`.

When replacing the profile photo, use a new filename (for example, with a content-hash suffix) and update both the portrait in [index.qmd](index.qmd) and `website.image` in [_quarto.yml](_quarto.yml) to the same asset. This keeps the homepage and social-preview images aligned without reusing a cached image URL. Sharing apps may still cache existing page previews until they fetch the published page again.

## Deployment

Pushes to `main` trigger the [GitHub Actions workflow](.github/workflows/deploy.yml), which builds the site and CV PDF and deploys them to GitHub Pages.
