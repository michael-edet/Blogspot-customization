# Simple Blogger Theme

A minimal Blogger (Blogspot) theme with a three-level structure:

```
Home
├── Category I   (News)
│     ├── Post detail
│     └── Post detail
├── Category II  (Sports)
│     ├── Post detail
│     └── Post detail
└── Category III (Entertainment)
      ├── Post detail
      └── Post detail
```

## Features

- Home page with latest posts and Newer / Older pagination
- Category pages (Blogger Labels) with a "Category: ..." heading
- Post detail page with full content and label links
- A different footer for each category
- Post detail pages show the same footer as their category page
- A default footer for Home, unlabeled posts and unknown categories
- Spaces for an external CSS file and an external JS file
- Seven marked spaces for your own custom HTML (inline or loaded from hosted .html files)

## Project Files

| File | Purpose |
|------|---------|
| `simple-blogger-theme.xml` | The Blogger theme (paste into Theme > Edit HTML) |
| `style.css` | Your extra styles (you host this) |
| `script.js` | Your extra scripts (you host this) |
| `html/*.html` | Optional custom HTML fragments (you host these) |
| `README.md` | This guide |

## How It Works

| Page | Blogger page type | What shows | Footer |
|------|-------------------|------------|--------|
| Home | `index` | "Latest Posts" list | Default |
| Category | `index` + `searchLabel` | Posts with that label | That category's footer |
| Post detail | `item` | Full post | Footer of the post's **first label** |

Categories are Blogger **Labels**. The nav links point to `/search/label/<LabelName>`.

### Footer logic

All category footers are defined once, in the `catFooter` block inside the Blog widget. Both category pages and post detail pages call this same block, so the footers always match.

- **Category page:** uses the label being viewed.
- **Post detail page:** uses the post's first label.
- **Anything else:** uses the `defaultFooter` block.

### Page layout and custom HTML spaces

```
<head>          Space 1  (head tags)
Header + nav
Space 2         (after header, all pages)
  Space 3       (Home only)
  Space 4       (Category pages only)
  Posts / Post detail
  Space 5       (after the post, post pages only)
  Pagination
  Space 6       (before footer, all pages)
Footer          (category footer or default)
Space 7         (after footer, all pages)
HTML loader script
JS file space
```

---

## Step 1: Install the Theme

