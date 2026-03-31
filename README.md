# Samuel Nweke Personal Website

This folder contains a static personal website ready for GitHub Pages.

## Files

- `index.html` — main website
- `styles.css` — site styling
- `Samuel_Nweke_CV.html` — CV page
- `cv.css` — CV styling
- `assets/profile.jpg` — profile photo

## Publish with GitHub Pages

### Option 1: Publish from a GitHub repository root
If you want this site to be the main content of a repository:

1. Create a new GitHub repository, for example: `samuel-nweke-portfolio`
2. Upload the contents of this `site/` folder to the root of that repository
3. On GitHub, go to **Settings** → **Pages**
4. Under **Build and deployment**, choose:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save
6. GitHub will publish the site and give you a URL like:
   `https://yourusername.github.io/samuel-nweke-portfolio/`

### Option 2: Publish from the current workspace repo using `/site`
If this repository is pushed to GitHub as-is:

1. Push this repository to GitHub
2. Go to **Settings** → **Pages**
3. Under **Build and deployment**, choose:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/site`
4. Save
5. GitHub will publish the site from the `site/` directory

## Notes

- The CV button currently opens `Samuel_Nweke_CV.html`
- For a downloadable PDF CV later, export the CV page to PDF and add the PDF file into this folder
- If you want a custom domain later, it can be added in GitHub Pages settings
