# Urban Company — Independent AI Discovery Engine

**Independent NextLeap product-management research project. Not affiliated with or endorsed by Urban Company.**

A static black-and-white research dashboard and conversational evidence explorer built from a supplied dataset of 3,445 feedback records (Google Play, Reddit, Trustpilot). It supports eight research questions, topic and source comparisons, evidence browsing, opportunity hypothesis ranking, a 20-item manual label/evaluation workspace, and a companion [AI Evidence Log](./evidence-log.html).

## Open the app

If GitHub Pages is enabled for the `main` branch `/ (root)`, the website is published at:

`https://YOUR_GITHUB_USERNAME.github.io/urban-company-discovery/`

The Evidence Log is at:

`https://YOUR_GITHUB_USERNAME.github.io/urban-company-discovery/evidence-log.html`

**The repository name in the URLs above is an example.** If you use another repository name, change the last segment accordingly.

## Deploy with GitHub Pages

1. Create a **public** repository named `urban-company-discovery` on GitHub.
2. Upload the **contents of this folder** (not the ZIP file itself) to the repository root. Ensure `index.html` is visible next to `README.md`.
3. Open repository **Settings → Pages**. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then **Save**.
4. GitHub will provide the published URL once deployment succeeds. Test from an incognito browser session.

See [DEPLOY_GITHUB.md](./DEPLOY_GITHUB.md) for both website and Git command steps.

## Local testing

In this directory run:

```bat
python -m http.server 8505
```

Open http://localhost:8505/ . No Python packages or API keys are required.

## Methodology and caveats

- The chat is **programmed conversational retrieval** over precomputed machine-learning labels and topic models. It is **not** an unrestricted live LLM.
- All 3,445 records have internal identifiers; individual public URLs were absent from the supplied workbook.
- Evidence-theme counts are **not** verified 90-day retention statistics. The dataset has no customer-level booking histories or outcomes.
- The 20-item golden set is **awaiting independent human labels**; the project does not claim a measured model accuracy yet.
- This static website makes `data/research.json` and all text it contains **publicly downloadable**. Review the content before publishing. Do not add participant interviews, identifiable personal information, private spreadsheets, API keys, or credentials.
- Browser-saved sessions remain on each visitor's own device; they are not uploaded to this repository by the app.

This is the **AI discovery engine**, not the separately required customer-facing AI-native MVP.
