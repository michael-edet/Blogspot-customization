# Simple Blogger Theme (Beginner Guide)

A simple Blogger (Blogspot) theme for a news-style blog.

```
Home
├── News            ├── Sports          ├── Entertainment
│    ├── Post       │    ├── Post       │    ├── Post
│    └── Post       │    └── Post       │    └── Post

Extra pages (no category, built into the theme file):
About · Contact · Privacy Policy · Disclaimer · Terms
```

- **Home** shows your latest posts.
- **Category pages** show only the posts with that label.
- **Post pages** show one full post, with the footer of its category.
- **Extra pages** stand on their own. They belong to no category and have no labels. They are **built into the theme file**, so you do not create anything in Blogger's Pages menu.

## What Is in This Project

```
blogger-project/
├── simple-blogger-theme.xml   The theme you paste into Blogger
├── README.md                  This guide
└── assets/
    ├── style.css              Optional extra looks
    └── script.js              Optional extra features
```

The five extra pages are inside `simple-blogger-theme.xml` itself. There is no separate file for them.

## What the Theme Gives You

- Top menu: Home, News, Sports, Entertainment, with a small second row for About, Contact and Privacy Policy
- A different colored footer for each category (News blue, Sports green, Entertainment pink)
- Post pages show the same footer as their category
- Home and extra pages show a plain dark footer
- Every footer has links to the extra pages
- **8 BOXES** where you can paste your own code

---

# PART A: PREPARATION

Do these things first, before touching the theme.

## A1. Checklist

