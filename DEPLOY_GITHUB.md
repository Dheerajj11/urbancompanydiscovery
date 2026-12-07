# Publish Urban Company AI Discovery Engine on GitHub Pages

## Option A — GitHub website (no Git needed)

1. Sign in to https://github.com/new.
2. Repository name: `urban-company-discovery`. Visibility: **Public** (needed for GitHub Pages on a free personal account).
3. Select **Create repository**. It is easiest to create it empty without generating another README.
4. In the repository, choose **Add file → Upload files**.
5. **Extract the ZIP first.** Drag the files and folders **inside** `UC_GitHub_Pages_Ready` into the GitHub upload area. Do not upload the `.zip` as the website.
6. Check that the repository root contains `index.html`, `assets/`, `data/`, `reports/`, `evidence-log.html`. Commit the upload to `main`.
7. Under **Settings → Pages** choose **Source: Deploy from a branch**, branch `main`, folder `/(root)`. Save.
8. Open the URL displayed in GitHub Pages settings. It should follow the format `https://USERNAME.github.io/urban-company-discovery/`.
9. Check that the home page renders, Discover opens all eight questions, Dashboard & Charts works, evidence records load, and the evidence log link opens.

## Option B — Command Prompt with Git installed

Start CMD inside the extracted `UC_GitHub_Pages_Ready` folder, then run commands one at a time:

```bat
git init
git branch -M main
git add .
git commit -m "Initial Urban Company discovery engine"
git remote add origin https://github.com/YOUR_USERNAME/urban-company-discovery.git
git push -u origin main
```

**Before `git push`:** Create that repository on GitHub first. Replace `YOUR_USERNAME` with your actual username. GitHub will require an authenticated sign-in; do not share personal access tokens or passwords in chat.

Then enable Pages as in Option A, step 7.

## Frequent problems

- **Directory listing instead of app**: `index.html` is in a subfolder. Move the contents of that folder to the publishing root, or change the Pages source to the correct `docs/` folder.
- **404 immediately after saving**: verify branch `main` + `/(root)` and view your Pages deployment status; confirm the exact URL displayed by GitHub.
- **App loads but no data**: `data/research.json` wasn't uploaded or its filename capitalization changed. Check the browser's network requests.
- **Blank CSS or scripts**: ensure `assets/app.css` and `assets/app.js` are present. Asset paths in this project are relative and support project subpaths.
- **Saved conversations missing on another browser**: sessions are intentionally saved in the local browser, not synced online.

## Public-data safety

GitHub Pages publicly serves the complete packaged `data/research.json`. Public visibility is necessary for mentor access and means the uploaded records can be copied by anyone. Review the source content and rights to republish before pushing. Keep private interviews and the original workbook out of the public website.
