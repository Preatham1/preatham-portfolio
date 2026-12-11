# Portfolio editing guide

How to change your portfolio yourself and publish it, with no AI tools needed.
Written 11 Dec 2026 from the real files in this folder.

- **Live site:** https://preathamkare.pages.dev
- **Folder on your Mac:** `~/Desktop/Websites/preathamkare` (always edit here, nowhere else)
- **GitHub repository:** https://github.com/Preatham1/preatham-portfolio (the name differs from the folder; that's fine)
- **Hosting:** Cloudflare Pages project `preathamkare`, free plan. Every push to `main` publishes automatically.

> This file is public (the repository is public and Cloudflare serves every file in it). Never write passwords,
> phone numbers, addresses or anything private here or anywhere in this folder.

---

## 1. The files, in plain words

The site is plain HTML, CSS and one JavaScript file. There is **no build step and no generated file**: what you
save is exactly what goes online. No file in this folder is generated automatically, except the résumé PDF, which
you re-create from `resume.html` (section 5).

| File | What it is | Edit it? |
|---|---|---|
| `index.html` | The home page: intro, SpendMap summary, challenges, other projects, experience, education, skills, certifications, courses, contact, footer | Yes, most changes happen here |
| `projects/spendmap.html` | The SpendMap case study page (Quiet Studio design) | Yes |
| `resume.html` | The public résumé web page | Yes; then re-create the PDF |
| `assets/Preatham_Kare_Resume.pdf` | The PDF people download | Replace it, don't edit it (section 5) |
| `assets/css/style.css` | Design of the home page, résumé and 404 page ("Engineer": dark, green accents) | Only for design changes |
| `assets/css/quiet.css` | Design of the SpendMap case study only ("Quiet Studio": warm paper, red accents) | Only for design changes |
| `assets/js/main.js` | Mobile menu, header line on scroll, fade-in animation, footer year | Rarely |
| `assets/img/` | Images: `spendmap-home.jpg`, `spendmap-analytics.jpg`, `spendmap-history.jpg` (phone screens, fictional data), `spendmap-icon.svg` (app icon), `favicon.svg` (browser tab icon) | Replace images here |
| `404.html` | The "page not found" page | Rarely |
| `sitemap.xml` | List of pages for Google | Only when you add or remove a page, or change the address |
| `robots.txt` | Tells search engines they may read the site and where the sitemap is | Only if the address changes |
| `_headers` | Security settings for Cloudflare (blocks outside scripts, framing, etc.) | Don't touch unless you know why |
| `google2b96266b18aa5ea5.html` | Proves to Google Search Console that you own the site | **Never edit, rename or delete** |
| `README.md`, this guide | Notes for you | Yes |
| `.gitignore` | Tells Git which files never to upload (keys, databases, Mac junk files) | No |

### How an HTML file is laid out
Text sits between tags. Change only the words between `>` and `<`, and keep every tag you open closed again:

```html
<h3>Sentinel Nexus</h3>                 ← heading: change "Sentinel Nexus"
<p class="meta">Jun 2026 – Jul 2026</p> ← small grey date line
<p>An enterprise decision-intelligence app…</p>  ← paragraph
<li>Python</li>                          ← one item in a list (e.g. one tag chip)
<a href="https://github.com/…">GitHub →</a>  ← link: address in href="…", visible text between > <
```

Each part of `index.html` starts with a comment like `<!-- Skills -->`. In VS Code press **Cmd + F** and search
for that comment, or for a sentence you can see on the website, to jump straight to it.

---

## 2. `index.html` section by section

Search for the text in the first column (Cmd + F).

