# Navjot Singh — Portfolio

Live site: https://codernav01.github.io/

A static GitHub Pages portfolio presenting Navjot Singh's data analytics, business intelligence, research projects, experience, technical writing, and résumé.

## Main files

- `index.html` — portfolio content, SEO metadata, structured profile data, and Medium article display.
- `style.css` — responsive styling and accessibility refinements.
- `Navjot-Singh-Resume.pdf` — downloadable résumé used by the site's résumé links.
- `latest-medium.json` — latest non-featured Medium article displayed on the site.
- `banking-financial-performance-2020-2025.html` — portfolio overview of the M.Com banking dissertation.
- `luca-project.html` — detailed computational biology and scientific data analytics case study for the LUCA project.
- `trustworthy-ai-fraud-detection.html` — detailed research-in-progress page for the explainable and calibrated financial fraud decision-support framework.
- `assets/research/Comparative_Financial_Performance_of_Public_and_Private_Sector_Banks_India_2020-2025.pdf` — original 92-page dissertation PDF.
- `.github/workflows/update-medium-latest.yml` — scheduled Medium RSS refresh (every six hours) and manual refresh.
- `sitemap.xml` and `robots.txt` — basic search-engine discovery files.

## Medium publishing

The workflow reads the public RSS feed at `https://medium.com/feed/@codecosmosbynav`, skips the two pinned featured articles, and updates `latest-medium.json` with the newest remaining story. If the feed is unavailable on the website, the card links to the Medium profile instead.

To run it manually: GitHub → Actions → Update latest Medium article → Run workflow.

## Deployment

GitHub Pages publishes the `main` branch from the repository root. Changes committed to `main` are deployed by GitHub Pages.
