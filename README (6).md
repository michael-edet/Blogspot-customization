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
- **Post pages** show one full post, with the header and footer of its category.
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
- A different **header** for each category: News is blue, Sports is green with a yellow line, Entertainment is pink and purple. Each has its own small label (News Desk, Sports Zone, Entertainment Buzz)
- A different **footer** for each category, in the same colors
- Post pages use the same header and footer as their category
- Home and extra pages show a plain dark header and footer
- Every footer has links to the extra pages
- **8 BOXES** where you can paste your own code

## How the Headers and Footers Are Chosen

| Page | What shows | Header and footer |
|------|------------|-------------------|
| Home | "Latest Posts" list | Plain dark |
| Category (News, Sports, Entertainment) | Posts with that label | That category's own |
| Post page | One full post | Those of the post's **first label** |
| Extra pages (About, Contact...) | The page words | Plain dark |

| Category | Header | Footer |
|----------|--------|--------|
| News | Blue, light blue line, label "News Desk" | Blue |
| Sports | Green gradient, yellow line, label "Sports Zone" | Green |
| Entertainment | Pink-to-purple gradient, italic name, label "Entertainment Buzz" | Pink |
| Anything else | Plain dark | Plain dark |

The category headers live in one block called `catHeader`, and the category footers in one block called `catFooter`. Category pages and post pages both use these blocks, so a post always looks like its category. A category with no posts yet shows the plain header and footer until you publish a post with that label.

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

When someone clicks one of these links, the page opens in place of the post list. It has no category and shows the plain dark header and footer. Each page has a "Back to Home" link at the top.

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
| Home page | "Latest Posts" with cards, plain dark header, plain dark footer with page links |
| Click **News** in the menu | Posts labeled News, **blue header** with "News Desk", blue footer |
| Click **Sports** | Posts labeled Sports, **green header** with "Sports Zone", green footer |
| Click **Entertainment** | Posts labeled Entertainment, **pink and purple header**, pink footer |
| Open a News post | The full post, with the same blue header and blue footer |
| Click **About**, **Contact**, **Privacy Policy** in the top menu | Each opens in place of the post list, with the plain dark header and footer |
| Click **Disclaimer** and **Terms** in the footer | Each page opens |
| Click **Back to Home** on an extra page | The post list returns |

## B6. Add your own code in the Boxes (optional)

A **box** is an empty spot where you can paste your own code. It appears on the page exactly where the box sits.

| Box | Where it shows | Good for |
|-----|----------------|----------|
| 1 | Hidden settings area (nobody sees it) | Google verification tags, font links |
| 2 | Right under the header, on every page | Announcement bar, banner |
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

Five changes in **Theme → Edit HTML**. The header and the footer each need one block. Each block works for category pages and post pages at the same time.

**1. Menu link.** Search for `MENU LINKS`. Add this line with the other links inside `<nav>`:

```xml
<a expr:href='data:blog.homepageUrl + "search/label/Technology"'>Technology</a>
```

**2. Colors.** Search for `.header-entertainment`. Add this line under the header lines. Then search for `.footer-entertainment` and add the second line under it:

```css
.header-technology{background:#6f42c1;border-bottom:4px solid #c9b3f5}
.footer-technology{background:#6f42c1}
```

**3. Header block.** Search for `Entertainment Buzz`. A few lines below it you will see `</header>`. Paste this right after that `</header>` line:

```xml
<b:elseif cond='data:label.name == "Technology"'/>
  <header class='header-technology'>
    <div class='wrap'>
      <div class='brand'>
        <a expr:href='data:blog.homepageUrl'><data:blog.title/></a>
        <span class='tag'>Tech Corner</span>
      </div>
      <b:include name='menuLinks'/>
    </div>
  </header>
```

**4. Footer block.** Search for `Entertainment Footer`. A few lines below it you will see `</footer>`. Paste this right after that `</footer>` line:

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

**5.** Give your posts the label `Technology` (as the **first** label) and save.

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

Save. The link now appears in every footer. To show it in the top menu as well, add the same line inside the `pagesbar` part of `MENU LINKS`.

The word after the `#` in the link must match the `id` in the page exactly.

---

# PROBLEMS AND FIXES

