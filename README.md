# Bokai Guo Research Homepage

A plain HTML/CSS site prepared for GitHub Pages. Paper titles are intentionally displayed without external links or PDF links.

## Publish with GitHub Pages

1. Create a GitHub repository for the site. For a user homepage, name it `<your-github-username>.github.io`.
2. Copy the contents of this folder to the repository root and push them to the `main` branch.
3. In the repository, open **Settings → Pages** and set the publishing source to **GitHub Actions**.
4. The workflow in `.github/workflows/pages.yml` will publish the site after a push to `main`. GitHub will show the deployed URL in the Pages settings and workflow run.

The site has no build step or external runtime dependencies. For a local preview, open `index.html` in a browser.

## Content and assets

- Edit `index.html` to update the profile text, paper titles, descriptions, and submission statuses.
- Replace files in `assets/` to update the research figures. Keep their filenames or update the corresponding `src` attributes in `index.html`.
- The page currently omits contact details and external paper links.
