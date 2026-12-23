# Strike Board

Strike Board is a browser-based candle replay and paper-trading chart tool. It runs as a static site and can be installed as a Progressive Web App (PWA).

## Deploy

The GitHub Actions workflow in `.github/workflows/deploy-pages.yml` deploys the site to GitHub Pages whenever changes are pushed to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. The first deployment may take a few minutes; its URL appears in the workflow run and the repository's Pages settings.

## Install

Open the deployed site over HTTPS in a supported browser. Use **Install app** when shown, or use the browser's **Install app** / **Add to Home Screen** menu. On iOS, use Safari's **Share → Add to Home Screen**.

The site shell is cached for offline startup after the first visit. Uploaded CSV data is handled in the current page session, and chart drawings are saved in the browser's local storage; neither is uploaded.