| Problem | What to do |
|---------|------------|
| Blogger shows an error when saving | A tag is not closed, or an `&` should be `&amp;`. Check what you pasted, or restore your backup |
| An extra page link does nothing | The word after `#` in the link does not match the page's `id`. Check spelling and use lowercase |
| An extra page opens but the post list also shows | Refresh the page. If it still shows, check you did not delete the "EXTRA PAGE SWITCH" script near the bottom of the theme |
| An extra page link opens the Home page with no page | The page section was deleted or its `id` was changed |
| Header or footer color is wrong or plain | The label spelling does not match, for example `news` instead of `News` |
| A post shows the plain header and footer | The post has no label, or its first label is not a category. Put the category label first |
| A category page shows the plain header and footer | That category has no posts yet. Publish one post with the label and the colors appear |
| My box code does not show | Check you pasted between `START` and `END`, and that the box matches the page type (Box 3 is Home only, Box 5 is extra pages only, Box 6 is post pages only) |
| Style or script not working | Check the address opens in your browser and starts with `https://` |
| Hosted file not showing in a box | See B8. Netlify needs the `_headers` file |
| Changes not visible | Refresh with Ctrl + Shift + R |
| Menu link with a space in the label | Use `%20`. Example: `search/label/Top%20News` |
| Theme broke my blog | Restore the backup from B1 |

---

# PART D: BLOGGER XML REFERENCE (EVERYTHING THAT MAKES UP A BLOGGER THEME)

This part lists every tag, loop, widget setting and data item that Blogger theme XML uses, in plain words. It is based on Blogger's own Help pages (links at the end of this part), plus a few items that real themes use but the Help pages do not list. Those extra items are marked **(seen in real themes)**.

Use it when you want to change the theme and wonder "what does this word mean?".

## D1. The big picture: what a Blogger theme file contains

```
<?xml ... ?>                 XML declaration (first line, always)
<!DOCTYPE html>              Says this is a web page
<html ...>                   The page, with 4 name-space settings
  <head>
     <meta>, <title>, <link>
     <b:include name='all-head-content'/>     Blogger's own head tags
     <b:skin> ... </b:skin>                   Your CSS
  </head>
  <body>
     normal HTML
     <b:section> ... </b:section>             An area of the page
        <b:widget> ... </b:widget>            A piece of content inside the area
           <b:includable> ... </b:includable> A reusable block of the widget
  </body>
</html>
```

Rules that apply to the whole file:

| Rule | Meaning |
|------|---------|
| It is XML, not loose HTML | Every tag must be closed. `<br>` must be written `<br/>` |
| Special characters | Write `&` as `&amp;`, `<` as `&lt;`, `>` as `&gt;` inside conditions and text |
| Quotes | Use single quotes `'` around tag attributes. Inside them use double quotes `"` for words |
| Notes | `<!-- note -->`. Do not put two hyphens `--` inside a note |
| Blogger notes | `<b:comment>text</b:comment>` is a note that Blogger removes before the page is shown |
| Published page | Blogger turns every `b:section` and `b:widget` into a plain `div` with the same id |

## D2. The root `<html>` tag

```xml
<html b:version='2' class='v2' expr:dir='data:blog.languageDirection'
  xmlns='http://www.w3.org/1999/xhtml'
  xmlns:b='http://www.google.com/2005/gml/b'
  xmlns:data='http://www.google.com/2005/gml/data'
  xmlns:expr='http://www.google.com/2005/gml/expr'>
```

| Part | What it does |
|------|--------------|
| `b:version='2'` | Marks the file as a Layouts-style theme |
| `class='v2'` | A class name Blogger themes commonly use |
| `expr:dir='data:blog.languageDirection'` | Sets left-to-right or right-to-left reading automatically |
| `xmlns='...'` | Tells the file it is a web page |
| `xmlns:b`, `xmlns:data`, `xmlns:expr` | Lets you use the `b:`, `data:` and `expr:` words. **Do not remove them** |

## D3. Head tags

| Tag | What it does |
|-----|--------------|
| `<meta content='width=device-width, initial-scale=1' name='viewport'/>` | Makes the page fit phones |
| `<title><data:blog.pageTitle/></title>` | The browser tab title |
| `<b:include data='blog' name='all-head-content'/>` | Adds Blogger's required head content (feeds, icons, meta tags). **Keep it** |
| `<link href='...' rel='stylesheet'/>` | Loads an outside style file |
| `<b:skin>` ... `</b:skin>` | Holds the theme's CSS. Wrap the CSS in `<![CDATA[ ... ]]>` so symbols like `>` and `&` are safe |
| `<b:template-skin>` ... `</b:template-skin>` **(seen in real themes)** | Extra CSS used by Blogger's Theme Designer. Not needed for this theme |
| `<b:defaultmarkups>` **(seen in real themes)** | Blogger's default widget markup. Only needed in large themes. Not used here |

