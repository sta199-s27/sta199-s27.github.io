# sta199-s27.github.io

## Rendering

Locally, in RStudio, click *Build Website* on the Build tab or in any editor (including RStudio), run `quarto render` in the Terminal.

## Publishing

Push changes to the repo to trigger the GitHub Action that publishes the website. If any R packages are added or updated, run `renv::snapshot()`, commit, and push the updated lockfile.

## Notes

To create gh-pages branch, first add _quarto.yml, index.qmd, and .gitignore to the main branch, then run `quarto publish gh-pages` in the Terminal. This will create the gh-pages branch and publish the website. 

Then go to the repo settings, scroll down to the GitHub Pages section, and select gh-pages as the source branch. 