1. Sign in at [blogger.com](https://www.blogger.com) and open your blog.
2. Go to **Theme**.
3. Click the arrow next to **Customize** and choose **Backup** to download your current theme. Keep it safe.
4. Click the same arrow again and choose **Edit HTML**.
5. Select all existing code, delete it, and paste the contents of `simple-blogger-theme.xml`.
6. Click **Save** (the disk icon).
7. If Blogger reports an XML error, see Troubleshooting below.

## Step 2: Create Categories (Labels)

1. Go to **Posts > New Post**.
2. In the right panel, open **Labels** and type one of: `News`, `Sports`, `Entertainment`.
3. Publish the post.
4. Repeat for each category.

Rules for labels:

- Label names must match the theme exactly, including capitalization.
- Put the **category label first** on every post, for example `Sports, Featured` and not `Featured, Sports`. The post detail footer is taken from the first label.

## Step 3: Create the CSS and JS Files

Create two files on your computer.

**style.css**
```css
/* Your extra styles */
nav a:hover { text-decoration: underline; }
.card:hover { box-shadow: 0 2px 8px rgba(0,0,0,.15); }
```

**script.js**
```js
// Your extra scripts
console.log("Theme script loaded");
```

## Step 4: Host the Files

Blogger cannot store CSS, JS or HTML files, so host them somewhere public.

### Option A: Netlify (drag and drop)

1. Put `style.css`, `script.js` and an `html` folder (if you use HTML fragments) in one folder.
2. Open [app.netlify.com/drop](https://app.netlify.com/drop) and drop the folder.
3. Copy the site URL Netlify gives you, for example `https://my-assets.netlify.app`.
4. Your files are now at:
   - `https://my-assets.netlify.app/style.css`
   - `https://my-assets.netlify.app/script.js`
   - `https://my-assets.netlify.app/html/banner.html`
5. If you load HTML fragments (Step 6), add a file named `_headers` to the same folder with this content, so Blogger is allowed to fetch them:
   ```
   /*
     Access-Control-Allow-Origin: *
   ```

### Option B: GitHub Pages

1. Create a GitHub repository and upload your files.
2. Go to **Settings > Pages**, choose the main branch, and save.
3. Your files will be at `https://<username>.github.io/<repo>/style.css`, `.../script.js` and `.../html/banner.html`.
4. GitHub Pages already allows cross-site loading, so no extra setup is needed for HTML fragments.

## Step 5: Connect the CSS and JS Files

In **Theme > Edit HTML**, find these two spots and replace the placeholder URLs.

**CSS (inside `<head>`, marked `CSS FILE SPACE`)**
```xml
<link href='https://my-assets.netlify.app/style.css' rel='stylesheet' type='text/css'/>
```

**JS (just before `</body>`, marked `JS FILE SPACE`)**
```xml
<script src='https://my-assets.netlify.app/script.js'></script>
```

Click **Save**, then open your blog and check that the styles and script load.

## Step 6: Add Your Custom HTML

The theme has seven spaces marked `CUSTOM HTML SPACE` in the code.

| Space | Location | Shows on |
|-------|----------|----------|
| 1 | Inside `<head>` | All pages |
| 2 | Right after the header | All pages |
| 3 | Top of the content area | Home only |
| 4 | Top of the content area | Category pages only |
| 5 | After the post content | Post detail pages only |
| 6 | Just before the footer | All pages |
| 7 | After the footer | All pages |

### Option A: Paste HTML inline (spaces 2 to 7)

Put your HTML between the tags of the space:

```xml
<div class='custom-html' data-include=''>
  <div class='card'>
    <h3>Subscribe to our newsletter</h3>
  </div>
</div>
```

### Option B: Load a hosted .html file (spaces 2 to 7)

1. Create an HTML fragment, for example `html/banner.html`. Include only the content, with no `<html>`, `<head>` or `<body>` tags:
   ```html
   <div class="card">
     <h3>Welcome!</h3>
     <p>Follow us for daily updates.</p>
   </div>
   ```
2. Host it (Step 4).
3. Put its URL in the space's `data-include`:
   ```xml
   <div class='custom-html' data-include='https://my-assets.netlify.app/html/banner.html'></div>
   ```
4. Save the theme and refresh your blog.

The loader script near the end of the page fetches each URL and fills the space. Spaces with an empty `data-include` are skipped, and an empty space stays hidden.

### Space 1 (head)

Space 1 is for head content only. Paste plain tags such as `<meta>`, `<link>` or font links directly. It does not use the loader.

### Rules for custom HTML

- Blogger templates are XML: close every tag, and write `&` as `&amp;`.
- `<script>` tags inside a loaded .html file will not run. Put scripts in `script.js` instead.
- Hosted HTML loads after the page, so it may appear a moment later than the rest of the content.

## Step 7: Deploy (Publish) Updates

**Theme changes**
1. Edit the XML in **Theme > Edit HTML**.
2. Click **Save**.
3. Refresh your blog to see the result.

**CSS, JS or HTML file changes**
1. Edit the local file.
2. Re-upload or redeploy it (Netlify: drop the folder again; GitHub: commit and push).
3. Hard refresh the blog (Ctrl + Shift + R, or clear the browser cache).
4. If the old version keeps showing, add a version number to the URL, for example `style.css?v=2`.

## Adding a New Category

Example: add a **Technology** category. There are three edits, and the footer needs to be added in only one place.

1. **Nav link:** in the `<nav>` block, add:
   ```xml
   <a expr:href='data:blog.homepageUrl + "search/label/Technology"'>Technology</a>
   ```
2. **Footer style:** in the `<b:skin>` CSS, add:
   ```css
   .footer-technology{background:#6f42c1}
   ```
3. **Footer block:** inside the `catFooter` includable, add another `<b:elseif>` before the final `<b:else/>`:
   ```xml
   <b:elseif cond='data:label.name == "Technology"'/>
     <footer class='footer-technology'>
       <div class='wrap'>
         <h3>Technology Footer</h3>
         <p>Gadgets, apps and tech news.</p>
         <a expr:href='data:blog.homepageUrl'>Home</a>
       </div>
     </footer>
   ```
4. Create posts with `Technology` as their **first label**.
5. Save the theme.

Because both category pages and post detail pages use `catFooter`, the new footer appears on both automatically.

## Adding More Files

| Need | How |
|------|-----|
| Another CSS file | Host it, then add a second `<link>` tag in `<head>` |
| Another JS file | Host it, then add a second `<script>` tag before `</body>` |
| Another HTML block | Host it and set the URL in a space's `data-include`, or paste it inline |
| Images | Upload them inside a Blogger post and copy the image URL, or host them with your other files |
| Fonts | Add a Google Fonts `<link>` tag in `<head>` (space 1) |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| XML parse error on save | Check for unclosed tags, and make sure every `&` is written as `&amp;` |
| Category footer not showing | Label name does not match exactly (case-sensitive) |
| Post page shows the default footer | The post has no label, or its first label is not a category. Reorder the labels so the category is first |
| Category page shows no footer | The category has no posts yet. Publish at least one post with that label |
| CSS or JS not loading | Check the URL opens in a browser and uses `https://` |
| Hosted HTML not appearing | Check the URL opens in a browser, and that the host allows cross-site loading (Netlify needs the `_headers` file from Step 4) |
| Scripts in loaded HTML do not run | Expected behavior. Move the script into `script.js` |
| Changes not visible | Hard refresh or add `?v=2` to the file URL |
| Labels with spaces | Use `%20` in the nav link, for example `search/label/Top%20News` |
| Theme broke the blog | Restore the backup from Step 1 |

## Customization Ideas

- Featured posts section on Home
- Sidebar with popular posts
- "Related posts" block on post detail pages
- Different header color per category

## License

Free to use and modify for your own blog.