### Theme Designer variables (inside `<b:skin>`)

These let people change colors and fonts from **Theme → Customize** without touching code.

```css
/*
<Variable name='bgcolor' description='Page Background Color' type='color' default='#ffffff'/>
*/
body { background: $(bgcolor); }
```

| Part | Meaning |
|------|---------|
| `name` | Letters and numbers only. Must be unique |
| `description` | The label shown in the Customize screen |
| `type` | `color` or `font` |
| `default` | Starting value. A color code like `#FF0066`, or for fonts: style, weight, size, family |
| `$variable_name` | How the CSS uses the variable. Blogger's Help page writes it as `$variable_name`. Many themes write `$(variable_name)`; both are used in real themes |

This theme does not use variables, because it keeps things simple.

## D4. Sections (`<b:section>`)

A section is an area of the page. It can only contain widgets.

```xml
<b:section id='main' class='main' maxwidgets='1' showaddelement='no' growth='vertical'>
  ...widgets...
</b:section>
```

| Attribute | Required? | Values | Meaning |
|-----------|-----------|--------|---------|
| `id` | Yes | Letters and numbers only | The unique name of the section |
| `class` | No | Common names: `navbar`, `header`, `main`, `sidebar`, `footer` | Helps Blogger move your content if you change themes |
| `maxwidgets` | No | A number | Most widgets allowed in this section. No limit if left out |
| `showaddelement` | No | `yes` (default) or `no` | Shows or hides the "Add a gadget" link in the Layout screen |
| `growth` | No | `vertical` (default) or `horizontal` | Stack widgets top to bottom, or side by side |

To put extra HTML between widgets, split the section into two sections.

## D5. Widgets (`<b:widget>`)

A widget is one piece of content, such as the blog posts, a list of pages or a search box.

```xml
<b:widget id='Blog1' locked='true' title='Blog Posts' type='Blog' version='2'>
  <b:includable id='main'> ... </b:includable>
</b:widget>
```

A widget with no content inside can be written as one tag: `<b:widget id='Header1' type='Header' locked='false'/>`. Blogger then fills in its default markup.

| Attribute | Required? | Values | Meaning |
|-----------|-----------|--------|---------|
| `id` | Yes | Letters and numbers only, unique | Name of the widget. Cannot be changed later without deleting the widget |
| `type` | Yes | See the list below | The kind of widget |
| `locked` | No | `yes`/`no` or `true`/`false` | A locked widget cannot be moved or deleted in the Layout screen |
| `title` | No | Any text | The title shown above the widget |
| `pageType` | No | `all` (default), `archive`, `main`, `item` | Show the widget only on those pages |
| `mobile` | No | `yes`, `no`, `only`, `default` | Show or hide on phones |
| `version` | No | `1`, `2` (seen in real themes) | Widget version number |

### Common widget types

Blogger adds new types over time, so treat this as a guide.

| `type=` | What it shows |
|---------|---------------|
| `Blog` | The posts (this theme uses it) |
| `Header` | Blog title and description |
| `HTML` | Your own HTML or JavaScript |
| `Text` | A text box |
| `Image` | A single picture |
| `Label` | A list or cloud of labels |
| `PageList` | Links to your Blogger Pages |
| `LinkList` | A list of links |
| `PopularPosts` | Most-viewed posts |
| `FeaturedPost` | One highlighted post |
| `BlogArchive` | Archive by month and year |
| `BlogSearch` | A search box |
| `Profile` | Author information |
| `Feed` | Shows another website's feed |
| `ContactForm` | A contact form |
| `FollowByEmail` | Email subscription box |
| `BlogStats` | Visitor counter |
| `Subscribe` | Feed subscription links |
| `Translate` | Language translator |
| `ReportAbuse` | "Report abuse" link |
| `AdSense` | Google ads |
| `Attribution` | "Powered by Blogger" line |
| `Navbar` | The Blogger bar at the top |

## D6. Includables (`<b:includable>`) and includes (`<b:include>`)

An **includable** is a reusable block of code inside a widget. An **include** puts that block somewhere.

```xml
<b:includable id='main' var='top'> ... </b:includable>
<b:includable id='post' var='post'> ... </b:includable>

<b:include name='post' data='p' cond='data:index &lt; 10'/>
```

