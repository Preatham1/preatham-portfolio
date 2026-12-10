# Preatham Kare: portfolio website

Live: https://preatham-portfolio.pages.dev (Cloudflare Pages, free plan)

Plain HTML, CSS and a little JavaScript. No build step, no cookies, no analytics, no external scripts or fonts.

| File | What it is |
|---|---|
| `index.html` | Home: intro, SpendMap, engineering challenges, projects, experience, education, skills, credentials, contact |
| `projects/spendmap.html` | SpendMap case study |
| `resume.html` | Public résumé (no phone number) |
| `assets/Preatham_Kare_Resume.pdf` | PDF of `resume.html` |
| `assets/css/style.css` | All styles (colours at the top) |
| `assets/js/main.js` | Menu, header, reveal animation |
| `_headers` | Security headers (Cloudflare Pages) |
| `robots.txt`, `sitemap.xml`, `404.html` | Search engines and the not-found page |

## Update the site
1. Edit the file (e.g. a project in `index.html`).
2. Preview: `python3 -m http.server 8101 --bind 127.0.0.1` in this folder, then open http://localhost:8101
3. `git add -A && git commit -m "Describe the change" && git push` → Cloudflare Pages redeploys in about a minute.

Re-export the résumé PDF after editing `resume.html`:
`"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf=assets/Preatham_Kare_Resume.pdf "file://$PWD/resume.html"`

Never add: phone number, home address, CGPA (by choice), SpendMap source code, real financial data.

© Preatham Kare. All rights reserved. No licence is granted to reuse this site's content or design.
