# Lab for Healthcare Engineering website

Plain HTML and CSS, with no build step. The design is fixed in one file
(style.css). Updating content never touches the design.

## Which file to edit

| To change... | Edit | How |
|---|---|---|
| Publications, theses, teams on the home page | `lab-data.js` | Copy a line, paste it, change the text. The page sorts, counts and draws the charts itself. |
| Workshops, courses, datasets, degrees, about | that page's `.html` | Copy an existing card or list item (`<li>…</li>`, `<article class="wcard">…</article>`) and change the text. |
| "Last updated" date | top of the page's `.html` | Search for "Last updated". |
| Colours | top of `style.css`, the "DESIGN SETTINGS" block | Change one value; every page follows. `--brand` is the menu bar, `--b-bg` the light blue banners. |

## Adding a new page
1. Copy `_template.html` and rename it, for example `news.html`.
2. Replace the placeholder title, text and links.
3. Add it to the top menu: in every page, find `<nav class="site"` and add
   `<a href="news.html">News</a>` next to the others.
`_template.html` itself can stay in the repository; it isn't linked anywhere.

## Publish on GitHub Pages
1. Copy every file in this folder into the repository that serves your
   github.io site, replacing the old files.
2. Keep `PrintMedia.htm` from the old site, because about.html links to it.
3. Commit and push. In the repository's Settings > Pages, the source should be
   the branch and folder that holds index.html.
