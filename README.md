# tfbohner.github.io

Source for my personal site, built with [Quarto](https://quarto.org) and hosted on GitHub Pages at <https://tfbohner.github.io>.

## Edit and publish

1. Install Quarto (<https://quarto.org/docs/get-started/>) if you haven't.
2. Edit the `.qmd` pages: `index.qmd` (home), `projects.qmd`, `resume.qmd`.
3. Drop the current general resume in this folder as `resume.pdf`.
4. Preview: `quarto preview`
5. Build: `quarto render` (writes the site to `docs/`)
6. Commit and push everything, including `docs/`.

## One-time GitHub setup

1. Create a **public** repo named exactly `tfbohner.github.io`.
2. Push this folder to it.
3. On GitHub, go to repo **Settings → Pages → Build and deployment**: Source "Deploy from a branch", Branch `main`, folder `/docs`.
4. The site is live at <https://tfbohner.github.io> within a minute or two.
