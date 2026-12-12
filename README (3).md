# Simple Blogger Theme (Beginner Guide)

A simple Blogger (Blogspot) theme for a news-style blog. It has three levels:

```
Home
├── News            ├── Sports          ├── Entertainment
│    ├── Post       │    ├── Post       │    ├── Post
│    └── Post       │    └── Post       │    └── Post
```

- **Home** shows your latest posts.
- **Category pages** (News, Sports, Entertainment) show only the posts with that label.
- **Post pages** show one full post.

## What You Get

- A top menu: Home, News, Sports, Entertainment
- A different colored footer for each category (News = blue, Sports = green, Entertainment = pink)
- Post pages show the same footer as their category
- A plain dark footer on the Home page
- **7 BOXES** where you can paste your own code (no coding skill needed)
- A place to link your own style file and script file (optional)

## Files in This Project

| File | What it is |
|------|------------|
| `simple-blogger-theme.xml` | The theme. You paste this into Blogger |
| `README.md` | This guide |
| `style.css` | Optional. Extra looks, if you want them |
| `script.js` | Optional. Extra features, if you want them |

---

## Step 1: Install the Theme

1. Sign in at [blogger.com](https://www.blogger.com) and open your blog.
2. Click **Theme** in the left menu.
3. Click the small arrow next to **Customize**, then click **Backup**. This saves your old theme, so you can go back if needed.
4. Click the same arrow again, then click **Edit HTML**.
5. Press **Ctrl + A** (select all) and delete everything.
6. Open `simple-blogger-theme.xml`, copy all of it, and paste it in.
7. Click the **Save** icon.

## Step 2: Add Labels to Your Posts

Labels are what make a post belong to a category.

1. Go to **Posts → New Post**.
2. On the right side, click **Labels**.
3. Type `News`, `Sports` or `Entertainment`.
4. Publish.

Two important rules:

- Spell the label exactly like this, with a capital first letter: `News`, `Sports`, `Entertainment`.
- If a post has more than one label, put the category label **first**. Example: `Sports, Featured` is right. `Featured, Sports` is wrong.

---

## The 7 Boxes (Add Your Own Code)

A **box** is an empty spot in the theme where you can paste your own code. It appears on the page exactly where the box sits.

| Box | Where it shows | Good for |
|-----|----------------|----------|
| 1 | Hidden settings area (nobody sees it) | Google verification tags, font links |
| 2 | Under the top menu, on every page | Announcement bar, banner |
| 3 | Home page only | Welcome message |
| 4 | News, Sports and Entertainment pages only | Short category description |
| 5 | Under a post, when someone opens it | Share buttons, "Follow us" |
| 6 | Just above the footer, on every page | Newsletter sign-up |
| 7 | Very bottom of the page | Copyright line, extra links |

### How to put code in a box

1. In Blogger, go to **Theme → Edit HTML**.
2. Press **Ctrl + F** and type `BOX 3` (or the box number you want).
3. You will see `BOX 3 START` and `BOX 3 END`. There is an empty space between them.
4. Click on the empty line and paste your code.
5. Click **Save**.
6. Open your blog and check.

### Example: a welcome message on the Home page

Paste this in **Box 3**:

```html
<div class="card">
  <h3>Welcome!</h3>
  <p>Fresh news every day.</p>
</div>
```

### Three small rules

1. Do not delete the `START` and `END` lines.
2. Close every tag you open: `<p>` needs `</p>`.
3. Write `&` as `&amp;`. Example: `Tom &amp; Jerry`.

If you leave a box empty, nothing shows. That is fine.

### Box 1 is special

Box 1 is for invisible things such as Google verification tags. Paste only tags like `<meta ... />` or `<link ... />` there. Do not paste text meant to be read.

---

## Optional: Your Own Style and Script Files

Skip this if you are just starting. The theme works fine without it.

- **style.css** changes how things look (colors, sizes).
- **script.js** adds small features.

Blogger cannot store these files, so you host them online first.

### Hosting on Netlify (easy drag and drop)

1. Put your files in one folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drop the folder in.
3. Netlify gives you an address, such as `https://my-files.netlify.app`.
4. Your files are then at `https://my-files.netlify.app/style.css` and `.../script.js`.

### Connect them to the theme

In **Theme → Edit HTML**, search for `YOUR-SITE.com`. You will find two lines:

- the **style file link** (near the top)
- the **script file link** (near the bottom)

Replace `https://YOUR-SITE.com/style.css` and `https://YOUR-SITE.com/script.js` with your real addresses, then save.

---

## Advanced (Beginners Can Skip)

Boxes 2 to 7 can load a code file from the internet instead of you pasting code.

1. Write your code in a file, for example `banner.html`. Include only the content, with no `<html>`, `<head>` or `<body>`.
2. Host it (for example on Netlify).
3. In the box, put the file's address inside `data-include=''`:

   ```xml
   <div class='custom-html' data-include='https://my-files.netlify.app/banner.html'>

   </div>
   ```

4. If you host on Netlify, add a file named `_headers` to the same folder containing:

   ```
   /*
     Access-Control-Allow-Origin: *
   ```

   (GitHub Pages does not need this.)

Notes:

- If you pasted code into the box, leave `data-include=''` empty.
- Scripts inside a loaded file will not run. Put them in `script.js` instead.
- Loaded files may appear a moment after the rest of the page.

---

## Updating Your Blog Later

**Changing the theme or a box**
1. Theme → Edit HTML.
2. Make your change.
3. Click Save and refresh your blog.

**Changing your style or script file**
1. Edit the file on your computer.
2. Upload it again to your host.
3. Refresh your blog with **Ctrl + Shift + R**.
4. If you still see the old version, add `?v=2` to the end of the address, like `style.css?v=2`.

## Adding a New Category (Example: Technology)

You make three changes in **Theme → Edit HTML**.

**1. Menu link.** Search for `<nav>`. Add this line with the other links:

```xml
<a expr:href='data:blog.homepageUrl + "search/label/Technology"'>Technology</a>
```

**2. Footer color.** Search for `.footer-entertainment`. Add this line under it:

```css
.footer-technology{background:#6f42c1}
```

**3. Footer text.** Search for `Entertainment Footer`. A few lines below it you will see `</footer>`. Paste this right after that `</footer>` line:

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

Then give your posts the label `Technology` (first label), and save. The new footer shows on both the category page and its post pages.

---

## Problems and Fixes

| Problem | What to do |
|---------|------------|
| Blogger shows an error when saving | A tag is not closed, or an `&` should be `&amp;`. Check what you pasted. You can also restore your backup |
| Footer color is wrong or plain | The label spelling does not match, for example `news` instead of `News` |
| A post shows the plain footer | The post has no label, or its first label is not a category. Put the category label first |
| A category page has no footer | That category has no posts yet. Publish one post with the label |
| My box code does not show | Check you pasted between `START` and `END`, and that the box matches the page type (Box 3 is Home only, Box 5 is post pages only) |
| Style or script not working | Check that the address opens in your browser and starts with `https://` |
| Hosted file not showing in a box | See the Advanced section. Netlify needs the `_headers` file |
| Changes not visible | Refresh with Ctrl + Shift + R |
| Menu link with a space in the label | Use `%20`. Example: `search/label/Top%20News` |
| Theme broke my blog | Restore the backup from Step 1 |

## License

Free to use and change for your own blog.
