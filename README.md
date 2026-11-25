# PM-APPLY 2027 website

This package is a static GitHub Pages site for PM-APPLY 2027.
It uses plain HTML and CSS, so there is **no build step**, **no Jekyll setup**, and **no extra software** needed.

## Files in this package
- `index.html` — the full website
- `pm-apply-logo.png` — the selected full PM-APPLY logo
- `pm-apply-icon.png` — the smaller icon used in the navigation bar and browser tab

## How to get the webpage working on GitHub Pages

### Option A — recommended: create a workshop organization site
1. Sign in to GitHub.
2. Create a GitHub **organization** (recommended handle: `pm-apply`, if available).
3. Inside that organization, create a new **public** repository named exactly:
   - `pm-apply.github.io`
4. Upload **all three files** from this package (`index.html`, `pm-apply-logo.png`, `pm-apply-icon.png`) to the **root** of the repository.
5. Open the repository and go to:
   - **Settings → Pages**
6. Under **Build and deployment**:
   - choose **Deploy from a branch**
   - choose branch **main**
   - choose folder **/(root)**
   - click **Save**
7. Wait 1–3 minutes. GitHub will publish the site automatically.
8. Your website should appear at:
   - `https://pm-apply.github.io/`
   (or the equivalent URL for your chosen organization name)

### Option B — if you already created the repository
1. Open your existing repository.
2. Back up your current `index.html` if you made edits you want to keep.
3. Upload and replace:
   - `index.html`
   - `pm-apply-logo.png`
   - `pm-apply-icon.png`
4. Commit the changes.
5. Check **Settings → Pages** and make sure deployment is enabled from `main` and `/(root)`.
6. Refresh the site after GitHub finishes deploying.

## How to edit the website later
- Open `index.html` in GitHub.
- Click the pencil/edit button.
- Change the text you want.
- Commit the change.
- GitHub Pages will redeploy automatically.

## What you should still verify before public release
- Final workshop submission deadlines
- Final workshop day/date
- EasyChair submission link
- Confirmed programme committee members
- Any keynote speaker details
- Whether you want to publicly announce the workshop immediately

## Notes
- The site is intentionally independent from any official CAiSE template.
- The selected logo is used as the main homepage logo.
- The smaller navigation/browser icon is a cropped derivative of the same logo so the page remains visually consistent.