| Search for | Section on the website | What to edit there |
|---|---|---|
| `<title>` and `name="description"` (top of the file) | Browser tab title and the text Google shows under your link | The words inside the quotes |
| `property="og:` | What LinkedIn/WhatsApp show when someone shares your link | `og:title`, `og:description`, `og:image` (a full https address of an image on your site) |
| `"@type": "Person"` | Hidden profile info for Google | `jobTitle`, `alumniOf`, `knowsAbout`, `sameAs` (your LinkedIn and GitHub) |
| `<nav class="nav" id="site-nav"` | Top menu (Work, Experience, Skills…) | Each `<a href="#skills">Skills</a>` jumps to the section with `id="skills"` |
| `<!-- Hero -->` | Big intro at the top | Name in `<h1>`, title line in `class="role"`, introduction paragraph in `class="intro"`, buttons in `class="actions"`, the four highlight boxes in `class="stats"` (number in `<b>`, label in `<span>`) |
| `<!-- Flagship -->` | SpendMap card on the home page | Badges (`badge solo`, `badge status`), description, bullet points (`class="points"`), tech chips (`class="tags"`), screenshots (`class="phones"`), "Read the case study" button |
| `<!-- Engineering challenges -->` | "Problems SpendMap had to solve" | Each `<div class="challenge reveal">` is one box: `<h3>` title, `<p>` text |
| `<!-- Other projects -->` | "Other work" project cards | Each `<article class="card project reveal">…</article>` is one project (section 4) |
| `<!-- Experience -->` | Experience timeline and Education card | Each `<li class="reveal">` inside `<ol class="timeline">` is one job; the Education card is the `<div class="card reveal">` under "education" |
| `<!-- Skills -->` | Skills grid | Each `<div class="card reveal"><h3>languages</h3><ul class="tags">…` is one group; each `<li>` is one skill chip |
| `<!-- Credentials -->` | Certification, achievement and Courses | Each certification is a `<div class="card reveal">` block; courses are `<li>` items inside `<ul class="cred-list">` |
| `<!-- Contact -->` | "Let's talk" and its buttons | LinkedIn, GitHub, Résumé and Gmail buttons |
| `<footer class="site-footer">` | Bottom line | GitHub and LinkedIn links. The year updates itself (`main.js`) |
| `EBENBYTE_LINK` | (hidden) | A ready-made "Product page" button for when ebenbyte.pages.dev is published: remove the `<!--` and `-->` around it |

**Badge styles** you can use on projects: `badge solo` (green, "Solo project"), `badge team` (blue), `badge hack`
(amber, hackathons/organisations), `badge status` (coral, status). Example:
`<span class="badge solo">Solo project</span>`

---

## 3. `projects/spendmap.html` (case study)

| To change | Search for | Notes |
|---|---|---|
| Headline and short description | `<!-- Hero -->` | `<h1>` is the headline; `<p class="lead">` is the sentence under it |
| Status line at the top | `In testing with selected users` | One `<li class="pill">` per pill (Solo project, Native Android, dates, status) |
| Screenshots | `<!-- Screens -->` | Three `<figure>` blocks. To change a picture, replace the file in `assets/img/` with the same name, size 1080 × 2340 px, **fictional data only**. Caption text is in `<figcaption>` |
| Automated test count | `291` | Appears 4 times in this file's family: here in `<!-- Facts -->` ("291 JUnit tests") and `<!-- Process -->` ("291 JUnit tests;"), plus `index.html` (hero stats and SpendMap bullet points) and `resume.html` (SpendMap project). Use Cmd + Shift + F in VS Code to find all of them at once |
| At-a-glance facts | `<!-- Facts -->` | Each `<div><dt>Label</dt><dd>Value</dd></div>` |
| Problem and idea | `<!-- Problem / idea -->` | Two `<h2>` + `<p class="body-text">` blocks |
| Features ("What I built") | `<!-- What I built -->` | Six `<div class="card feature reveal">` cards; edit the `<h3>` and `<p>`; leave the `<svg>` icon as it is |
| Engineering challenges | `<!-- Hard parts -->` | Six `<div class="card challenge reveal">` cards, numbered with `<span class="num">01</span>` |
| How I worked | `<!-- Process -->` | Four `<li>` steps: `<b>` title, `<span>` text |
| Technology stack | `class="stack"` | One `<li>` per technology |
| Development status | `<!-- Status -->` | The `<p>` sentence in the status card. Also update the status pill at the top, the coral badge in `index.html` (`badge status`) and, if needed, `resume.html` |
| Google Play download link | `<!-- Status -->`, inside `<div class="actions">` | Not present yet. **Only after SpendMap is really live on Google Play**, add: `<a class="btn" href="https://play.google.com/store/apps/details?id=com.preatham.spendmap" rel="noopener">Get it on Google Play</a>` and change the status text and pills to say it's available |
| Promotional video | Under `<!-- Screens -->` | Not present yet. The security settings in `_headers` block outside videos, so a YouTube embed would not show. The simple, safe option is a link button: `<a class="btn ghost" href="https://youtu.be/YOUR_VIDEO_ID" rel="noopener">Watch the demo</a>` |
| Bottom buttons (Back, LinkedIn, Email) | `← Back to portfolio` | |

---

## 4. "What do I want to change?" quick table