| Tag | Attribute | Required? | Meaning |
|-----|-----------|-----------|---------|
| `b:includable` | `id` | Yes | Name of the block. Every widget must have one block with `id='main'` |
| `b:includable` | `var` | No | A nickname for the data passed in, used inside the block |
| `b:include` | `name` | Yes | The `id` of the block to show. It must be in the same widget |
| `b:include` | `data` | No | The data to pass to the block. It becomes the block's `var` |
| `b:include` | `cond` | No | Only include when this condition is true |

Rules:

- Blocks other than `main` do **not** show by themselves. You must call them with `b:include`.
- An include can only call blocks in the **same widget**. This is why this theme keeps its headers and footers inside the Blog widget: they can then share the `menuLinks` and `pageLinks` blocks.
- The default Blog widget has standard blocks such as `main`, `post`, `nextprev` and `comments`. This theme defines its own blocks: `main`, `catFooter`, `pageLinks` and `defaultFooter`.
- You can also include the whole blog data with `<b:include data='blog' name='all-head-content'/>` in the head.

## D7. Data output (`<data:...>`)

Prints a piece of information. Written `<data:name/>` or `<data:name1.name2/>` (the second form reaches inside a group, for example `<data:post.title/>`).

```xml
<data:blog.title/>        prints the blog title
<data:post.title/>        prints the title of the current post
```

## D8. Loops (`<b:loop>`)

Repeats content once for each item in a list.

```xml
<b:loop var='i' index='n' values='data:posts'>
  <h2><data:i.title/></h2>
</b:loop>
```

| Attribute | Required? | Meaning |
|-----------|-----------|---------|
| `var` | Yes | A nickname for the current item. Choose any name |
| `values` | Yes | The list to go through, such as `data:posts` or `data:post.labels` |
| `index` | No | A counter. Starts at **0**: 0, 1, 2... |

You can also loop over a range of numbers (inclusive):

```xml
<b:loop var='i' values='1 to 3'> <li><data:i/></li> </b:loop>
```

This theme uses `index` to find the **first** label of a post (`index == 0`), which picks the category header and footer.

## D9. Conditions: `b:if`, `b:elseif`, `b:else`

```xml
<b:if cond='data:blog.pageType == "item"'>
  ...shown on post pages...
<b:elseif cond='data:blog.pageType == "static_page"'/>
  ...shown on Blogger pages...
<b:else/>
  ...shown on everything else...
</b:if>
```

- `b:elseif` and `b:else` are optional. The closing `</b:if>` is always required.
- A true/false data item can be used by itself, for example `cond='data:post.allowComments'`.

### Operators you can use inside `cond='...'`

| Operator | Meaning | Example |
|----------|---------|---------|
| `==` | equals | `data:blog.pageType == "item"` |
| `!=` | not equal | `data:blog.pageType != "item"` |
| `and` | both must be true | `data:blog.pageType == "index" and not data:blog.searchLabel` |
| `or` | either is true | `data:a == 1 or data:b == 2` |
| `not` | opposite | `not data:blog.searchLabel` |
| `&lt;` `&gt;` | less than, greater than (in XML you must write them like this) | `data:index &lt; 10` |
| `in { }` | is one of | `data:blog.pageType in {"static_page", "item"}` |
| `contains` | list contains | `{"static_page", "item"} contains data:blog.pageType` |

## D10. Other logic tags

| Tag | What it does | Example |
|-----|--------------|---------|
| `b:switch` + `b:case` + `b:default` | Like many `elseif`s without repeating the name | See below |
| `b:with` | Stores a calculated value for the tags inside it | `<b:with var='x' value='data:a + data:b'> ... </b:with>` |
| `b:eval` | Prints the result of a longer expression | `<b:eval expr='data:post.labels[0].url'/>` |
| `b:comment` | A note that Blogger removes | `<b:comment>note</b:comment>` |

```xml
<b:switch var='data:blog.pageType'>
  <b:case value="static_page"/> <h1>Page</h1>
  <b:case value="item"/>        <h1>Post</h1>
  <b:default/>                  <h2>Blog Posts</h2>
</b:switch>
```

`b:with` note: the nickname only exists for the tags inside it.

## D11. Attribute expressions (`expr:`)

Put `expr:` in front of an attribute name to set it from data.

