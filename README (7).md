# Viral Son → Blogger (Blogspot) Theme
### Complete step-by-step conversion guide for beginners

> **Your setup**
> - **CSS + JS** → hosted in a **public GitHub repository** (served through the jsDelivr CDN)
> - **Images** → hosted on **Blogspot** (uploaded inside Blogger)
> - **Layout + Blogger tags** → one **`theme.xml`** file pasted into Blogger

This guide was written after opening your `viral-site-v8.zip` (38 HTML pages, 40 CSS files, 27 JS files). Every file name, line position and code patch below was checked against your real files.

---

## Table of contents

1. [The plan in one picture](#the-plan-in-one-picture)
2. [What I found in your project](#what-i-found-in-your-project)
3. [Master workflow (all phases)](#master-workflow-all-phases)
4. [Phase 1 – Accounts and tools](#phase-1--accounts-and-tools)
5. [Phase 2 – Put the images on Blogspot](#phase-2--put-the-images-on-blogspot)
6. [Phase 3 – Prepare the CSS and JS files](#phase-3--prepare-the-css-and-js-files)
7. [Phase 4 – Publish CSS and JS on GitHub](#phase-4--publish-css-and-js-on-github)
8. [Phase 5 – Build the XML theme (the core)](#phase-5--build-the-xml-theme-the-core)
9. [Phase 6 – Create the Blogger Pages and Labels](#phase-6--create-the-blogger-pages-and-labels)
10. [Phase 7 – Wire up the JavaScript features](#phase-7--wire-up-the-javascript-features)
11. [Phase 8 – Install, test, fix](#phase-8--install-test-fix)
12. [Phase 9 – Go live and update later](#phase-9--go-live-and-update-later)
13. [Appendix A – Full XML skeleton](#appendix-a--full-xml-skeleton-validated)
14. [Appendix B – Every page of the project and where it goes](#appendix-b--every-page-of-the-project-and-where-it-goes)
15. [Appendix C – Blogger tag cheat-sheet](#appendix-c--blogger-tag-cheat-sheet)
16. [Appendix D – Glossary](#appendix-d--glossary)
17. [Honest limits of this guide](#honest-limits-of-this-guide)

---

## The plan in one picture

A Blogger theme is **one XML file**. It does not contain your CSS or JS in this setup; it only **points** to them. When a visitor opens your blog, their browser collects the pieces from three places and assembles the page.

```mermaid
flowchart LR
    subgraph SRC["Your project folder - viral-site-v8.zip"]
        A1["assets/css - 40 files"]
        A2["assets/js - 27 files"]
        A3["assets/images/hero/home-globe.jpg"]
        A4["HTML pages - header, hero, post template, footer"]
    end

    subgraph GH["GitHub - PUBLIC repository"]
        G1["CSS files"]
        G2["JS files"]
    end

    CDN["jsDelivr CDN - sends GitHub files with the correct file type"]

    subgraph BL["Blogger / Blogspot"]
        B1["theme.xml - layout plus Blogger tags"]
        B2["Images - uploaded inside a post"]
        B3["Pages - About, Contact, Authors"]
        B4["Posts and Labels - your real content"]
    end

    V["Visitor's browser"]

    A1 --> G1
    A2 --> G2
    A3 --> B2
    A4 --> B1
    G1 --> CDN
    G2 --> CDN
    CDN -- "link and script tags inside theme.xml" --> V
    B1 --> V
    B2 --> V
    B3 --> V
    B4 --> V
```

### Where every kind of file lives

| What | Where it is hosted | How the theme reaches it |
|---|---|---|
| `style.css`, `icons.css`, merged page CSS | GitHub repo → jsDelivr | `<link href='https://cdn.jsdelivr.net/gh/USER/REPO@v1.0.0/...'/>` in `<head>` |
| All `.js` files | GitHub repo → jsDelivr | `<script src='https://cdn.jsdelivr.net/gh/...'>` |
| `home-globe.jpg` and every picture | Blogspot (uploaded in a post) | A `blogger.googleusercontent.com/...` address typed into the CSS / HTML |
| Page layout (header, footer, post layout) | Inside `theme.xml` | Pasted in Blogger → Theme → Edit HTML |
| About / Contact / Authors | Blogger **Pages** | Created in Blogger, content pasted |
| Articles | Blogger **Posts** + **Labels** | Written in Blogger's editor |
| `authors.json`, `search-index.json` | **Not needed** (see "What I found in your project") | Replaced by Blogger's own post feed |

> **Why can't CSS/JS live on Blogspot too?** Blogger only lets you upload **pictures** (inside posts) and create **HTML pages**. It has no place to store a `.css`, `.js` or `.json` file. That is exactly why GitHub is used for CSS and JS, and why the two `.json` data files are not needed (see below).

### Why jsDelivr and not `raw.githubusercontent.com`?

| Option | Works for CSS/JS on a website? | Notes |
|---|---|---|
| `raw.githubusercontent.com/...` | **No** | GitHub sends these files as plain text with a "do not guess the type" rule, so browsers refuse to run them as CSS/JS. |
| **jsDelivr** `cdn.jsdelivr.net/gh/USER/REPO@TAG/...` | **Yes – recommended** | Free CDN built for this. Pin a **version tag** so a file never changes by surprise. |
| GitHub Pages `USER.github.io/REPO/...` | Yes (backup option) | Needs "Pages" switched on. No version pinning; updates in a minute or two. |

---

## What I found in your project

**Good news**

| Finding | Why it matters |
|---|---|
| `icons.css` (85 KB) is a **self-contained icon set** (icons are embedded inside the file, class names `fas` / `far` / `fab` + `fa-*`). | You do **not** need Font Awesome from a CDN. Host `icons.css` on GitHub like any other CSS. *(The README inside your zip, Part B, told you to use a Font Awesome CDN link instead. This guide supersedes that: use your own `icons.css`.)* |
| All 38 HTML pages are **already valid XML** (tested). | You can copy HTML blocks into the Blogger XML without fixing unclosed tags. |
| The 38 page-CSS files only use hashed class names like `.s-224b51`, except `mail.css` (scoped to `.mail-*`). | They can be **merged into one file** safely (Phase 3 does this: the 38 page-level CSS files become a single **23 KB** file). |
| `authors.json` is **not read by any script** (searched all JS). | You do not have to host it. |

**Things that will NOT work as-is on Blogger (and the fix)**

| # | Problem found | Fix | Where in this guide |
|---|---|---|---|
| 1 | `style.css` loads the home hero picture with a **relative path** `url('../../images/hero/home-globe.jpg')`. On GitHub that path leads nowhere (the picture is on Blogspot). | Replace with the **absolute Blogspot image address** | Phase 3, Patch A |
| 2 | Search (`header-search.js`) downloads `assets/data/search-index.json`, a **fixed list of sample articles**. | Switch it to Blogger's built-in post feed | Phase 3, Patch B |
| 3 | The contact form (`contact.js`) posts to `/api/contact`, which **does not exist** on Blogger. Worse, the code shows *"Your message has been sent"* even when sending fails. | Connect a form service (Formspree) and show honest messages | Phase 3, Patch C |
| 4 | Comments (`comments.js`, `post-template.js`) are a **demo** that saves to the visitor's own browser. Nobody else would ever see a comment. | Use Blogger's real comments; do not load those two scripts | Phase 5 / Phase 7 |
| 5 | The **Follow** button is also browser-only (demo). | Keep as visual only, or link it to the author's social profile | Phase 7 |
| 6 | Ads (`ads-config.js`, `ad-slots.js`) are for normal websites. | Use Blogger ad **sections** (your file `blogger/ad-slots-blogger.xml.txt`) | Phase 5 |
| 7 | The newsletter popup only starts when `<body data-page="home">`. | `theme.xml` sets that attribute automatically on the home page | Phase 5 |
| 8 | Pages link to folders such as `../news/index.html`. Blogger has no such folders. | Use `/search/label/News` and `/p/about.html` style addresses | Phase 5 / Appendix B |
| 9 | The 11 articles, 12 author pages etc. are **sample content**. | Re-create the real content in Blogger | Phase 6 |

---

## Master workflow (all phases)

```mermaid
flowchart TD
    S(["START"]) --> P1["PHASE 1 - Accounts and tools<br/>Google/Blogger, GitHub, VS Code"]
    P1 --> P2["PHASE 2 - Upload images to Blogspot<br/>Copy the picture addresses"]
    P2 --> P3["PHASE 3 - Prepare files<br/>3 code patches plus run the CSS merge script"]
    P3 --> P4["PHASE 4 - GitHub<br/>Public repo, upload css and js, create tag v1.0.0"]
    P4 --> T1{"Do the jsDelivr links<br/>open in the browser?"}
    T1 -- "No" --> F1["Fix: repo must be Public, tag spelled exactly,<br/>wait 1-2 minutes"]
    F1 --> T1
    T1 -- "Yes" --> P5["PHASE 5 - Build theme.xml<br/>head, skin, body, widgets, scripts"]
    P5 --> V1{"XML well-formed?<br/>Does Blogger Save accept it?"}
    V1 -- "No" --> F2["Fix: read the error message,<br/>see Phase 8 error table"]
    F2 --> V1
    V1 -- "Yes" --> P6["PHASE 6 - Create Pages and Labels<br/>About, Contact, Team, Authors, News..."]
    P6 --> P7["PHASE 7 - JavaScript wiring<br/>Mailchimp, contact form, ads"]
    P7 --> P8["PHASE 8 - Test on the TEST blog<br/>Home, label, post, page, search, phone"]
    P8 --> V2{"All checklist<br/>items pass?"}
    V2 -- "No" --> F3["Fix and re-test"]
    F3 --> P8
    V2 -- "Yes" --> P9["PHASE 9 - Go live<br/>Backup real blog, upload theme.xml, custom domain"]
    P9 --> U["LATER: update CSS/JS<br/>new tag, change version in theme.xml"]
    U --> E(["DONE"])
```

| Phase | What you do | Output | Time (beginner pace, approx.) |
|---|---|---|---|
| 1 | Create accounts, install editor | Ready tools | 20 min |
| 2 | Upload images to Blogger | Blogspot image addresses | 10 min |
| 3 | Edit 3 files, run 1 script | Clean `css/` and `js/` folders | 30 min |
| 4 | Create public repo, upload, tag | Working jsDelivr links | 30 min |
| 5 | Assemble `theme.xml` | One XML file | 2–4 hours |
| 6 | Create pages and labels | Menu links that work | 1 hour |
| 7 | Mailchimp, contact form, ads | Working features | 30–60 min |
| 8 | Install + test + fix | Passing checklist | 1 hour |
| 9 | Move to live blog | Live site | 30 min |

> **Golden rule:** work on a **new, empty test blog** first. Only the final step touches your real blog.

---

## Phase 1 – Accounts and tools

- [ ] **Google account** and a **new Blogger test blog**: go to blogger.com → *Create blog* → title `viralson-test`.
- [ ] **GitHub account**: github.com → *Sign up* (free).
- [ ] **VS Code** (free code editor): code.visualstudio.com. *(Notepad++ also works. Do **not** use Word or Google Docs: they change the quote characters and break code.)*
- [ ] **Python 3** (only for the one merge script in Phase 3): python.org → *Downloads*. Tick **"Add Python to PATH"** during install.
- [ ] Unzip `viral-site-v8.zip` into a folder, e.g. `C:\viralson` (or `~/viralson`). **Keep the original zip untouched as your backup.**
- [ ] **Backup the test blog's theme**: Blogger → *Theme* → the **▼** next to *Customize* → *Backup / Restore* → *Download*. Save the file.

---

## Phase 2 – Put the images on Blogspot

Blogger stores pictures that you insert into a **post** or **page**. We use one hidden holder post for the theme's own pictures.

### Step 2.1 – Upload `home-globe.jpg`

1. Blogger → **Posts → New post**.
2. Title it `Theme assets - do not delete`.
3. Click the **picture icon** → **Upload from computer** → choose `assets/images/hero/home-globe.jpg` from your project.
4. Switch the editor to **HTML view** (the `<>` button). You will see something like:

   ```html
   <a href="https://blogger.googleusercontent.com/img/.../s1600/home-globe.jpg"><img src="https://blogger.googleusercontent.com/img/.../s320/home-globe.jpg" /></a>
   ```
5. **Copy the address inside `href="..."`** (the one with the big size such as `/s1600/`). If only a small one is shown, change `/s320/` to `/s1600/` in the address.
6. Paste it into a notepad file called `my-urls.txt`:

   ```
   HERO_URL = https://blogger.googleusercontent.com/img/.../s1600/home-globe.jpg
   ```
7. **Save as Draft** (do **not** publish, do **not** delete). Deleting the holder post can make its pictures disappear; if you ever delete it, test the address again.

### Step 2.2 – Pictures for the rest of the site

| Picture type | What to do |
|---|---|
| **Article pictures** | Upload them in the post editor as you write. The theme reads `data:post.thumbnailUrl`. |
| **Author photos** | Upload once in the holder post (or in each author's Page) and paste the address in that author's Page HTML. |
| **Slides on About / Community / Contact / Terms / Team** | Your project uses Unsplash links for these. They work as sample images. For a real site, upload your own and replace the `src="..."` addresses. |

> ✅ **Checkpoint:** paste `HERO_URL` into a browser tab. You must see the globe picture.

---

## Phase 3 – Prepare the CSS and JS files

All changes below are made **in your project folder, before** uploading to GitHub. Use VS Code: **Ctrl + H** = Find and Replace.

### Patch A – Fix the hero picture address (1 change)

File: `assets/css/common/style.css` (around line 4347).

| Find (exact) | Replace with |
|---|---|
| `url('../../images/hero/home-globe.jpg')` | `url('PASTE_YOUR_HERO_URL_HERE')` |

Keep the quotes. Example result: `url('https://blogger.googleusercontent.com/img/.../s1600/home-globe.jpg')`.

### Patch B – Make search use your Blogger posts (2 changes)

File: `assets/js/common/header-search.js`.

**B-1.** Find this block (inside `fetchSearchIndex`, around lines 73-78):

```js
            window.__SITE_ROOT = document.documentElement.getAttribute('data-root') || '';
            const res = await fetch(window.__SITE_ROOT + 'assets/data/search-index.json');
            if (res.ok) {
                searchData = await res.json();
                dataFetched = true;
            }
```

Replace it with:

```js
            window.__SITE_ROOT = document.documentElement.getAttribute('data-root') || '/';
            const res = await fetch('/feeds/posts/summary?alt=json&max-results=150');
            if (res.ok) {
                const data = await res.json();
                searchData = ((data.feed && data.feed.entry) || []).map(function (e) {
                    const link = (e.link || []).filter(function (l) { return l.rel === 'alternate'; })[0];
                    const cats = (e.category || []).map(function (c) { return c.term; });
                    return {
                        title: e.title.$t,
                        url: link ? link.href : '#',
                        category: cats[0] || 'Article',
                        excerpt: ((e.summary && e.summary.$t) || '').slice(0, 160),
                        tags: cats,
                        date: ((e.published && e.published.$t) || '').slice(0, 10)
                    };
                });
                dataFetched = true;
            }
```

**B-2.** Find (inside the results template, around line 174):

```
href="${window.__SITE_ROOT + item.url.replace(/^\//, '') + (item.url.endsWith('/') ? 'index.html' : '')}"
```

Replace with:

```
href="${item.url}"
```

*How it works:* Blogger publishes every blog's posts at `/feeds/posts/summary`. The search box now searches your **real** titles, labels and snippets (the latest 150 posts).

### Patch C – Make the contact form honest and real (1 block)

1. Go to **formspree.io**, create a free account and a form that forwards to your email. Copy the form address, which looks like `https://formspree.io/f/abcdwxyz`. *(Free-plan limits can change; check their pricing page. Blogger's built-in **Contact form** gadget is an alternative, but it will not look like your design.)*
2. Open `assets/js/pages/contact.js`. Select everything from the line `try {` (about line 67) down to **the line just before** `} finally {` (about line 85) and replace it with this (put your own Formspree address in):

```js
            try {
                const response = await fetch('https://formspree.io/f/YOUR_FORM_ID', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' },
                    body: JSON.stringify({ name, email, phone, subject, message })
                });
                if (response.ok) {
                    showStatus('success', 'Thank you, ' + name + '! Your message has been sent. We\'ll respond within 24 hours.');
                    contactForm.reset();
                } else {
                    showStatus('error', 'Sorry, your message could not be sent. Please try again.');
                }
            } catch (err) {
                showStatus('error', 'Network problem - your message was not sent. Please try again.');
```

Leave the `} finally {` line and everything after it as it is.

### Patch D – Connect Mailchimp (optional now, can be done later)

File: `assets/js/common/mailchimp.js`. Replace `PASTE_YOUR_MAILCHIMP_FORM_ACTION_URL_HERE` with your Mailchimp **form action address** (steps C-1 to C-3 in the README inside your zip). Because the repo is **public**, only ever put the form address there. **Never put a Mailchimp API key anywhere.** (The form address is public in any website's page source anyway.)

### Step 3.5 – Merge the 38 page-CSS files into one

On Blogger every page uses the same theme, so loading 38 small files is wasteful. This small script merges them. Save it as **`tools/make-bundles.py`** (the folder `tools` is next to `assets`):

```python
"""
make-bundles.py  -  joins all the small page CSS files into ONE file for Blogger.

Run it from the project folder (the one that contains the "assets" folder):
    python make-bundles.py          (Windows)   or   python3 tools/make-bundles.py
Result:  assets/css/blogger/pages-all.css
"""
import glob, os, sys

ROOT = os.path.abspath(os.path.join(os.path.dirname(__file__), ".."))
if not os.path.isdir(os.path.join(ROOT, "assets")):
    ROOT = os.getcwd()
src = os.path.join(ROOT, "assets", "css", "pages")
out_dir = os.path.join(ROOT, "assets", "css", "blogger")
os.makedirs(out_dir, exist_ok=True)

files = sorted(glob.glob(os.path.join(src, "**", "*.css"), recursive=True))
seen, out = set(), []
for f in files:
    for line in open(f, encoding="utf-8").read().splitlines():
        one_line_rule = line.strip().endswith("}") and line.count("{") == line.count("}") == 1
        if line.strip().startswith("/*") and "Styles that belong only" in line:
            continue                      # drop the per-page comment line
        if one_line_rule:
            if line in seen:              # identical rule already added -> skip
                continue
            seen.add(line)
        out.append(line)

css = "/* Viral Son - all page styles merged for Blogger */\n" + "\n".join(out) + "\n"
if css.count("{") != css.count("}"):
    sys.exit("ERROR: brace count does not match - check the source CSS files")
target = os.path.join(out_dir, "pages-all.css")
open(target, "w", encoding="utf-8").write(css)
print(f"OK: merged {len(files)} files -> {target} ({len(css)//1024} KB)")
```

Run it:

- **Windows:** open the project folder, click the address bar, type `cmd`, Enter, then `python tools\make-bundles.py`
- **Mac/Linux:** `python3 tools/make-bundles.py`

Expected message: `OK: merged 38 files -> .../assets/css/blogger/pages-all.css (23 KB)` (tested on your files).

> ✅ **Checkpoint**
> - [ ] `style.css` no longer contains `../../images/hero/home-globe.jpg`
> - [ ] `header-search.js` mentions `/feeds/posts/summary`
> - [ ] `contact.js` mentions your Formspree address
> - [ ] The file `assets/css/blogger/pages-all.css` exists

---

## Phase 4 – Publish CSS and JS on GitHub

### Step 4.1 – Create the repository

1. github.com → **+** (top right) → **New repository**.
2. **Repository name:** `viralson-assets` (any name; no spaces).
3. Choose **Public**. *(jsDelivr can only serve public repositories. Everything inside will be visible to anyone, so never store passwords or API keys in it.)*
4. Tick **Add a README file** → **Create repository**.

### Step 4.2 – Upload only what Blogger needs

Upload these folders, **keeping the same folder names**:

```
viralson-assets/                     <- your repo
└── assets/
    ├── css/
    │   ├── common/   (style.css, icons.css)
    │   └── blogger/  (pages-all.css)      <- made by the script
    └── js/
        ├── common/   (all 19 files)
        └── pages/    (contact.js, mail.js, sports.js, terms.js, download/ ...)
```

1. In the repo click **Add file → Upload files**.
2. Open your project's `assets` folder on your computer and **drag the `css` and `js` folders** into the browser window.
3. Wait until all files are listed (about 30 files, or about 70 if you also keep the original page-CSS folder; GitHub's browser upload accepts up to 100 files at a time. If you ever exceed it, upload in two batches).
4. Scroll down → **Commit changes**.

**Do not upload:** the HTML pages, `assets/images` (they are on Blogspot), `assets/data` (not needed). The page-CSS originals in `css/pages/` can stay or go; only `pages-all.css` is used.

### Step 4.3 – Create a version tag (important)

A **tag** freezes a version, so the file your blog loads can never change by accident.

1. Repo → **Releases** (right column) → **Create a new release**.
2. **Choose a tag** → type `v1.0.0` → **Create new tag**.
3. Title: `v1.0.0` → **Publish release**.

### Step 4.4 – Test your links

Replace `YOUR_USER` and `YOUR_REPO` and open these in a browser. You must see **text** (CSS or JS code), not an error:

```
https://cdn.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@v1.0.0/assets/css/common/style.css
https://cdn.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@v1.0.0/assets/css/common/icons.css
https://cdn.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@v1.0.0/assets/css/blogger/pages-all.css
https://cdn.jsdelivr.net/gh/YOUR_USER/YOUR_REPO@v1.0.0/assets/js/common/theme-init.js
```

**URL pattern to remember:**

```
https://cdn.jsdelivr.net/gh/ GITHUB_USER / REPO @ TAG / path/inside/repo
```

| If you see… | Cause | Fix |
|---|---|---|
| `Couldn't find the requested file` / 404 | Repo is private, tag misspelled, or path wrong (`assets/css/...`) | Check *Settings → Danger zone* shows **Public**; tag exactly `v1.0.0`; folder names |
| Works with `@main` but not `@v1.0.0` | Release/tag not created | Redo Step 4.3 |
| Old content after an edit | CDN caching | Use a **new tag** (Phase 9), never reuse a tag |

> ✅ **Checkpoint:** all 4 links show code. Write your `GITHUB_USER`, `GITHUB_REPO` and `TAG` in `my-urls.txt`.

---

## Phase 5 – Build the XML theme (the core)

### Overview A - How the XML file is organised

```mermaid
flowchart TD
    ROOT["html root element<br/>xmlns x4, b:css, b:layoutsVersion, b:responsive,<br/>expr:dir, expr:lang, data-root"]
    ROOT --> HEAD["head"]
    ROOT --> BODY["body<br/>expr:class and expr:data-page"]

    HEAD --> H1["meta viewport"]
    HEAD --> H2["title = data:blog.pageTitle"]
    HEAD --> H3["b:include all-head-content - REQUIRED"]
    HEAD --> H4["link x3 - icons.css, style.css, pages-all.css - from jsDelivr"]
    HEAD --> H5["script - theme-init.js"]
    HEAD --> H6["b:skin with CDATA - REQUIRED, one only"]

    BODY --> B1["Static HTML: page loader, header, search modal"]
    BODY --> B2["b:if home: hero + ad slot ad-home-1"]
    BODY --> M["main"]
    BODY --> B3["b:if home: newsletter band"]
    BODY --> B4["Static HTML: footer + newsletter popup"]
    BODY --> B5["Scripts at the end - b:with + b:if per page type"]

    M --> S1["b:section id main"]
    S1 --> W1["b:widget Blog1 type Blog"]
    W1 --> I1["b:includable id main"]
    I1 --> BR1["b:if item: POST page"]
    I1 --> BR2["b:elseif static_page: Blogger PAGE"]
    I1 --> BR3["b:elseif error_page: 404"]
    I1 --> BR4["b:elseif searchLabel: CATEGORY page"]
    I1 --> BR5["b:elseif searchQuery: SEARCH results"]
    I1 --> BR6["b:else: HOME list"]
    M --> S2["b:section ad-post-1, ad-page-1"]
    M --> S3["b:section id sidebar"]
    S3 --> W2["b:widget PopularPosts1"]
    S3 --> W3["b:widget Label1"]
```

**Same thing as a text tree** (in case your viewer does not draw diagrams):

```
theme.xml
├─ <?xml ...?> and <!DOCTYPE html>
└─ <html  b:css  b:layoutsVersion  b:responsive  expr:dir  expr:lang  data-root  xmlns x4>
   ├─ <head>
   │   ├─ <meta name=viewport>
   │   ├─ <title><data:blog.pageTitle/></title>
   │   ├─ <b:include data='blog' name='all-head-content'/>      REQUIRED
   │   ├─ <link rel=stylesheet> x3                              -> GitHub / jsDelivr
   │   ├─ <script src=theme-init.js>                            -> GitHub / jsDelivr
   │   └─ <b:skin><![CDATA[ small CSS ]]></b:skin>              REQUIRED (only one)
   └─ <body expr:class expr:data-page>
       ├─ page loader, <header>, search modal                   (static HTML)
       ├─ <b:if home> hero + <b:section ad-home-1> </b:if>
       ├─ <main>
       │   ├─ <b:section id=main>
       │   │   └─ <b:widget Blog1 type=Blog>
       │   │       └─ <b:includable id=main>
       │   │           └─ <b:if> item / <b:elseif> static_page / error_page /
       │   │              searchLabel / searchQuery / <b:else> home </b:if>
       │   ├─ <b:section ad-post-1>  <b:section ad-page-1>
       │   └─ <b:section id=sidebar>  PopularPosts1, Label1
       ├─ <b:if home> newsletter band </b:if>
       ├─ <footer> + newsletter popup                           (static HTML)
       └─ <b:with js=...> <script> x N </script> </b:with>      -> GitHub / jsDelivr
```

### Overview B - Property insertion map (what goes where)

Each row matches a `[P#]` marker in the skeleton in [Appendix A](#appendix-a--full-xml-skeleton-validated).

| Marker | XML property | Where | What you insert | Value in this project | Source in your project |
|---|---|---|---|---|---|
| top | `<?xml ...?>` + `<!DOCTYPE html>` | Lines 1–2 | Fixed text | Copy exactly | – |
| top | `<html>` + `xmlns` ×4 | Line 3 | Blogger's four namespaces | Copy exactly | – |
| top | `b:css='false'` | `<html>` | Switch off Blogger's default CSS so `style.css` controls everything | `false` | – |
| top | `b:layoutsVersion='3'`, `b:defaultwidgetversion='2'`, `b:responsive='true'` | `<html>` | Modern layout engine, mobile-friendly | as shown | – |
| top | `expr:dir`, `expr:lang` | `<html>` | Language direction and code (calculated) | `data:blog.languageDirection`, `data:blog.locale` | – |
| top | `data-root='/'` | `<html>` | Tells the scripts the site root is `/` | `/` | original `<html data-root="../">` |
| P1 | `<meta name='viewport'>` | `<head>` | Phone scaling | as shown | `<head>` of any page |
| P2 | `<title>` | `<head>` | Tab title | `<data:blog.pageTitle/>` | replaces "Post Title Goes Here \| Viral Son" |
| P3 | `b:include all-head-content` | `<head>` | Blogger's own hidden head code | **never delete** | – |
| P4 | `<link rel='stylesheet'>` ×3 | `<head>` | CSS from GitHub | icons → style → pages-all (this order) | `<link>` lines of any page |
| P5 | `<script src>` | `<head>` | `theme-init.js` (day/night theme, runs before paint) | jsDelivr URL | `<script src="…theme-init.js">` |
| P6 | `<b:skin><![CDATA[…]]></b:skin>` | `<head>` | The **only** CSS inside the XML: ad-slot styles | from `blogger/ad-slots-blogger.xml.txt` part 1 | that file |
| P7 | `expr:class`, `expr:data-page` | `<body>` | `post-detail-page` on posts; `home` on the home page | calculated | original `<body class="post-detail-page">`, `<body data-page="home">` |
| P8 | static HTML | `<body>` start | Loader, `<header>`, search modal | pasted, links fixed | `post-template/index.html` |
| P9 | `<b:if>` + hero | after header | Home-only hero | pasted | `index.html` `<section class="hero…">` |
| P10 | `b:section` + `b:widget` + `b:includable` + `b:if / b:elseif / b:else / b:loop` | `<main>` | The posts engine, one branch per page type | see Step 5.5 | `post-template`, `news`, `index` |
| P11 | `b:section` ad slots | `<main>` | `ad-home-1`, `ad-post-1`, `ad-page-1` (+ category ones) | as in snippet | `blogger/ad-slots-blogger.xml.txt` |
| P12 | `b:widget` PopularPosts / Label | sidebar | Replaces the hard-coded sidebar article lists | click-added in Layout | `<aside class="news-sidebar">` |
| P13 | `<b:if>` + band | before footer | Home-only newsletter band | pasted | `index.html` `mailchimp-band` |
| P14 | `<footer>` + popup | end of body | Footer and newsletter popup HTML | pasted, links fixed | `<footer>` and "Sitewide Newsletter Popup Modal" |
| P15 | `b:with` + `<script expr:src>` | before `</body>` | All JS from GitHub, per page type | see Step 7.1 | script list of each page |

### Overview C - Build order (follow this exactly)

```mermaid
flowchart LR
    A["1 Create theme.xml<br/>paste Appendix A"] --> B["2 Search and replace<br/>GITHUB_USER, GITHUB_REPO, v1.0.0"]
    B --> C["3 Paste header, loader,<br/>search modal [P8]"]
    C --> D["4 Fix menu links"]
    D --> E["5 Paste home hero [P9]<br/>and newsletter band [P13]"]
    E --> F["6 Fill the 6 branches<br/>in the includable [P10]"]
    F --> G["7 Paste footer<br/>and popup [P14]"]
    G --> H["8 Add ad sections [P11]"]
    H --> I["9 Check well-formed"]
    I --> J["10 Save in Blogger"]
```

### Step-by-step (Steps 5.1 to 5.9)

#### Step 5.1 – Create the working file

1. In VS Code: **File → New File → Save as** `theme.xml` in a folder `blogger-theme/`.
2. Copy the whole skeleton from [Appendix A](#appendix-a--full-xml-skeleton-validated) into it. It is a **validated, well-formed** starting point with `[P1]…[P15]` markers.
3. **Ctrl + H** (find and replace) three times, *Replace All*:

| Find | Replace with |
|---|---|
| `GITHUB_USER` | your GitHub user name |
| `GITHUB_REPO` | your repo name |
| `@v1.0.0` | your tag (unchanged if you used `v1.0.0`) |

#### Step 5.2 – Header, loader and search modal `[P8]`

Open `post-template/index.html` and copy these blocks into the matching comment spots:

| Block | Starts at | Ends at | Paste at |
|---|---|---|---|
| Page loader | `<div class="page-loader" id="pageLoader">` (~line 22) | its closing `</div>` (~line 33) | marker 8a |
| Header | `<header>` (~line 36) | `</header>` | replaces the simple `<header>` in the skeleton |
| Search modal | `<div … class="search-modal-backdrop" id="searchModal">` | its closing `</div>` | right after `</header>` |

**Do not copy** the `<script …>` lines that sit between them. All scripts are loaded at the end by the skeleton.

#### Step 5.3 – Fix the links

XML cannot use `../news/index.html`. Replace menu and footer links like this (either quote style is fine):

| Original | Replace with |
|---|---|
| `../index.html` (Home) | `/` |
| `../news/index.html` | `/search/label/News` |
| `../entertainment/index.html` | `/search/label/Entertainment` |
| `../technology/index.html` | `/search/label/Technology` |
| `../sports/index.html` | `/search/label/Sports` |
| `../lifestyle/index.html` | `/search/label/Lifestyle` |
| `../community/index.html` | `/p/community.html` |
| `../about/index.html` | `/p/about.html` |
| `../contact/index.html` | `/p/contact.html` |
| `../author/index.html` | `/p/team.html` |
| `../terms/index.html` | `/p/terms.html` |
| `../mail/index.html…` | `/p/mail.html` |
| `../author/alex-morgan/index.html` | `/p/alex-morgan.html` |

> The page names after `/p/` must match the **URL** you choose when creating each Page in Phase 6.

#### Step 5.4 – Home hero and newsletter band `[P9]`, `[P13]`

From `index.html` copy:

- the `<section class="hero …">` block that starts right after `<main>` (~line 109) → into `[P9]`. Its 5 category slides already link to categories: change their `href` the same way as Step 5.3.
- `<section class="mailchimp-band" id="newsletter">` (~line 388) → into `[P13]`.

#### Step 5.5 – The posts engine `[P10]` (the heart of the theme)

All page types are produced by **one widget**. Blogger runs it for every URL and the `<b:if>` branches decide what to show.

```mermaid
flowchart TD
    V["Visitor opens a URL"] --> W["Blog1 widget runs - includable main"]
    W --> Q1{"pageType is item?"}
    Q1 -- "yes" --> R1["BRANCH 1 - single POST<br/>like post-template/index.html<br/>example: /2026/12/my-article.html"]
    Q1 -- "no" --> Q2{"pageType is static_page?"}
    Q2 -- "yes" --> R2["BRANCH 2 - Blogger PAGE<br/>shows the pasted HTML as is<br/>example: /p/about.html"]
    Q2 -- "no" --> Q3{"pageType is error_page?"}
    Q3 -- "yes" --> R3["BRANCH 3 - 404 message"]
    Q3 -- "no" --> Q4{"searchLabel exists?"}
    Q4 -- "yes" --> R4["BRANCH 4 - CATEGORY list<br/>like news/index.html<br/>example: /search/label/News"]
    Q4 -- "no" --> Q5{"searchQuery exists?"}
    Q5 -- "yes" --> R5["BRANCH 5 - Blogger search results"]
    Q5 -- "no" --> R6["BRANCH 6 - HOME list<br/>latest posts as cards"]
    R1 --> PG["Paging links - not on item or page"]
    R4 --> PG
    R5 --> PG
    R6 --> PG
```

The skeleton already contains all six branches. What you still do is replace the **simplified HTML** in each branch with your real design markup. Use this table (it comes from the `BLOGGER:` notes inside `post-template/index.html`):

| In the template | Becomes (inside `<b:loop values='data:posts' var='post'>`) |
|---|---|
| `Post Title Goes Here` | `<data:post.title/>` |
| Sample paragraphs in `<div class="post-body">` | `<data:post.body/>` |
| `Month DD, YYYY` | `<data:post.date/>` |
| `Author Name` | `<data:post.author/>` |
| Category / `#Label` | `<b:loop values='data:post.labels' var='label'><a expr:href='data:label.url'><data:label.name/></a></b:loop>` |
| Hero `<img src="data:image/svg+xml…">` | `<img expr:src='data:post.thumbnailUrl'/>` wrapped in `<b:if cond='data:post.thumbnailUrl'>` |
| Breadcrumb | Home › first label › title (already in the skeleton) |
| Whole comments `<section class="comments-section">` | `<b:include data='post' name='comments'/>` |
| Card link `href="posts/xxx/index.html"` | `expr:href='data:post.url'` |
| Card picture `src="https://images.unsplash…"` | `expr:src='data:post.thumbnailUrl'` |
| Card excerpt text | `<data:post.snippet/>` |
| Card category pill | first label (see skeleton, branch 6) |

**Worked example – turning ONE card from `index.html` (line ~175) into a Blogger loop.**

Original (one sample card):

```html
<article class="post-card">
  <div class="post-image"><img alt="Artificial Intelligence" loading="lazy" src="https://images.unsplash.com/..."/></div>
  <div class="post-content">
    <span class="post-category tech">Technology</span>
    <h3 class="post-title"><a href="posts/future-of-ai/index.html">The Future of AI in Everyday Life</a></h3>
    <p class="post-excerpt">How artificial intelligence and agentic models are…</p>
    <div class="post-meta"><span>June 15, 2026</span><span>By <a class="byline-link" href="…">Alex Morgan</a></span></div>
  </div>
</article>
```

Becomes (the same classes, so `style.css` styles it identically):

```xml
<b:loop values='data:posts' var='post'>
  <article class='post-card'>
    <b:if cond='data:post.thumbnailUrl'>
      <div class='post-image'><img expr:alt='data:post.title' loading='lazy' expr:src='data:post.thumbnailUrl'/></div>
    </b:if>
    <div class='post-content'>
      <b:loop index='i' values='data:post.labels' var='label'>
        <b:if cond='data:i == 0'><span class='post-category'><data:label.name/></span></b:if>
      </b:loop>
      <h3 class='post-title'><a expr:href='data:post.url'><data:post.title/></a></h3>
      <p class='post-excerpt'><data:post.snippet/></p>
      <div class='post-meta'><span><data:post.date/></span><span>By <data:post.author/></span></div>
    </div>
  </article>
</b:loop>
```

**Rules used here (learn these 5 and you can read any Blogger XML):**

| Writing | Meaning |
|---|---|
| `<data:post.title/>` | Print this value as text |
| `expr:href='data:post.url'` | Set the attribute `href` to this **calculated** value (`expr:` = calculated) |
| `<b:if cond='…'>…</b:if>` | Show only if the condition is true |
| `<b:loop values='data:posts' var='post'>` | Repeat for every post; `index='i'` gives a counter `data:i` starting at 0 |
| `&lt;` instead of `<` inside `cond='…'` | In XML a `<` must be written `&lt;` (example: `data:i &lt; 5`) |

**Top-5 hero slider on category pages:** the slider markup (`<section class="hero-slider-section">` in `news/index.html`) is a list of slides. Put the slide markup inside `<b:loop index='i' values='data:posts' var='post'>` with `<b:if cond='data:i &lt; 5'>…</b:if>`, and use `data:post.url`, `data:post.title`, `data:post.thumbnailUrl` in each slide. `hero-slider.js` (already loaded) animates it.

**Post-page author box:** Blogger stores only the author *name*, not photo or bio. Start simple (**Option A**): paste the template's author box, show `<data:post.author/>`, and link it to `/p/team.html`. A per-author bio card would need extra work (labels such as `By Alex Morgan`, see Phase 6).

#### Step 5.6 – Sidebar widgets `[P12]`

The sample sidebar article lists were removed from your template on purpose. The skeleton puts a **sidebar section** (visible on post pages) with two ready widgets: **Popular Posts** and **Labels**. After saving, add more by clicking: Blogger → **Layout → Sidebar → Add a Gadget** (Search, Follow by Email, etc.).

#### Step 5.7 – Ad slots `[P11]`

The skeleton already contains `ad-home-1`, `ad-post-1`, `ad-page-1`. For the category slots (`ad-category-1/2`) and `ad-home-2`, copy the matching `<b:section>` lines from your file `blogger/ad-slots-blogger.xml.txt` into the spot named in its comment. Slots stay invisible until you add an AdSense or HTML gadget in **Layout**.

#### Step 5.8 – Footer and popup `[P14]`

From `post-template/index.html` copy `<footer>…</footer>` (~line 335) and the block starting `<!-- Sitewide Newsletter Popup Modal -->` (until just before the first `<script`). Fix links as in Step 5.3. The footer year is filled by `footer-year.js`.

#### Step 5.9 – XML check before you paste into Blogger

Blogger rejects anything that is not valid XML. Before pasting, check these **7 golden rules**:

1. Every tag is closed: `<br/>`, `<img … />`, `<input … />`, `<meta … />`.
2. A lone `&` must be `&amp;` (links with `?a=1&b=2` → `?a=1&amp;b=2`).
3. Inside `cond='…'`, write `&lt;` and `&gt;` for `<` and `>`.
4. **Never put two hyphens `--` inside an XML comment** `<!-- … -->` (for example `hero--globe` in a comment breaks the file; I hit this while validating this guide).
5. Only **one** `<b:skin>`; CSS inside `<![CDATA[ … ]]>`.
6. Any inline JavaScript goes inside `//<![CDATA[ … //]]>`.
7. Single quotes outside, double quotes inside: `expr:href='"/p/" + data:x'`.

Optional but excellent: paste your `theme.xml` into any online "XML validator" before Blogger. A well-formed file has **no** errors.

---

## Phase 6 – Create the Blogger Pages and Labels

### Step 6.1 - Labels (your categories)

Blogger's word for category is **Label**. Create posts with these labels (spelled exactly, same capital letters as the menu in Step 5.3):

`News` · `Entertainment` · `Technology` · `Sports` · `Lifestyle`

A label page opens at `/search/label/News`, which is what the menu uses.

### Step 6.2 - Pages (About, Contact, Team, Terms, Community, Mail, Authors)

Repeat for each page listed in [Appendix B](#appendix-b--every-page-of-the-project-and-where-it-goes):

1. Blogger → **Pages → New page**.
2. Title: e.g. `About`.
3. Switch to **HTML view** (`<>`).
4. In your project open `about/index.html`. Copy everything **inside** `<main>` … `</main>` (not the `<main>` tags themselves). Paste it into the page.
5. Fix the links as in Step 5.3.
6. Right panel → **Page settings → Permalink → Custom permalink** → type `about.html` (Blogger adds `/p/`, so the address becomes `/p/about.html`). → **Publish**.

*Why it works:* theme branch 2 prints `<data:post.body/>` as is, and all `s-xxxxxx` classes used by that content are inside `pages-all.css`.

### Step 6.3 - Authors

For each author, create a Page the same way (`/p/alex-morgan.html`, etc.), copying `<main>` content from `author/alex-morgan/index.html`. To list an author's articles automatically, give posts the labels `By Alex Morgan` / `Edited by Alex Morgan`, and link the "Posted" / "Edited" headings to:

```
/search/label/By%20Alex%20Morgan
/search/label/Edited%20by%20Alex%20Morgan
```

### Step 6.4 - Blogger settings to change

| Where | Setting | Value |
|---|---|---|
| Settings → Posts | Max posts shown on main page | 9 or 12 (matches your grid) |
| Settings → Comments | Who can comment | your choice (Blogger comments replace the demo) |
| Settings → Errors and redirects | Custom 404 | optional |

---

## Phase 7 – Wire up the JavaScript features

### Step 7.1 - Which scripts load where (already built into the skeleton, `[P15]`)

| Script | Home | Category | Post | Page |
|---|:--:|:--:|:--:|:--:|
| `theme-init.js` (in `<head>`) | ✔ | ✔ | ✔ | ✔ |
| `page-loader.js`, `header-search.js`, `footer-year.js`, `newsletter-popup.js`, `mailchimp.js`, `inline-actions.js`, `nav-more.js`, `follow-button.js` | ✔ | ✔ | ✔ | ✔ |
| `hero-slider.js` | ✔ | ✔ | – | ✔ |
| `theme-alert.js` | ✔ | – | – | – |
| `category-filter.js` | – | ✔ | – | – |
| `author-bio-toggle.js`, `media-widgets.js`, `notify-me.js` | – | – | ✔ | – |
| `author-card-switch.js` (Classic / Modern switch on author pages) | – | – | – | ✔ |
| `pages/contact.js` | – | – | – | Contact page only (see below) |
| `pages/mail.js` | – | – | – | Mail page only |
| `pages/terms.js` | – | – | – | Terms page only |
| `pages/sports.js` | – | Sports label only, if you use the tabs layout | – | – |
| `pages/download/music.js` and `pages/posts/midnight-dreams-track.js` | – | – | – | Music pages only |
| **NOT loaded:** `comments.js`, `pages/post-template.js` (demo comments), `ads-config.js`, `ad-slots.js` (website ads) | | | | |

To load a **page-specific script**, add it to the end-of-body block of the skeleton inside a condition, for example:

```xml
<b:if cond='data:blog.url contains "/p/contact"'>
  <script expr:src='"https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/js/pages/contact.js"'>/* */</script>
</b:if>
```

(Same pattern for `/p/mail` → `mail.js`, `/p/terms` → `terms.js`.)

> **Why `/* */` inside `<script>`?** An empty `<script …></script>` may be collapsed to `<script … />` by an XML processor, and browsers ignore a self-closed script tag. A comment inside keeps it a normal tag.

### Step 7.2 - Newsletter popup

`newsletter-popup.js` needs `<body data-page="home">`. The skeleton sets it with `expr:data-page` on the home page only. No code edit is needed. To test it quickly open your home page with `?newsletter=1` at the end (it ignores the 14-day memory).

### Step 7.3 - Mailchimp

Done in Patch D. Forms marked `data-mailchimp` (popup, footer, home band, sidebar) connect automatically once `mailchimp.js` is loaded and configured. Test with your own email.

### Step 7.4 - Contact form

Done in Patch C. Test: send a message and check the inbox you registered in Formspree.

### Step 7.5 - Comments

The post branch uses `<b:include data='post' name='comments'/>` (Blogger's own comments). If **Save** says this includable is missing, see the error table in Phase 8.

---

## Phase 8 – Install, test, fix

### Step 8.1 – Install on the TEST blog

**Option A – paste (easiest)**

1. Blogger → **Theme** → **▼ next to Customize** → **Edit HTML**.
2. Click inside the code box → **Ctrl + A** → **Delete**.
3. Open `theme.xml` → **Ctrl + A**, **Ctrl + C** → paste in Blogger.
4. Click the **Save** (disk) icon.

**Option B – upload:** **Theme → ▼ → Backup / Restore → Upload** and pick `theme.xml`.

### Step 8.2 – Add content for testing

Create **2–3 posts** with a label and a picture each, plus the Pages from Phase 6.

### Step 8.3 – Test checklist

- [ ] Home: hero shows the **globe picture** and the slider rotates
- [ ] Home: popup opens after ~10 s or at 50% scroll (or use `?newsletter=1`)
- [ ] Menu "More ▾" works on a wide screen; hamburger works on a phone
- [ ] Search icon (or `/`) opens the modal and finds your **real** posts
- [ ] Dark/light button works; theme follows day/night
- [ ] `/search/label/News` shows cards in the grid
- [ ] A post opens with title, author, date, labels, picture and **Blogger comments**
- [ ] `/p/about.html` and `/p/contact.html` look like the original
- [ ] Contact form: success arrives in your inbox; a wrong network shows an **error**, not "sent"
- [ ] Footer year is the current year
- [ ] Phone view looks right (open the blog on your phone)
- [ ] Browser console (**F12 → Console**) shows no red errors (look for 404s on `cdn.jsdelivr.net`)

### Step 8.4 – Error table

| Symptom / message | Cause | Fix |
|---|---|---|
| *"…not well formed… XML elements must be closed"* | A tag is not closed | Close it: `<br/>`, `<img … />`, `<input … />` |
| *"The entity name must immediately follow the '&'"* | Lone `&` | Write `&amp;` |
| *"Comment must not contain '--'"* / similar | `--` inside `<!-- -->` | Remove double hyphens from the comment text |
| *"Element type … must be followed by … attribute specifications"* / *"Open quote is expected"* | Broken quotes (often caused by Word or smart quotes) | Retype the quotes; use VS Code, not Word |
| *"…included widget 'comments'… not found"* or an error pointing at `name='comments'` | This theme's Blog widget has no `comments` includable | Replace that one line by Blogger's default comments block: open the backup from Step 1 in VS Code, search for `<b:includable id='comments'`, copy it **and** the includables it uses (`commentDeleteIcon`, `comment-form`…) into the `<b:widget id='Blog1'>`, just before `</b:widget>` |
| Page is **blank / unstyled** | CSS link wrong | Open the browser console; a red 404 on `cdn.jsdelivr.net` shows the wrong path/tag. Re-test Step 4.4 |
| Icons look like **empty squares** | `icons.css` not loaded | Check the first `<link>` in `<head>` |
| Hero picture missing | Patch A not done or wrong picture address | Open `HERO_URL` in a browser; redo Patch A and publish a new tag (Phase 9) |
| Newsletter popup never shows | `data-page` missing | In the page source, search `<body`; it must show `data-page="home"` on the home page. If your address ends with `?m=1`, the equality test fails; open the plain address |
| Search finds nothing | Blog has no posts yet / Patch B missing | Check `yourblog.blogspot.com/feeds/posts/summary?alt=json` opens in the browser |
| `<data:post.title/>` prints nothing | Used outside `<b:loop values='data:posts' var='post'>` | Move it inside the loop |
| A script does not run | Self-closed `<script/>` | Keep `/* */` inside the script tag |
| Everything fails after an edit | – | Restore the backup from Phase 1 (**Theme → ▼ → Backup / Restore → Upload**) and redo the last step |

---

## Phase 9 – Go live and update later

### Step 9.1 - Go live

1. **Backup the real blog's theme first** (Phase 1 steps, on the real blog).
2. Upload `theme.xml` to the real blog (Step 8.1).
3. Recreate Pages and Labels there (Phase 6). Use the same names and permalinks.
4. **Settings → Custom domain** if you own one (example `viralson.com`).
5. Re-run the checklist (Step 8.3) on the live address.

### Step 9.2 - Updating CSS/JS later (without breaking the live site)

```mermaid
flowchart LR
    A["Edit the file in your project"] --> B["Upload to GitHub - Commit changes"]
    B --> C["Create a NEW release<br/>tag v1.0.1"]
    C --> D["Open the new jsDelivr link<br/>to confirm it shows your change"]
    D --> E["In theme.xml replace<br/>@v1.0.0 with @v1.0.1<br/>Ctrl + H, Replace All"]
    E --> F["Paste theme.xml into Blogger<br/>and Save"]
    F --> G["Hard refresh the blog<br/>Ctrl + Shift + R"]
```

**Why a new tag each time?** A tag link is cached for a long time by design. Changing the version in `theme.xml` makes every visitor load the new file immediately and lets you roll back by switching to the old tag. (A link that points to a branch such as `@main` can show old content for hours.)

### Step 9.3 - What the browser does on each visit

```mermaid
sequenceDiagram
    participant V as Visitor browser
    participant B as Blogger server
    participant J as jsDelivr CDN
    participant G as Blogspot images

    V->>B: Request page, for example /search/label/News
    B-->>V: HTML built from theme.xml plus your posts
    V->>J: Ask for icons.css, style.css, pages-all.css
    J-->>V: CSS files from your GitHub repo, tag v1.0.0
    V->>J: Ask for theme-init.js and the page scripts
    J-->>V: JS files
    V->>G: Ask for the hero picture and post pictures
    G-->>V: Images
    V->>B: Search box asks /feeds/posts/summary
    B-->>V: List of your posts as JSON
```

---

## Appendix A – Full XML skeleton (validated)

This file was checked to be **well-formed XML** (one `b:skin`, 5 sections, 3 widgets, 1 includable, no `--` inside comments). Blogger-specific behaviour could not be tested without a Blogger account, which is why Phase 8 uses a test blog.

Paste it into `theme.xml`, then follow Phase 5.

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE html>
<html b:css='false' b:defaultwidgetversion='2' b:layoutsVersion='3' b:responsive='true'
      data-root='/' expr:dir='data:blog.languageDirection' expr:lang='data:blog.locale'
      xmlns='http://www.w3.org/1999/xhtml'
      xmlns:b='http://www.google.com/2005/gml/b'
      xmlns:data='http://www.google.com/2005/gml/data'
      xmlns:expr='http://www.google.com/2005/gml/expr'>

<head>
  <!-- [P1] viewport -->
  <meta content='width=device-width, initial-scale=1' name='viewport'/>
  <!-- [P2] browser tab title -->
  <title><data:blog.pageTitle/></title>
  <!-- [P3] REQUIRED by Blogger: adds SEO, feeds, canonical, charset. Never delete. -->
  <b:include data='blog' name='all-head-content'/>

  <!-- [P4] CSS from GitHub (through jsDelivr). Order matters: icons, main design, page styles -->
  <link href='https://cdn.jsdelivr.net' rel='preconnect' crossorigin='anonymous'/>
  <link href='https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/css/common/icons.css' rel='stylesheet'/>
  <link href='https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/css/common/style.css' rel='stylesheet'/>
  <link href='https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/css/blogger/pages-all.css' rel='stylesheet'/>

  <!-- [P5] theme-init.js must run in the head (it sets light/dark before the page paints) -->
  <script src='https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/js/common/theme-init.js'>/* */</script>

  <!-- [P6] REQUIRED by Blogger: exactly one b:skin. Keep it tiny - the design lives on GitHub. -->
  <b:skin><![CDATA[
  /* ad slots (from blogger/ad-slots-blogger.xml.txt, part 1) */
  .ad-slot { clear: both; max-width: 970px; margin: 2.25rem auto; padding: 0 1rem; text-align: center; }
  .ad-slot .widget { margin: 0; }
  .ad-slot .widget-content { display: flex; justify-content: center; }
  .ad-slot h3, .ad-slot .title { display: block; font-size: 0.66rem; letter-spacing: 0.12em; text-transform: uppercase; opacity: 0.7; margin: 0 0 0.45rem; font-weight: 400; }
  .ad-slot:empty { display: none; }
  /* Blogger's navbar iframe is not wanted */
  #navbar-iframe { display: none !important; }
  ]]></b:skin>
</head>

<!-- [P7] body: class for post pages + data-page="home" on the home page (newsletter popup needs it) -->
<body expr:class='data:blog.pageType == "item" ? "post-detail-page" : ""'
      expr:data-page='data:blog.url == data:blog.homepageUrl ? "home" : data:blog.pageType'>

  <!-- [P8] STATIC BLOCKS copied from post-template/index.html -->
  <!-- 8a. PASTE the <div class="page-loader" id="pageLoader"> ... </div> block here -->
  <!-- 8b. PASTE <header> ... </header> and the search modal <div id="searchModal"> ... </div> here -->
  <header>
    <div class='container header-container'>
      <a class='logo' expr:href='data:blog.homepageUrl'>
        <div class='logo-icon'>VS</div>
        <div class='logo-text'><data:blog.title/></div>
      </a>
      <nav class='nav-wrapper'>
        <ul class='nav-menu' id='navMenu'>
          <li><a class='nav-link' expr:href='data:blog.homepageUrl'>Home</a></li>
          <li><a class='nav-link' href='/search/label/News'>News</a></li>
          <li><a class='nav-link' href='/search/label/Entertainment'>Entertainment</a></li>
          <li><a class='nav-link' href='/search/label/Technology'>Technology</a></li>
          <li><a class='nav-link' href='/search/label/Sports'>Sports</a></li>
          <li><a class='nav-link' href='/search/label/Lifestyle'>Lifestyle</a></li>
          <li><a class='nav-link' href='/p/community.html'>Community</a></li>
          <li><a class='nav-link' href='/p/about.html'>About</a></li>
          <li><a class='nav-link' href='/p/contact.html'>Contact</a></li>
        </ul>
      </nav>
      <!-- keep the header-actions buttons (search, theme, mobile menu) exactly as in the template -->
    </div>
  </header>

  <!-- [P9] HOME ONLY: static hero (copy the first section inside main from index.html) -->
  <b:if cond='data:blog.url == data:blog.homepageUrl'>
    <section class='hero hero--globe'><div class='container'><!-- PASTE HOME HERO HERE --></div></section>
    <b:section class='ad-slot' id='ad-home-1' maxwidgets='1' showaddelement='yes'/>
  </b:if>

  <main>
    <!-- [P10] THE POSTS ENGINE: one Blog widget, one "main" includable, one branch per page type -->
    <b:section class='main' id='main' showaddelement='no'>
      <b:widget id='Blog1' locked='true' title='Blog Posts' type='Blog' version='2' visible='true'>
        <b:includable id='main' var='this'>

          <b:if cond='data:blog.pageType == "item"'>
            <!-- ===== BRANCH 1: a single POST (template: post-template/index.html) ===== -->
            <b:loop values='data:posts' var='post'>
              <section class='breadcrumb'>
                <div class='container'>
                  <ul class='breadcrumb-list'>
                    <li><a expr:href='data:blog.homepageUrl'>Home</a></li>
                    <b:if cond='data:post.labels'>
                      <b:loop index='i' values='data:post.labels' var='label'>
                        <b:if cond='data:i == 0'><li><a expr:href='data:label.url'><data:label.name/></a></li></b:if>
                      </b:loop>
                    </b:if>
                    <li><data:post.title/></li>
                  </ul>
                </div>
              </section>

              <b:if cond='data:post.thumbnailUrl'>
                <section class='post-hero'><div class='container'><figure class='post-hero-frame'>
                  <img alt='' expr:src='data:post.thumbnailUrl'/>
                </figure></div></section>
              </b:if>

              <section class='post-detail-section'>
                <div class='container'>
                  <article class='post-article'>
                    <header class='post-header'>
                      <h1><data:post.title/></h1>
                      <span><i class='far fa-user'></i> <data:post.author/></span>
                      <span><i class='far fa-calendar'></i> <data:post.date/></span>
                    </header>
                    <div class='post-body'><data:post.body/></div>
                    <div class='post-footer-tools'>
                      <b:loop values='data:post.labels' var='label'>
                        <a expr:href='data:label.url'>#<data:label.name/></a>
                      </b:loop>
                    </div>
                    <!-- ad slot 'post-1' is a separate section, see below the widget -->
                    <!-- PASTE the author box <section class="author-box..."> from the template here (Option A: static, links to /p/team.html) -->
                    <b:include data='post' name='comments'/>
                  </article>
                </div>
              </section>
            </b:loop>

          <b:elseif cond='data:blog.pageType == "static_page"'/>
            <!-- ===== BRANCH 2: a Blogger PAGE (About, Contact, Authors...): the page body IS the finished HTML ===== -->
            <b:loop values='data:posts' var='post'>
              <data:post.body/>
            </b:loop>

          <b:elseif cond='data:blog.pageType == "error_page"'/>
            <!-- ===== BRANCH 3: 404 ===== -->
            <section class='container'><h1>Page not found</h1><p><a expr:href='data:blog.homepageUrl'>Go to the home page</a></p></section>

          <b:elseif cond='data:blog.searchLabel'/>
            <!-- ===== BRANCH 4: CATEGORY page = a label (copy structure from news/index.html) ===== -->
            <section class='container'>
              <h1><data:blog.searchLabel/></h1>
              <div class='posts-grid'>
                <b:loop index='i' values='data:posts' var='post'>
                  <article class='post-card'>
                    <b:if cond='data:post.thumbnailUrl'>
                      <div class='post-image'><img expr:alt='data:post.title' loading='lazy' expr:src='data:post.thumbnailUrl'/></div>
                    </b:if>
                    <div class='post-content'>
                      <span class='post-category'><data:blog.searchLabel/></span>
                      <h3 class='post-title'><a expr:href='data:post.url'><data:post.title/></a></h3>
                      <p class='post-excerpt'><data:post.snippet/></p>
                      <div class='post-meta'><span><data:post.date/></span><span>By <data:post.author/></span></div>
                    </div>
                  </article>
                  <b:if cond='data:i == 0'>
                    <!-- ad slot 'category-1' goes here (see ad-slots-blogger.xml.txt part 3) -->
                  </b:if>
                </b:loop>
              </div>
            </section>

          <b:elseif cond='data:blog.searchQuery'/>
            <!-- ===== BRANCH 5: Blogger's own search results ===== -->
            <section class='container'>
              <h1>Results for "<data:blog.searchQuery/>"</h1>
              <b:loop values='data:posts' var='post'>
                <article class='post-card'><div class='post-content'>
                  <h3 class='post-title'><a expr:href='data:post.url'><data:post.title/></a></h3>
                  <p class='post-excerpt'><data:post.snippet/></p>
                </div></article>
              </b:loop>
            </section>

          <b:else/>
            <!-- ===== BRANCH 6: HOME list of latest posts (copy ONE card from index.html and loop it) ===== -->
            <section class='featured-posts' id='featured'>
              <div class='container'>
                <h2 class='section-title'>Latest Articles</h2>
                <div class='posts-grid'>
                  <b:loop values='data:posts' var='post'>
                    <article class='post-card'>
                      <b:if cond='data:post.thumbnailUrl'>
                        <div class='post-image'><img expr:alt='data:post.title' loading='lazy' expr:src='data:post.thumbnailUrl'/></div>
                      </b:if>
                      <div class='post-content'>
                        <b:if cond='data:post.labels'>
                          <b:loop index='i' values='data:post.labels' var='label'>
                            <b:if cond='data:i == 0'><span class='post-category'><data:label.name/></span></b:if>
                          </b:loop>
                        </b:if>
                        <h3 class='post-title'><a expr:href='data:post.url'><data:post.title/></a></h3>
                        <p class='post-excerpt'><data:post.snippet/></p>
                        <div class='post-meta'><span><data:post.date/></span><span>By <data:post.author/></span></div>
                      </div>
                    </article>
                  </b:loop>
                </div>
              </div>
            </section>
          </b:if>

          <!-- paging links (home, label, search) -->
          <b:if cond='data:blog.pageType != "item" and data:blog.pageType != "static_page"'>
            <div class='blog-pager'>
              <b:if cond='data:newerPageUrl'><a class='btn' expr:href='data:newerPageUrl'>&#8592; Newer</a></b:if>
              <b:if cond='data:olderPageUrl'><a class='btn' expr:href='data:olderPageUrl'>Older &#8594;</a></b:if>
            </div>
          </b:if>
        </b:includable>
      </b:widget>
    </b:section>

    <!-- [P11] AD SLOTS (empty until you add a gadget in Layout). Names match blogger/ad-slots-blogger.xml.txt -->
    <b:if cond='data:blog.pageType == "item"'>
      <b:section class='ad-slot' id='ad-post-1' maxwidgets='1' showaddelement='yes'/>
    </b:if>
    <b:if cond='data:blog.pageType == "static_page"'>
      <b:section class='ad-slot' id='ad-page-1' maxwidgets='1' showaddelement='yes'/>
    </b:if>

    <!-- [P12] SIDEBAR on post pages: widgets are added by clicking in Layout; two are pre-installed -->
    <b:if cond='data:blog.pageType == "item"'>
      <aside class='news-sidebar'>
        <b:section class='sidebar' id='sidebar' showaddelement='yes'>
          <b:widget id='PopularPosts1' locked='false' title='Popular Posts' type='PopularPosts' version='2' visible='true'/>
          <b:widget id='Label1' locked='false' title='Categories' type='Label' version='2' visible='true'/>
        </b:section>
      </aside>
    </b:if>
  </main>

  <!-- [P13] HOME ONLY newsletter band -->
  <b:if cond='data:blog.url == data:blog.homepageUrl'>
    <!-- PASTE <section class="mailchimp-band" id="newsletter"> ... </section> from index.html -->
  </b:if>

  <!-- [P14] FOOTER + newsletter popup HTML (copy from the template, then fix the links) -->
  <footer>
    <div class='container'>&#169; <span id='footerYear'></span> <data:blog.title/></div>
  </footer>
  <!-- PASTE the popup block that starts at "Sitewide Newsletter Popup Modal" here -->

  <!-- [P15] SCRIPTS (end of body). Same file order as the original pages. -->
  <b:with value='"https://cdn.jsdelivr.net/gh/GITHUB_USER/GITHUB_REPO@v1.0.0/assets/js/common/"' var='js'>
    <script expr:src='data:js + "page-loader.js"'>/* */</script>
    <script expr:src='data:js + "header-search.js"'>/* */</script>
    <b:if cond='data:blog.pageType == "item"'>
      <script expr:src='data:js + "author-bio-toggle.js"'>/* */</script>
      <script expr:src='data:js + "media-widgets.js"'>/* */</script>
      <script expr:src='data:js + "notify-me.js"'>/* */</script>
    </b:if>
    <b:if cond='data:blog.pageType != "item"'>
      <script expr:src='data:js + "hero-slider.js"'>/* */</script>
    </b:if>
    <b:if cond='data:blog.url == data:blog.homepageUrl'>
      <script expr:src='data:js + "theme-alert.js"'>/* */</script>
    </b:if>
    <b:if cond='data:blog.pageType == "static_page"'>
      <script expr:src='data:js + "author-card-switch.js"'>/* */</script>
    </b:if>
    <b:if cond='data:blog.searchLabel'>
      <script expr:src='data:js + "category-filter.js"'>/* */</script>
    </b:if>
    <script expr:src='data:js + "footer-year.js"'>/* */</script>
    <script expr:src='data:js + "newsletter-popup.js"'>/* */</script>
    <script expr:src='data:js + "follow-button.js"'>/* */</script>
    <script expr:src='data:js + "mailchimp.js"'>/* */</script>
    <script expr:src='data:js + "inline-actions.js"'>/* */</script>
    <script expr:src='data:js + "nav-more.js"'>/* */</script>
  </b:with>
</body>
</html>
```

---

## Appendix B – Every page of the project and where it goes

| Project file | Becomes in Blogger | Address |
|---|---|---|
| `index.html` | Theme: home branch + hero + band | `/` |
| `news/`, `entertainment/`, `technology/`, `sports/`, `lifestyle/` | Theme: category branch (label) | `/search/label/News` … |
| `posts/*` (11 sample articles) | **Real posts** you write | `/YYYY/MM/title.html` |
| `post-template/index.html` | Theme: post branch (item) | – |
| `about/`, `community/`, `contact/`, `terms/` | Blogger **Pages** | `/p/about.html`, `/p/community.html`, `/p/contact.html`, `/p/terms.html` |
| `author/index.html` ("The Viral Team") | Blogger **Page** | `/p/team.html` |
| `author/<name>/` (12 authors) | One Blogger **Page** each | `/p/<name>.html` |
| `mail/index.html` | Blogger **Page** + `mail.js` | `/p/mail.html` |
| `download/music/`, `download/music0/` | Posts or Pages that use the media widgets + `pages/download/music.js` | your choice |
| `assets/css/common/*` | GitHub → `<link>` in head | – |
| `assets/css/pages/**` | Merged into `assets/css/blogger/pages-all.css` → GitHub | – |
| `assets/js/common/*`, `assets/js/pages/*` | GitHub → `<script>` | – |
| `assets/images/hero/home-globe.jpg` | **Blogspot** image → address in `style.css` (Patch A) | – |
| `assets/data/search-index.json` | Not used (replaced by Blogger feed) | – |
| `assets/data/authors.json` | Not used (no script reads it) | – |
| `blogger/ad-slots-blogger.xml.txt` | Ad sections in `theme.xml` | – |

---

## Appendix C – Blogger tag cheat-sheet

| Want | Write |
|---|---|
| Blog title | `<data:blog.title/>` |
| Home address | `expr:href='data:blog.homepageUrl'` or simply `href='/'` |
| Browser tab title | `<data:blog.pageTitle/>` |
| Kind of page | `data:blog.pageType` → `item` (post), `static_page` (Page), `index` (home/label/search), `archive`, `error_page` |
| Current label name | `<data:blog.searchLabel/>` |
| Search words | `<data:blog.searchQuery/>` |
| Is it the home page? | `data:blog.url == data:blog.homepageUrl` |
| Post title / body / snippet | `<data:post.title/>` / `<data:post.body/>` / `<data:post.snippet/>` |
| Post address | `expr:href='data:post.url'` |
| Post date / author | `<data:post.date/>` / `<data:post.author/>` |
| Post picture | `expr:src='data:post.thumbnailUrl'` |
| Labels of a post | `<b:loop values='data:post.labels' var='label'><a expr:href='data:label.url'><data:label.name/></a></b:loop>` |
| Comments | `<b:include data='post' name='comments'/>` |
| Newer / older page of posts | `data:newerPageUrl` / `data:olderPageUrl` |
| Repeat for every post | `<b:loop values='data:posts' var='post'> … </b:loop>` |
| Counter in a loop | `<b:loop index='i' …>` then `data:i` (starts at 0) |
| If / else-if / else | `<b:if cond='…'> … <b:elseif cond='…'/> … <b:else/> … </b:if>` |
| Page address contains text | `data:blog.url contains "/p/contact"` |
| Store a value | `<b:with value='"text"' var='name'> … data:name … </b:with>` |

> Newer Blogger documentation also offers flags such as `data:view.isHomepage`, `data:view.isPost`, `data:view.isPage` and `data:view.isLabelSearch`. This guide uses the long-standing `data:blog.pageType` form (the same one your `ad-slots-blogger.xml.txt` file uses). If a tag ever prints nothing, search Google for **"Blogger layouts data tags"** (Blogger's own help page lists every official tag).

---

## Appendix D – Glossary

| Word | Meaning |
|---|---|
| **XML** | A strict cousin of HTML. A Blogger theme is one XML file. |
| **Well-formed** | Every tag closed, `&` escaped, quotes matched. Blogger refuses anything else. |
| **Widget** | A Blogger box (posts, popular posts, labels…). |
| **Section** | A "room" in the page where widgets live (`b:section`). |
| **Includable** | A named block of template code inside a widget (`b:includable`). |
| **Label** | A category/tag on a post. |
| **Page** | A fixed page (About…) at `/p/name.html`. |
| **CDN** | A network of servers that deliver files fast (jsDelivr). |
| **Tag (GitHub)** | A frozen version name, e.g. `v1.0.0`. |
| **CDATA** | A wrapper that tells XML "do not interpret what is inside" (used for CSS/JS). |

---

## Honest limits of this guide

- **What I verified:** the file inventory; that all pages are well-formed XML; that every find/replace string in Patches A–C exists in your files exactly as quoted; that `header-search.js` and `contact.js` still pass a JavaScript syntax check after the patches; that the CSS merge script runs on your 38 files (23 KB result, braces balanced); and that the Appendix A skeleton is well-formed XML.
- **What I could not verify:** how Blogger itself reacts when you press **Save**. I have no access to a Blogger account, so Blogger-specific tags (for example `b:with`, `data:post.thumbnailUrl`, `<b:include name='comments'/>`) follow Blogger's documented patterns but are **untested here**. That is the reason for the test blog and the error table in Phase 8.
- **Behaviour you should expect to adjust:** `data:post.thumbnailUrl` may return a small picture size on some blogs; if the post hero looks blurry, tell me and I will give you a size-fix snippet. Blogger stores only one author **name** per post, so rich author bio cards need the label-based approach in Phase 6.
- **Demo-only features:** Follow button and the comment "Report" form save only in the visitor's own browser. They do not become real on Blogger without extra services.
- **Services can change:** Formspree, Mailchimp, jsDelivr and Blogger may change limits, menus or names; check their current documentation if a screen looks different.