| I want to… | File(s) | Where | Anything else? |
|---|---|---|---|
| Change my professional introduction | `index.html` | `<!-- Hero -->` → `<p class="intro">` (and `class="role"` for the title line) | Also `name="description"` and `og:description` at the top; résumé summary in `resume.html` ("Professional summary") |
| Add a new project | `index.html` | `<!-- Other projects -->`: copy a whole `<article class="card project reveal">` … `</article>` block, paste it, change title, dates, text, tags, links | Add it to `resume.html` ("Projects") if it belongs there. Projects with no repository simply have no GitHub line |
| Remove an existing project | `index.html` | Delete its whole `<article …>` … `</article>` block | Also remove it from `resume.html` if listed |
| Update my technical skills | `index.html` | `<!-- Skills -->`: add/remove `<li>` items | `resume.html` ("Technical skills"); `knowsAbout` at the top of `index.html` (optional) |
| Add a certification | `index.html` | `<!-- Credentials -->`: copy the Oracle `<div class="card reveal" …>` block; or add an `<li>` to `cred-list` for a course | `resume.html` ("Certifications & achievements") |
| Add employment experience | `index.html` | `<!-- Experience -->`: copy one `<li class="reveal">` … `</li>` inside `<ol class="timeline">`; newest goes first | `resume.html` ("Experience & training programmes") |
| Change my email address | `index.html` (Contact, `mailto:`), `projects/spendmap.html` ("Email me"), `resume.html` (top) | Search the whole folder for `mailto:` with Cmd + Shift + F | Re-create the résumé PDF |
| Change my LinkedIn link | `index.html` (hero, contact, `sameAs`), `projects/spendmap.html` (button and footer), `resume.html` | Search for `linkedin.com/in/` | Re-create the résumé PDF |
| Change my GitHub link | same three files | Search for `github.com/Preatham1"` | Re-create the résumé PDF |
| Update my résumé | `resume.html` | Each `<h2>` is a résumé section | Then re-create the PDF (section 5) |
| Replace the downloadable résumé PDF | `assets/Preatham_Kare_Resume.pdf` | Overwrite the file, keeping **exactly the same name** | None: every link already points to that name |
| Change my profile photo | (no photo yet) | To add one: put `profile.jpg` (square, e.g. 400 × 400, under 200 KB) in `assets/img/`, then in `<!-- Hero -->` above `<h1>` add `<img src="/assets/img/profile.jpg" width="120" height="120" alt="Preatham Kare" style="border-radius:50%;margin-bottom:12px">` | Optional: use it as `og:image` |
| Change website colours | `assets/css/style.css` (home, résumé), `assets/css/quiet.css` (case study) | The `:root { … }` block at the very top (section 6) | That changes your approved design, so try it locally first |
| Edit the SpendMap case study | `projects/spendmap.html` | Section 3 | Keep the home page SpendMap card in `index.html` consistent |
| Add a Google Play download button | `projects/spendmap.html` (and optionally `index.html` Flagship `class="actions"`) | Section 3, "Google Play download link" | Only once the app is live; update every "not on Google Play yet" sentence |
| Add a promotional video | `projects/spendmap.html` | Section 3, "Promotional video" | |
| Change website metadata (Google/LinkedIn preview) | Top of each page: `<title>`, `name="description"`, `og:title`, `og:description`, `og:image` | | After changing, LinkedIn's Post Inspector (linkedin.com/post-inspector) refreshes its preview |
| Change the website address | Every file containing `https://preathamkare.pages.dev`: `index.html`, `resume.html`, `projects/spendmap.html` (canonical and `og:image`), `sitemap.xml`, `robots.txt`, `README.md`, this guide | Search for `preathamkare.pages.dev` | Needs a new Cloudflare Pages project (names can't be renamed), Google Search Console, Play Console, LinkedIn |
| Add a whole new page | Copy `projects/spendmap.html` (Quiet Studio) or use `index.html`'s head (Engineer) | Change `<title>`, description and `canonical` | Add its address to `sitemap.xml` (without `.html`) |

---

## 5. Re-create the résumé PDF after editing `resume.html`

Requires Google Chrome. In Terminal:

```bash
cd ~/Desktop/Websites/preathamkare
```

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --print-to-pdf=assets/Preatham_Kare_Resume.pdf "file://$PWD/resume.html"
```

Open the new PDF (double-click it in Finder) and check it is still one page. Alternative: open the résumé page in
Chrome → **Cmd + P** → Destination **Save as PDF** → More settings → untick **Headers and footers** → save over
`assets/Preatham_Kare_Resume.pdf`.

---

## 6. CSS: where the design lives

**`assets/css/style.css` (Engineer: home page, résumé, 404)**

| What | Selector | Notes |
|---|---|---|
| All colours | `:root` at the top | `--bg` page background, `--card` card background, `--line` borders, `--text` main text, `--text-2`/`--text-3` greys, `--green` accent and primary buttons, `--coral` the dot after your name and status badges, `--blue` links and stat numbers, `--amber` hackathon badges |
| Fonts | `:root` → `--sans`, `--mono` | System fonts (no downloads, fast and private) |
| Page width, card roundness | `:root` → `--max`, `--radius` | |
| Header and menu | `.site-header`, `.brand`, `.nav`, `.menu-btn` | |
| Section spacing and titles | `section`, `.kicker` (green `// label`), `.section-title`, `.section-intro` | |
| Hero | `.hero`, `.hero h1`, `.role`, `.hero .intro`, `.prompt`, `.cursor` (blinking cursor) | Font sizes use `clamp(min, preferred, max)` so they shrink on phones |
| Buttons | `.btn`, `.btn.primary` | |
| Highlight numbers | `.stats`, `.stat b`, `.stat span` | |
| Cards and grids | `.card`, `.grid-2`, `.grid-3`, `.tags li`, `.badge` (+ `.solo`, `.team`, `.hack`, `.status`), `.meta` | |
| SpendMap card | `.flagship`, `.phones`, `.phone`, `.caption` | |
| Projects | `.project h3`, `.project p`, `.project .links` | |
| Challenges | `.challenge` | |
| Experience | `.timeline` and its `li` | |
| Skills | `.skills`, `.skills h3` | |
| Courses list | `.cred-list` | |
| Contact | `.contact` | |
| Footer | `.site-footer` | |
| Fade-in effect | `.reveal`, `.reveal.in` | |
| Phone/tablet layouts | `@media (max-width: 980px)`, `(max-width: 720px)` (mobile menu appears), `(max-width: 400px)` | at the bottom |

**`assets/css/quiet.css` (Quiet Studio: SpendMap case study only)**

| What | Selector |
|---|---|
| Colours, font, roundness | `:root`: `--paper` background, `--card` white cards, `--line`, `--ink` text (+ `--ink-2`, `--ink-3`), `--red` accent, `--red-soft` icon backgrounds, `--amber` status dot, `--radius`, `--font` |
| Header and back link | `.site-header`, `.back`, `.nav`, `.menu-btn` |
| Hero | `.hero h1`, `.lead`, `.app-icon`, `.pills`, `.pill` |
| Screenshots | `.screens`, `.phone`, `.note` |
| Facts strip | `.facts` |
| Cards | `.card`, `.feature`, `.ic` (icon square), `.challenge .num` |
| Process and stack | `.steps`, `.stack` |
| Status card and buttons | `.status`, `.btn`, `.btn.ghost` |
| Phone layouts | `@media (max-width: 960px)`, `720px`, `380px`, `340px` at the bottom |

Tip: change one value, save, refresh the local preview, and look. If you don't like it, **Cmd + Z** in VS Code.

---

## 7. JavaScript: `assets/js/main.js`

One small file, no outside code, no tracking. It does four things:

| Behaviour | Code to look for | Used by |
|---|---|---|
| Mobile menu (☰ button opens/closes the menu, closes after tapping a link) | `.menu-btn` and `site-nav` | both designs |
| Thin line under the header after you scroll | `scrolled` | both designs |
| Gentle fade-in of sections as you scroll (switched off for people who prefer less motion) | `IntersectionObserver` and `.reveal` | both designs |
| Current year in the footer | `year` | both designs |

To stop something fading in, remove `reveal` from its `class="…"`. There are no other interactive elements.

---

## 8. Publishing a change: the full routine

### Why saving isn't enough
Saving a file changes it **only on your Mac**. The public website is built by Cloudflare from your **GitHub**
repository. So you send changes to GitHub (commit + push), and Cloudflare notices within seconds, publishes the new
version and replaces the old one, usually in under a minute. You never upload the whole site by hand.

### A. Edit locally
1. **Install VS Code** (free): https://code.visualstudio.com → download for Mac → drag it into Applications.
2. **Open the folder:** VS Code → **File → Open Folder…** → Desktop → Websites → **preathamkare** → Open.
   (Or in Terminal: `open -a "Visual Studio Code" ~/Desktop/Websites/preathamkare`.)
3. Click a file in the left sidebar, edit, and **save with Cmd + S**. A white dot on the file's tab means unsaved.
4. **Preview on your Mac.** Open the Terminal app (Cmd + Space, type Terminal) and run these two commands:

```bash
cd ~/Desktop/Websites/preathamkare
```

```bash
python3 -m http.server 8101 --bind 127.0.0.1
```

   Then open http://localhost:8101 in your browser. After each save, refresh the page (Cmd + R).
   **Stop** the preview: click the Terminal window and press **Ctrl + C**. **Restart**: run the `python3` line again
   (pressing the ↑ key brings it back). If it says "Address already in use", a preview is already running in
   another Terminal window: use that one, or close it.
   (Double-clicking the .html files directly shows the page without its design. Use the preview instead.)

### B. Save a version with Git and send it to GitHub
Open a new Terminal window (Cmd + N) so the preview can keep running.

| Command | What it means |
|---|---|
| `cd ~/Desktop/Websites/preathamkare` | "Change directory": go into the portfolio folder. Every Git command must run inside it |
| `git status` | Lists what changed since the last saved version. Red = changed but not chosen yet; green = chosen for the next version |
| `git diff` | Shows the exact lines you changed (red `-` removed, green `+` added). Press **q** to exit |
| `git add index.html` | Chooses ("stages") a file to include in the next version. Name only the files you meant to change |
| `git commit -m "Add Sentinel Nexus demo link"` | Saves the chosen files as a version on your Mac, with a short description |
| `git push` | Sends your saved versions to GitHub. **This is the step that makes Cloudflare publish** |

A typical session:

```bash
cd ~/Desktop/Websites/preathamkare
```

```bash
git status
```

```bash
git diff
```

```bash
git add index.html projects/spendmap.html
```

```bash
git commit -m "Describe what you changed"
```

```bash
git push
```

**Stage only what you intended.** List the files by name in `git add` (as above) instead of `git add -A`, which
takes everything. Run `git status` before committing: only the files you meant should be green. If you staged a
file by mistake: `git restore --staged FILENAME`. To throw away unsaved-to-Git edits in one file and go back to the
last version: `git restore FILENAME` (this cannot be undone).

If `git push` is refused with "Updates were rejected", someone (or you, from GitHub's website) changed the
repository; run `git pull` and then `git push` again.

### C. Check that Cloudflare published it
1. **Dashboard:** https://dash.cloudflare.com → **Workers & Pages** → **preathamkare** → **Deployments**.
   The top row shows your commit message and a short code (e.g. `8c287a7`). A spinner means building; a green
   tick / **Success** means it's live; **Failed** means the old version is still online.
2. **Which version is live?** Compare the short code on the top **Production** row with `git log --oneline -1` in
   Terminal. Same code = your latest version is live.
3. **From Terminal**, one line that compares your Mac with the live home page:

```bash
curl -s https://preathamkare.pages.dev/ | cmp -s - index.html && echo "LIVE MATCHES" || echo "NOT YET: wait a minute and retry"
```

4. **See it fresh in a browser:** on the Mac press **Cmd + Shift + R** on the page; on a phone open it in a
   private/incognito tab. Browsers keep a saved copy for a while, so the live site may be updated before your browser shows it.

### D. If something goes wrong
- **Deployment failed:** click the failed row → read the log. With this plain site the usual causes are a temporary
  Cloudflare problem (click **Retry deployment**) or build settings that were changed (they must be: framework
  **None**, build command **empty**, output directory **/**, production branch **main**, under the project's
  **Settings → Builds**).
- **Page looks broken after a change:** you probably deleted a `<` or `>` or a closing tag. Run `git diff`, look at
  the red/green lines, fix, commit, push again.
- **Roll back immediately:** Deployments → find the last good row → **⋯** → **Rollback to this deployment**. The old
  version is live again within seconds. Your files on the Mac don't change, so fix them and push again later;
  the next push becomes live as usual.
- **Undo the last commit in Git** (safe, keeps history): `git revert HEAD` then `git push`.
- **Images or styles missing:** paths in this site start with `/` (e.g. `/assets/img/…`); keep them that way, and
  keep file names in lowercase exactly as written in the HTML.

---

## 9. Accounts and things outside this folder

| Where | What it holds | When to update |
|---|---|---|
| GitHub `Preatham1/preatham-portfolio` | The source of the site | Automatically, via `git push` |
| Cloudflare project `preathamkare` | The live site | Automatically. Sign in every few months so the account stays active |
| Google Search Console (ebenbyte@gmail.com) | Proof of ownership, search performance, sitemap | If the address changes. Keep `google2b96266b18aa5ea5.html` forever |
| Google Play Console → Account details → Website | Your verified developer website | If the address changes |
| LinkedIn → Edit contact info → Website, and Featured links | Link to the portfolio | If the address changes |
| Résumé PDF and any résumé you send elsewhere | — | When you update the résumé |

Free-plan limits (more than enough): 500 deployments a month, 20,000 files, 25 MB per file.
