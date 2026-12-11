# Preatham Kare: portfolio website

Live: https://preathamkare.pages.dev (Cloudflare Pages, free plan)

**New here? Read [PORTFOLIO_EDITING_GUIDE.md](PORTFOLIO_EDITING_GUIDE.md)**: which file to edit for every kind of change, and how to publish.

Plain HTML, CSS and a little JavaScript. No build step, no cookies, no analytics, no external scripts or fonts.

| File | What it is |
|---|---|
| `index.html` | Home: intro, SpendMap, engineering challenges, projects, experience, education, skills, credentials, contact |
| `projects/spendmap.html` | SpendMap case study |
| `resume.html` | Public résumé (no phone number) |
| `assets/Preatham_Kare_Resume.pdf` | PDF of `resume.html` |
| `assets/css/style.css` | Engineer design for the home page and résumé (colours at the top) |
| `assets/css/quiet.css` | Quiet Studio design, used only by the SpendMap case study |
| `assets/js/main.js` | Menu, header, reveal animation |
| `_headers` | Security headers (Cloudflare Pages) |
| `robots.txt`, `sitemap.xml`, `404.html` | Search engines and the not-found page |
| `google2b96266b18aa5ea5.html` | Google Search Console ownership proof. **Never rename, edit or delete it.** |

## Publish your edits (every time)

Saving a file only changes your Mac. The public site changes only after you **commit and push**.

**1. Open Terminal and go to the project folder**

```bash
cd ~/Desktop/Websites/preathamkare
```

**2. Preview on your Mac (optional, recommended).** Run this, open http://localhost:8101, check the page, then press `Ctrl + C` in Terminal to stop it.

```bash
python3 -m http.server 8101 --bind 127.0.0.1
```

**3. See what you changed**

```bash
git status
```

```bash
git diff
```

**4. Save a version and publish it** (change the message in quotes to describe your edit)

```bash
git add -A && git commit -m "Describe the change" && git push
```

If it prints `nothing to commit`, your edits are already published (or the file was saved somewhere else; check you edited files inside this folder).

**5. Check that Cloudflare published it** (usually under a minute)

- Cloudflare dashboard → **Workers & Pages** → **preathamkare** → **Deployments**. The top row should show your commit message with a green **Success**. A red **Failed** means nothing changed publicly; click it to read the log.
- Or compare your Mac with the live site from Terminal. `LIVE MATCHES` means it's live:

```bash
curl -s https://preathamkare.pages.dev/ | cmp -s - index.html && echo "LIVE MATCHES" || echo "NOT YET: wait a minute and retry"
```

- On your phone, pull down to refresh. If it still looks old, open the page in a private tab (phones keep a saved copy for a while).

**Undo a bad publish:** Cloudflare → **Deployments** → the previous good row → **⋯** → **Rollback to this deployment**. Then fix the file and publish again.

**Important:** edit files only inside `~/Desktop/Websites/preathamkare`. Files saved in any other folder are not part of the website.

Re-export the résumé PDF after editing `resume.html`:
`"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf=assets/Preatham_Kare_Resume.pdf "file://$PWD/resume.html"`

Never add: phone number, home address, CGPA (by choice), SpendMap source code, real financial data.

© Preatham Kare. All rights reserved. No licence is granted to reuse this site's content or design.
