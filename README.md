# Md Zulkernain Haider — Portfolio website

A responsive, accessible static academic portfolio built with plain HTML, CSS, and JavaScript. No build tools or paid hosting are required.

## Preview locally

Open `index.html` in a browser. For a local web server, run:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new **public** repository named `YOUR-USERNAME.github.io` (replace `YOUR-USERNAME` with your GitHub username). A public repository works with the free GitHub Pages plan.
2. Upload the contents of this folder to the repository's root. The root must contain `index.html`, `styles.css`, and `script.js`.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then press **Save**.
6. Wait for the Pages deployment to finish. The site will be at `https://YOUR-USERNAME.github.io/`.

For a project repository with a different name, the address is `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Before publishing

- Confirm the current CV PDF linked near the top. The Google Drive link came from the current Google Site and may point to an older CV. Replace it with a current PDF in this repository (for example `assets/Md-Zulkernain-Haider-CV.pdf`) and update the link in `index.html` if needed.
- Confirm education and appointment dates, GPA/class rank, and the public contact email. The new page uses Purdue details from the latest user context and retains relevant prior site/CV records.
- The older CV included a street address and phone number. They are intentionally omitted from this public portfolio.
- If you prefer to use another email, update the `mailto:` links in `index.html`.

## Customize

- Edit all content in `index.html`.
- Change colors, typography, and responsive layout in `styles.css`.
- Mobile navigation and the footer year are handled by `script.js`.
- The favicon is `assets/favicon.svg`.