| Example | Meaning |
|---------|---------|
| `<a expr:href='data:blog.homepageUrl'>Home</a>` | A link to the homepage |
| `<a expr:href='data:blog.homepageUrl + "search/label/News"'>News</a>` | `+` joins words together. This is how the category links are built |
| `<a expr:class='data:post.allowComments ? "yes" : "no"'>` | The `? :` form picks the first value if true, the second if false |
| `<div expr:id='data:widget.instanceId + "_box"'>` | Unique ids for widgets |

A normal `href='...'` (without `expr:`) is plain text and does not read data.

## D12. Data tags: globally available (`data:blog.*`)

These work anywhere in the theme, including outside widgets.

| Data | Meaning |
|------|---------|
| `data:blog.title` | The blog's title |
| `data:blog.pageType` | The kind of page. Official values: `item` (post), `archive`, `index` (home, label and search lists). Blogger also uses `static_page` (a page made in Blogger Pages) and `error_page` (404) |
| `data:blog.url` | Address of the current page |
| `data:blog.homepageUrl` | The blog's homepage address (ends with `/`) |
| `data:blog.pageTitle` | Title of the current page |
| `data:blog.encoding` | Text encoding, for example UTF-8 |
| `data:blog.languageDirection` | `ltr` or `rtl` |
| `data:blog.feedLinks` | Feed links for the head |
| `data:blog.searchLabel` **(seen in real themes)** | The label being viewed on a category page. Empty elsewhere. This theme uses it for category pages |
| `data:blog.searchQuery` **(seen in real themes)** | The search words, on search result pages |
| `data:blog.isMobile` **(seen in real themes)** | True on phones |
| `data:blog.canonicalUrl`, `data:blog.metaDescription`, `data:blog.locale`, `data:blog.blogId` **(seen in real themes)** | Extra blog details |

## D13. Data tags: Blog Posts widget

Available inside the `Blog` widget.

**Page-level items**

| Data | Meaning |
|------|---------|
| `data:posts` | The list of posts on this page |
| `data:olderPageUrl`, `data:olderPageTitle` | Link and title for the older-posts page |
| `data:newerPageUrl`, `data:newerPageTitle` | Link and title for the newer-posts page |
| `data:feedLinks` | Feeds for this page. Each has `url`, `name`, `feedType`, `mimeType` |
| `data:commentLabel` | Word for comments, for example "comments" |
| `data:authorLabel` | Word for the author, for example "posted by" |
| `data:timestampLabel` | Word for the time, for example "posted at" |
| `data:postLabelsLabel` | Word that introduces the label list |
| `data:backlinksLabel` | Word that describes backlinks |

**Each post (`data:post.*` inside a loop)**

| Data | Meaning |
|------|---------|
| `title` | Post title |
| `body` | Full post content |
| `snippet` **(seen in real themes)** | Short preview text. This theme uses it on cards |
| `url` | Permanent link to the post |
| `id` | Post number |
| `author` | Author's display name |
| `dateHeader` | The date, only on the first post of each day |
| `timestamp` | The post's time (every post has one) |
| `labels` | List of labels (see below) |
| `allowComments` | True if comments are allowed |
| `numComments` | Number of comments |
| `comments` | List of comments, on post pages only |
| `showBacklinks`, `numBacklinks` | Backlink settings and count |
| `addCommentUrl` | Address of the "add a comment" form |
| `emailPostUrl` | Address of the "email this post" form |
| `editUrl` | Address of the edit form |
| `feedLinks` | Feeds for this post, such as its comments feed |

**Each label (`data:label.*` inside a labels loop)**

| Data | Meaning |
|------|---------|
| `name` | The label text |
| `url` | Page listing all posts with that label |
| `isLast` | True for the last label (handy for commas) |

**Each comment**

| Data | Meaning |
|------|---------|
| `id`, `body`, `timestamp` | Comment number, text, time |
| `author` | Name, or "Anonymous" |
| `authorUrl` | Author's profile link |
| `deleteUrl` | Link to delete the comment |
| `isDeleted` | True if deleted |

## D14. Data tags: other widgets

