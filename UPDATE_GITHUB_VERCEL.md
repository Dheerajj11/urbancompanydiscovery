# Update your existing Discovery Engine (GitHub + Vercel)

You do **not** need a new repository, Vercel project or plan. This update modifies the existing dashboard and keeps the chatbot, review data and navigation intact.

## Using the small UPDATE-only ZIP

1. Extract `UC_Discovery_Golden_Results_UPDATE_ONLY.zip`.
2. In your GitHub repository `Dheerajj11/urbancompanydiscovery`, update these paths exactly (retain folder names):
   - `index.html`
   - `assets/app.js`
   - `assets/app.css`
   - `data/golden_candidate_suggestions.json`
   - `data/golden_set_published.json`
3. Keep the other existing files (`data/research.json`, all reports, evidence log) untouched.
4. Commit directly to the `main` branch. Vercel's existing Git integration should automatically redeploy.
5. Open the same Vercel site. Click **Golden Set Results** in the sidebar, or open `https://urbancompanydiscovery.vercel.app/#golden` if that is your actual project domain.
6. Hard-refresh with Ctrl+Shift+R if the old app is cached. Test a mobile view and the other original tabs.

### Safe alternative: upload the full ZIP

If the repository matches the included baseline, extract `UC_Discovery_Engine_With_Integrated_Golden_Results.zip` and upload its **contents** at the repository root, preserving `assets/`, `data/` and `reports/`. This includes `research.json`. Do not upload the ZIP file itself as the website.

### GitHub web upload tip

You can upload folders by dragging them from File Explorer onto GitHub's **Add file → Upload files** page; check that GitHub displays `assets/app.js` and not just `app.js` at the repository root. To safely replace a single existing file without moving folders, open the file in GitHub, click the edit icon, paste the new content, then commit. A local Git workflow (`git pull`, copy files, `git add`, `git commit`, `git push`) is more reliable for multiple files.

## How to publish real 20-item human agreement results

1. In the deployed app, open **Methods & evaluation**.
2. Independently read each of the 20 records and save your primary-theme label **before** viewing the frozen engine prediction. The first saved label is preserved even if you later change it.
3. Open **Golden Set Results** and select **My browser draft**. After 20/20 labels, your human–engine agreement is calculated from the first-pass labels.
4. Click **Download publishable label JSON**.
5. Upload the downloaded file into your GitHub repository at **`data/golden_set_published.json`** and overwrite the blank placeholder. GitHub changes should trigger Vercel redeployment.
6. Check the site from **Incognito** under **Published labels**. It must show 20/20 and the corresponding agreement before you cite a score in NextLeap.

**Do not import or copy the AI-prepared suggestions as human labels.** Human labels must be independently reviewed. If you already viewed the suggestions before labelling, disclose this limitation in your evidence log.

## Local run

From the directory containing `index.html` run:

```bat
python -m http.server 8505
```

Then open `http://localhost:8505/#golden`. No npm install required.

## Troubleshooting

- **Blank dashboard:** `data/research.json` is missing or has the wrong path.
- **Golden results N/A:** no independent 20-item human set has been published; complete Methods & evaluation.
- **Human labels visible only to you:** browser storage is local; upload `data/golden_set_published.json` and check Incognito.
- **Page unchanged after commit:** check Vercel deployments for the latest `main` commit, wait for a successful deployment, then hard-refresh.
- **Cannot see the new tab:** update both `index.html` and `assets/app.js`, and ensure `assets/app.css` is present.
- **404 on `/#golden`:** verify repository root includes `index.html` and the existing Vercel project's Root Directory remains `./`.

### Source and evaluation limitations

The engine is an offline programmatic retrieval and classification prototype, not a live hosted LLM. Feedback is biased toward vocal commenters; absence of a repeat mention is not evidence of non-return. No verified completed 90-day repeat booking rate is available.
