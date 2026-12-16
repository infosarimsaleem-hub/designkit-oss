# Publish DesignKit OSS on GitHub Pages

Destination repository: **infosarimsaleem-hub/designkit-oss**
Expected website: **https://infosarimsaleem-hub.github.io/designkit-oss/**

The public website is available at https://infosarimsaleem-hub.github.io/designkit-oss/ .

## 1. Extract the ZIP

Download `designkit-oss-v1.0.0.zip` and extract it. Open the extracted `designkit-oss` folder. You should see `index.html`, `style.css`, `core.js`, `script.js`, and the documentation.

Double-click `index.html` if you want to try the website before uploading.

## 2. Open or create the repository

Sign into GitHub as **infosarimsaleem-hub** and open:

https://github.com/infosarimsaleem-hub/designkit-oss

If this repository already exists, use it. If it does not exist:

1. Visit https://github.com/new .
2. Choose owner **infosarimsaleem-hub**.
3. Enter repository name **designkit-oss**.
4. Description: `Free, privacy-first, open-source tools for designers and print professionals.`
5. Select **Public** to use GitHub Pages with a free account.
6. You can leave README, license, and .gitignore initialization unchecked; these files are included in the package.
7. Click **Create repository**.

## 3. Upload the extracted contents

1. On the repository's **Code** tab, choose **Add file → Upload files**. For an empty repository, use the **uploading an existing file** link in Quick setup.
2. Open the extracted `designkit-oss` folder on your computer.
3. Drag **the files and the `tests` folder inside it** onto GitHub's upload area. Do not drag the outer `designkit-oss` folder, and do not upload the ZIP.
4. Check that `index.html`, `style.css`, `core.js`, `script.js`, and `favicon.svg` appear at the top level, alongside README and LICENSE. The optional hidden `.nojekyll` file may not appear in your file picker; this simple site also works without it.
5. If the repository has an existing README or license, this upload replaces files with the same names. Review those replacements. The supplied license attributes the new project to infosarimsaleem-hub.
6. Enter commit message **Add DesignKit OSS v1.0.0**.
7. Select **Commit directly to the main branch**, if that choice is shown, and click **Commit changes**. An empty repository's first commit normally creates `main`. If your repository uses a different default branch, use that actual branch in the next step.

Correct root structure:

```text
infosarimsaleem-hub/designkit-oss
├── index.html
├── style.css
├── core.js
├── script.js
├── favicon.svg
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── GITHUB-PAGES.md
├── TEST-REPORT.md
└── tests/
```

## 4. Enable Pages

1. Open https://github.com/infosarimsaleem-hub/designkit-oss/settings/pages .
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Under **Branch**, select **main** (or the actual branch you uploaded to).
4. Select **/ (root)** as the folder.
5. Click **Save**.
6. Wait for the Pages deployment to finish. Check the repository's **Actions** tab for the Pages build/deployment result. This can take several minutes.
7. Return to **Settings → Pages** and open **Visit site** once GitHub shows it.

These settings follow GitHub's official guide:
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 5. Verify the live site

Open https://infosarimsaleem-hub.github.io/designkit-oss/ .

- A4, 300 PPI, 3 mm bleed should show **216 × 303 mm** and **2,552 × 3,579 px** with bleed.
- Choose a small PNG, set a new width, export JPEG, and download it.
- Convert `#FF0000`: RGB **255, 0, 0**; approximate CMYK **0%, 100%, 100%, 0%**.
- Resize 1920 × 1080 to width 1280: output **1280 × 720**.
- Toggle the theme and open the site on your phone.

## If something looks wrong

- **404:** confirm the deployment succeeded, the selected branch is correct, and `index.html` is at that branch's root. The project URL must include `/designkit-oss/`.
- **Only the README appears:** `index.html` is missing or nested inside an extra folder.
- **No styling or nonworking tools:** check that `style.css`, `core.js`, and `script.js` were uploaded beside `index.html`, with exact lowercase names. Refresh after the latest deployment succeeds.
- **Pages settings missing:** confirm that you own or administer this repository and it is public if using a free account.
- **Old content:** wait for the latest deployment, then hard-refresh the browser.

To update the website later, upload the changed files to the same branch and commit. Pages will redeploy from that branch. No custom domain or paid hosting is required.