| Widget | Data items |
|--------|------------|
| **Header** | `title`, `description` |
| **Blog Archive** | `title`, `style` (`MENU`, `FLAT` or `HIERARCHY`), `data` (list; each has `name`, `url`, `post-count`) |
| **Profile (one author)** | `title`, `userUrl`, `location`, `aboutme`, `displayname`, `photo` (with `url`, `width`, `height`, `alt`) |
| **Profile (team blog)** | `title`, `authors` (list; each has `displayname`, `userURL`). Use `data:team == "true"` to tell the two cases apart |
| **Text / HTML / JavaScript** | `title`, `content` |
| **Feed** | `title`, `feedUrl` |
| **Picture** | `title`, `sourceUrl`, `width`, `height`, `caption` |
| **Labels** | `title`, `labels` (list; each has `name`, `count`, `url`) |
| **List** | `title`, `items` |
| **Link List** | `title`, `links` (list; each has `name`, `target`) |
| **Logo** | `fullButton` (address of the Blogger button) |
| **Page List** (seen in Blogger's own markup) | `title`, `links` (each has `title`, `href`, `isCurrentPage`), `mobile` |

## D15. Page types at a glance

| `data:blog.pageType` | When | In this theme |
|----------------------|------|---------------|
| `index` | Home page, label (category) pages, search results | Home shows "Latest Posts". If `data:blog.searchLabel` has a value, it is a category page |
| `item` | A single post | Full post, with the header and footer of its first label |
| `static_page` | A page created in Blogger's Pages menu | Simple page. Optional. The theme's built-in pages do not need it |
| `archive` | A month or year archive | Shown as post cards with the plain header and footer |
| `error_page` | "Page not found" | No posts, plain header and footer |

## D16. How this theme uses each tag

| Where in the theme | Tags used | Purpose |
|--------------------|-----------|---------|
| `<html ...>` | `b:version`, `expr:dir`, `xmlns:*` | Declares it as a Blogger theme |
| `<head>` | `all-head-content`, `b:skin`, `data:blog.pageTitle` | Required head content and CSS |
| Menu links (inside every header) | `expr:href`, `data:blog.homepageUrl` | Builds the category and extra page links |
| `<b:section id='main'>` | `b:section` | The area that holds the posts widget |
| `<b:widget ... type='Blog'>` | `b:widget` | The posts and everything inside |
| `<b:includable id='main'>` | `b:includable` | Page layout: header picker, boxes, posts, extra pages, footer picker |
| Post list | `b:loop values='data:posts'` | One card per post |
| Page type checks | `b:if`, `b:elseif`, `b:else`, `data:blog.pageType` | Different layout for home, category, post |
| Category title | `data:blog.searchLabel` | "Category: News" |
| Pager | `data:newerPageUrl`, `data:olderPageUrl` | Newer and Older links |
| Footer picker | `b:loop index='li'`, `data:li == 0`, `b:include data='label'` | Uses the first label of a post |
| Header picker and footer picker | `b:loop index='hi'` and `index='li'`, `data:li == 0`, `b:include data='label'` | Use the first label of a post, or the label being viewed on a category page |
| `catHeader`, `defaultHeader`, `menuLinks` | `b:includable`, `b:include`, `data:label.name` | One header per category, one plain header, and the menu they share |
| `catFooter` | `b:includable var='label'`, `data:label.name` | One footer per category, in one place |
| `pageLinks`, `defaultFooter` | `b:includable`, `b:include` | Reused page links and the plain footer |
| Extra pages | `section` tags with `id`, plain CSS `:target`, a small script | Built-in About, Contact and other pages |

## D17. Quick copy-and-use snippets

**Show something on the Home page only**

```xml
<b:if cond='data:blog.pageType == "index" and not data:blog.searchLabel'>
  ...your HTML...
</b:if>
```

**Show something on one category page only (for example News)**

```xml
<b:if cond='data:blog.searchLabel == "News"'>
  ...your HTML...
</b:if>
```

**Show something on post pages only**

```xml
<b:if cond='data:blog.pageType == "item"'>
  ...your HTML...
</b:if>
```

**Show the first label of a post (inside a post loop)**

```xml
<b:eval expr='data:post.labels[0].name'/>
```

**Show only the first 5 posts (inside a post loop)**

```xml
<b:loop index='n' values='data:posts' var='post'>
  <b:if cond='data:n &lt; 5'> ...post... </b:if>
</b:loop>
```

**Link to a category**

```xml
<a expr:href='data:blog.homepageUrl + "search/label/Sports"'>Sports</a>
```

## D18. Sources

This reference was built from Blogger's Help pages:

- Widget Tags for Layouts: https://support.google.com/blogger/answer/46995
- Layouts Data Tags: https://support.google.com/blogger/answer/47270
- Page elements tags for layouts: https://support.google.com/blogger/answer/46888
- Customize CSS tags for layouts: https://support.google.com/blogger/answer/46871

Blogger can change over time. If something here no longer works, check these pages.

## License

Free to use and change for your own blog.