| Done | Item |
|------|------|
| ☐ | A Google account |
| ☐ | A Blogger blog created at [blogger.com](https://www.blogger.com) (**New blog**, then pick a title and address) |
| ☐ | The project folder downloaded and unzipped on your computer or phone |
| ☐ | A text editor to open files (Notepad is fine) |
| ☐ | Your contact email, a few sentences about your blog, and today's date written down (you will need them for the extra pages) |
| ☐ | At least 2 or 3 posts ready for each category |
| ☐ | (Optional) A free Netlify or GitHub account, only if you want to use `style.css` and `script.js` |

## A2. Decide your words

Write these down. You will type them several times.

| What | Example |
|------|---------|
| Blog name (Blogger Settings → Title) | `My Daily Buzz` |
| Contact email | `hello@example.com` |
| Categories (labels) | `News`, `Sports`, `Entertainment` |

Label spelling matters. Use a capital first letter exactly like the table.

## A3. Get your page words ready

The theme already contains starter text for About, Contact, Privacy Policy, Disclaimer and Terms. It uses your blog name automatically. Before you start, write down:

- 2 or 3 sentences about what your blog covers (for the About page)
- The email address you want on the Contact page
- The date you will publish the Privacy Policy

The Privacy Policy and Terms are simple starter texts. Read them and change anything that does not match how your blog works.

---

# PART B: IMPLEMENTATION

## B1. Back up your old theme

1. In Blogger, click **Theme** in the left menu.
2. Click the small arrow next to **Customize**.
3. Click **Backup**. A file downloads. Keep it safe.

If anything goes wrong later, the same menu has **Restore**.

## B2. Install the theme

1. Click the arrow next to **Customize** again, then **Edit HTML**.
2. Press **Ctrl + A** (select all) and delete everything.
3. Open `simple-blogger-theme.xml`, copy all of it, and paste it in.
4. Click the **Save** icon.

If Blogger shows an error, see the Problems and Fixes table at the bottom.

## B3. Fill in the extra pages (About, Contact and so on)

The five extra pages are already inside the theme. You only change the words.

1. In Blogger, go to **Theme → Edit HTML**.
2. Press **Ctrl + F** and search for `EXTRA PAGE 1`. This is the About page.
3. Change the sentence that says "Write 2 or 3 sentences here..." to your own words.
4. Search for `EXTRA PAGE 2` (Contact). Replace `YOUR-EMAIL@example.com` with your real email. Delete the phone line if you do not want it.
5. Search for `EXTRA PAGE 3` (Privacy Policy). Replace `WRITE THE DATE HERE` with the date, and replace the email.
6. Search for `EXTRA PAGE 4` (Disclaimer) and `EXTRA PAGE 5` (Terms). Read them, change anything you want, and replace the email in Terms.
7. Click **Save**.

Tips:

- Your blog name appears automatically wherever the page says it. You do not type it.
- To replace the same email everywhere at once, use **Ctrl + F** to find `YOUR-EMAIL@example.com` and change each one.
- Only change words. Keep the tags like `<p>` and `</p>` in place.

How the extra pages open:

| Page | Menu or footer link | Address |
|------|---------------------|---------|
| About | About | `yourblog.blogspot.com/#about` |
| Contact | Contact | `yourblog.blogspot.com/#contact` |
| Privacy Policy | Privacy Policy | `yourblog.blogspot.com/#privacy-policy` |
| Disclaimer | Footer link | `yourblog.blogspot.com/#disclaimer` |
| Terms | Footer link | `yourblog.blogspot.com/#terms` |

When someone clicks one of these links, the page opens in place of the post list. It has no category and shows the plain dark footer. Each page has a "Back to Home" link at the top.

Good to know: these pages open at the home page address with `#name` on the end. They work for visitors, but search engines treat them as part of the home page. If an ad network or search tool later asks for a separate address for each policy page, you can also create normal Blogger pages (Pages → New page) for those. The theme supports that too.

## B4. Create your category posts

1. Click **Posts**, then **New post**.
2. Write your post.
3. On the right, click **Labels** and type `News`, `Sports` or `Entertainment`.
4. Click **Publish**.

Two rules:

- Spell labels exactly: `News`, `Sports`, `Entertainment`.
- If a post has more than one label, put the category label **first**. `Sports, Featured` is right. `Featured, Sports` is wrong.

## B5. Test everything

Open your blog and check each item.

| Check | What you should see |
|-------|---------------------|
| Home page | "Latest Posts" with cards, plain dark footer with page links |
| Click **News** in the menu | Posts labeled News, blue footer |
| Click **Sports** | Posts labeled Sports, green footer |
| Click **Entertainment** | Posts labeled Entertainment, pink footer |
| Open a News post | The full post, with the same blue footer |
| Click **About**, **Contact**, **Privacy Policy** in the top menu | Each opens in place of the post list, with the plain dark footer |
| Click **Disclaimer** and **Terms** in the footer | Each page opens |
| Click **Back to Home** on an extra page | The post list returns |

## B6. Add your own code in the Boxes (optional)

A **box** is an empty spot where you can paste your own code. It appears on the page exactly where the box sits.

| Box | Where it shows | Good for |
|-----|----------------|----------|
| 1 | Hidden settings area (nobody sees it) | Google verification tags, font links |
| 2 | Under the top menu, on every page | Announcement bar, banner |
| 3 | Home page only | Welcome message |
| 4 | News, Sports and Entertainment pages only | Short category description |
| 5 | Top of every extra page (About, Contact and so on) | A notice or small banner |
| 6 | Under a post, when someone opens it | Share buttons, "Follow us" |
| 7 | Just above the footer, on every page | Newsletter sign-up |
| 8 | Very bottom of the page | Copyright line, extra links |

How to use a box:

1. In Blogger, go to **Theme → Edit HTML**.
2. Press **Ctrl + F** and type `BOX 3` (or the box number you want).
3. You will see `BOX 3 START` and `BOX 3 END`. There is an empty space between them.
4. Click on the empty line and paste your code.
5. Click **Save** and check your blog.

Example for **Box 3** (welcome message on Home):

```html
<div class="card">
  <h3>Welcome!</h3>
  <p>Fresh news every day.</p>
</div>
```

Three small rules:

1. Do not delete the `START` and `END` lines.
2. Close every tag you open: `<p>` needs `</p>`.
3. Write `&` as `&amp;`. Example: `Tom &amp; Jerry`.

Box 1 is special. It is for invisible tags such as Google verification. Paste only `<meta ... />` or `<link ... />` tags there.

## B7. Use your own style and script files (optional)

Skip this if you are just starting. The theme works without it.

Blogger cannot store these files, so host them online first.

**Hosting on Netlify (drag and drop)**

1. Put `style.css` and `script.js` (from the `assets/` folder) in one folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drop the folder in.
3. Netlify gives you an address such as `https://my-files.netlify.app`.
4. Your files are at `https://my-files.netlify.app/style.css` and `.../script.js`.

**Connect them to the theme**

1. In **Theme → Edit HTML**, press **Ctrl + F** and search for `YOUR-SITE.com`.
2. You will find two lines: the style link and the script link.
3. Replace `https://YOUR-SITE.com/style.css` and `https://YOUR-SITE.com/script.js` with your real addresses.
4. Click **Save**.

## B8. Advanced: load an HTML file into a box (beginners can skip)

Boxes 2 to 8 can load a code file from the internet instead of you pasting code.

1. Write your code in a file, for example `banner.html`. Include only the content, with no `<html>`, `<head>` or `<body>`.
2. Host it (for example on Netlify).
3. In the box, put the file's address inside `data-include=''`:

   ```xml
   <div class='custom-html' data-include='https://my-files.netlify.app/banner.html'>

   </div>
   ```

4. On Netlify, also add a file named `_headers` to the same folder containing:

   ```
   /*
     Access-Control-Allow-Origin: *
   ```

   (GitHub Pages does not need this.)

Notes: if you pasted code into the box, leave `data-include=''` empty. Scripts inside a loaded file will not run, so put them in `script.js`. Loaded files may appear a moment after the rest of the page.

---

# PART C: KEEPING IT GOING

## Changing things later

**Theme or a box:** Theme → Edit HTML, make your change, Save, refresh.

**An extra page's words:** Theme → Edit HTML, search for `EXTRA PAGE 1` (or 2, 3, 4, 5), change the words, Save.

**Style or script file:** edit the file on your computer, upload it again to your host, then refresh your blog with **Ctrl + Shift + R**. If you still see the old version, add `?v=2` to the end of the address, like `style.css?v=2`.

## Adding a new category (example: Technology)

Three changes in **Theme → Edit HTML**.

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
      <b:include name='pageLinks'/>
    </div>
  </footer>
```

Then give your posts the label `Technology` (first label) and save.

## Adding a new extra page (example: Advertise)

Three small steps in **Theme → Edit HTML**.

**1. Copy a page.** Search for `EXTRA PAGE 4` (Disclaimer). Copy everything from its `START` line to its `END` line, and paste it just above the line that says `TO ADD ANOTHER EXTRA PAGE`.

**2. Change three things in your copy.**

- Change `id='disclaimer'` to `id='advertise'`
- Change the title `Disclaimer` to `Advertise`
- Change the words to what you want

**3. Add a link.** Search for `EXTRA PAGE LINKS`. Copy one `<a ...>` line under it and change it:

```xml
<a expr:href='data:blog.homepageUrl + "#advertise"'>Advertise</a>
```

Save. The link now appears in every footer. To show it in the top menu as well, add the same line inside the `pagesbar` section near the top.

The word after the `#` in the link must match the `id` in the page exactly.

---

# PROBLEMS AND FIXES

| Problem | What to do |
|---------|------------|
| Blogger shows an error when saving | A tag is not closed, or an `&` should be `&amp;`. Check what you pasted, or restore your backup |
| An extra page link does nothing | The word after `#` in the link does not match the page's `id`. Check spelling and use lowercase |
| An extra page opens but the post list also shows | Refresh the page. If it still shows, check you did not delete the "EXTRA PAGE SWITCH" script near the bottom of the theme |
| An extra page link opens the Home page with no page | The page section was deleted or its `id` was changed |
| Footer color is wrong or plain | The label spelling does not match, for example `news` instead of `News` |
| A post shows the plain footer | The post has no label, or its first label is not a category. Put the category label first |
| A category page has no footer | That category has no posts yet. Publish one post with the label |
| My box code does not show | Check you pasted between `START` and `END`, and that the box matches the page type (Box 3 is Home only, Box 5 is extra pages only, Box 6 is post pages only) |
| Style or script not working | Check the address opens in your browser and starts with `https://` |
| Hosted file not showing in a box | See B8. Netlify needs the `_headers` file |
| Changes not visible | Refresh with Ctrl + Shift + R |
| Menu link with a space in the label | Use `%20`. Example: `search/label/Top%20News` |
| Theme broke my blog | Restore the backup from B1 |

## License

Free to use and change for your own blog.
