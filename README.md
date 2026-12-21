# Anubis Theme for Hugo [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

Anubis is a simple minimalist theme for [Hugo blog engine](https://gohugo.io/).
[Demo](https://anubis.mitrich.me)

![Anubis Screenshot](https://raw.githubusercontent.com/elibroftw/hugo-theme-anubis/master/images/screenshot.png)

## Features

- Dark mode (automatic or by switcher)
- Client-side search ([read this](#search))
- Knowledge Graph. Just add `({{< blog-graph >}}` to `content/graph.md` and then add the page to your hugo config file.
- Offline support via Progressive Web App
  - You must create `manifest.json` in your static directory
  - You must create `index.sw.js` in your layouts directory
  - You must add sw as a custom outputFormat in your site's `hugo.toml`
  - See [elibroftw/blog.elijahlopez.ca](https://github.com/elibroftw/blog.elijahlopez.ca) for an in practice example
- Pagination
- Multiple taxonomies: tags, categories, authors
- Multiple sections: posts, notes, etc with customization
- Archive
- Table of Contents
- Open Graph and Twitter Cards support
- Mobile support
- Social icons
- Google Analytics
- Umami Analytics
- Comment systems: Disqus, ISSO, Utteranc.es, GraphComment, Giscus
- RSS feeds
- Related posts (Read Next section)
- Deploy via Netlify (config included in example site)
- Hiding posts from the RSS feed
- Hidden posts (available only by link)
- Translations (en, ru, fr, pl)
- Custom CSS/JS
- Multilingual mode
- Robots.txt
- Favorite posts
- Optional featured posts page
- Pagination on post single page
- Optional "Read more" link
- webmentions

## Installation

You need to install an extended version of Hugo to run this theme.

### As Hugo Module (easier and recommended)

Initiate a `hugo` module system from your project's root directory

```sh
hugo mod init github.com/<your_user>/<your_project>
```

Add the following to your `config.toml` or `config.yaml`

```toml
theme =  ["github.com/elibroftw/hugo-theme-anubis"]
```

### As Git Submodule

Inside the folder of your Hugo site run:

    git submodule add https://github.com/elibroftw/hugo-theme-anubis.git themes/anubis

For more information read the official [setup guide](https://gohugo.io/overview/installing/) of Hugo.

## Getting started

After installing the theme successfully it requires a just a few more steps to get your site running.

### Update config file

If you have toml config (which is by default), you should rename it to config.yaml or adapt this config for toml syntax.

Example of config.yaml:

```yaml
languageCode: "en-us"
baseUrl: ""
title: "Anubis"
theme: "anubis"
paginate: 10
disqusShortname: "yourdiscussshortname"
googleAnalytics: "G-12345"
enableRobotsTXT: true

menu:
  main:
  - identifier: archive
    name: Archive
    title: Archive
    url: /posts/
    weight: 0

params:
  author: "John Doe"
  email: mail@example.org # used for microformats
  avatar: "/images/me.png" # used for microformats
  description: ""
  # rybbitAnalytics: "https://ryb.domain.ca/api/script.js"
  # Uncomment if you need this
  # images:
  #   - images/og-featured.png # relative path to "static" directory, this will be shown in Twitter cards
  # customCSS:
  #   - css/my.css # relative path to "assets" directory (don't use main.css filename)
  # customJS:
  #   - js/main.js # relative path to "assets" directory
  dateFormat: "2006-01-02"
  showUpdatedDateLabel: false # show "Updated <date>" instead of just "<date>"
  paginationSinglePost: true
  style: light-without-switcher
  mainSections: [ "posts" ] # which sections should be on index/main page
  sectionsWithFullContentOnListPage: [ "notes" ] # for which sections content should be displayed on list pages
  readMore: false # show read more button
  readNextPosts: 5  # show 5 related posts, 0 by default
  # featured: # optional featured posts page, see "Featured" below
  #   - posts/my-featured-post
  disableSummary: false
  toc: true # display Table of Contents
  tocWordCount: 300 # ...when a post is longer than 300 words
  copyCodeButton: true # true by default
  rssAsSocialIcon: true
  search: true # enable client-side search, see the "Search" section under Feature Settings
  mathjax: false # https://www.mathjax.org/
  # utteranc.es support
  utterancesRepo: ""  # mandatory
  utterancesTheme: "" # optional
  utterancesIssue: "" # optional
  utterancesLabel: "" # optional
  # isso support
  isso:
    enabled: true # mandatory
    data: "https://comments.example.com/" # mandatory
    jsLocation: "https://comments.example.com/js/embed.min.js" # mandatory
    css: true # optional
    lang: "de" # optional
    replyToSelf: true # mandatory
    requireAuthor: true # mandatory
    requireEmail: true # mandatory
    id: "thread-id" # optional
    avatar: true # optional
    avatar-bg: "#f0f0f0" # optional
    feed: false # optional
  UmamiAnalytics:
    enabled: true # mandatory
    dnt: true # optional
    id: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" # mandatory
    datacache: false # optional
    url: "https://abc.example.com/umami.js" # mandatory
  graphcommentId: ""

  # giscus support (all mandatory) See https://giscus.app under the Configuration section
  GiscusRepo: "elibroftw/blog.elijahlopez.ca"
  GiscusRepoId: "R_kgDOGiL7hg"
  GiscusCategory: "General"
  GiscusCategoryId: "DIC_kwDOGiL7hs4Cer6e"
  GiscusLazyLoad: false # optional

  webmentions:
    url: https://yourdomain.com/webemntions/receive
    login: hugo-theme-anubis
    pingback: true
  social:
  - id: github
    name: gohugoio
#  - id: hugo
#    url: "https://gohugo.io/"
#    icon: "hugo"

staticDir:
  - static
  - themes/anubis/static

markup:
  highlight:
    style: native
  goldmark:
    renderer:
      unsafe: true # enable raw HTML in Markdown
```

### Check your site

In order to see your site in action, run Hugo's built-in local server.

`$ hugo server`

Now enter [`localhost:1313`](http://localhost:1313/) in the address bar of your browser.

## Feature Settings

### Dark Mode

Customize via `style` param in `params` section of config.
Options:

- `light-without-switcher` - light theme, without switcher (by default)
- `dark-without-switcher` - dark theme, without switcher
- `auto-without-switcher` - theme based on user system settings, without switcher
- `light` - light theme by default, can be switched by user to dark theme and back. Theme settings are saved for user
- `dark` - dark theme by default, can be switched by user to light theme and back. Theme settings are saved for user
- `auto` - theme based on user system settings by default, can be switched by user to dark/light theme. Theme settings are saved for user (by default in example sites)

### Publication and update dates

Anubis supports showing both when a post was first published and when it was
last updated. The front matter convention is:

- `date` — the date the post was last updated. Hugo also uses this value for
  ordering posts (newest first), so bump it whenever you revise a post.
- `publishDate` — the date the post was first published. Leave it unchanged
  when you update the post.

When `publishDate` and `date` fall on different days, the theme shows both
dates (the original date first, then the update date). If they match, or if
`publishDate` is omitted, only a single date is shown. Hugo falls back to
`date` when `publishDate` is not set, so existing posts keep working.

To prefix the update date with the translatable "Updated" label, enable:

```yaml
params:
  showUpdatedDateLabel: true
```

Without it, the dates are displayed as `2021-11-19 · 2025-02-22`. With it,
`2021-11-19 · Updated 2025-02-22`.

### Search

Anubis ships with client-side search — no server, API or third-party service
required. It works on any static host (GitHub Pages, Netlify, Cloudflare
Pages, …).

What you get:

- A search box in the header, between the social icons and the theme
  switcher (on its own full-width row on small screens). Pressing `/`
  anywhere on a page focuses it; pressing `Enter` opens the search page.
- A search page with live results as you type: ranked multi-word matching
  across titles, tags, summaries and full post content, highlighted snippets,
  dates and tags, and shareable `/search/?q=...` URLs.

To enable it, three steps:

1. Turn it on in the `params` section of your config:

    ```yaml
    params:
      search: true
    ```

2. Create the search page with the bundled archetype. This creates
   `content/search.md` with the right `layout: search`; the page is hidden
   from lists and feeds. Any content you add to it renders above the search
   box.

    ```sh
    hugo new search.md
    ```

3. Add the `SearchIndex` output format to your config. This makes Hugo
   generate the search index, `searchindex.json`, at build time:

    ```yaml
    outputFormats:
      SearchIndex:
        mediaType: application/json
        baseName: searchindex
        isPlainText: true
        notAlternative: true

    outputs:
      home:
        - HTML
        - RSS
        - SearchIndex
    ```

- If you use the PWA/offline support, add `/search/` and `searchindex.json`
  to your service worker's precache list so search works offline too.

How it works: at build time Hugo writes `/searchindex.json` containing the
title, URL, date, tags, summary and full plain-text content of every post
in your `mainSections` (hidden and author pages are excluded). The search
page fetches the index once in the browser; all matching, ranking and
rendering happen client-side. The index grows with your content, but most
static hosts serve it gzipped and the browser caches it after the first
visit.

All user-facing strings (placeholder, result counts, error messages) are
translatable — see the `search*` keys in `i18n/`.

### Table of Contents

If `toc` param in `params` section of the config file is set to `true`,
Table of Contents is generated for every post that is at least `tocWordCount`
words long (`0` by default, also belongs to the `params` section of the config).

This behavior can be overridden on per-post basis
by setting `toc` to either `true` or `false` in the front matter of a post.

### Social icons

#### Predefined icons

To add icon from predefined list, add to `params.social` config:

- id of social network
- name for placeholder (usually it's your nickname or login)

Predefined list:

- email
- facebook
- github
- instagram
- linkedin
- mastodon (need full url)
- patreon
- reddit
- snapchat
- soundcloud
- spotify
- telegram
- twitch
- twitter
- vk
- youtube

Example:

```
  - id: github
    name: gohugoio
```

Config like this generate github icon with "<https://github.com/gohugoio>" url.

#### Predefined icons with custom url

To add predefined icon with custom url, add to `params.social` config:

- id of social network
- full url to your network

Example:

```
  - id: github
    url: "https://github.com/gohugoio/hugo"
```

Config like this generate github icon with "<https://github.com/gohugoio/hugo>" url.

#### Custom icons

To add custom icon, add to `params.social` config:

- id of social network/site
- full url to your network/site

Also you need to create directory `static/fa-icons` and add svg icon of your network/site with name equals to `id` from config.

Example:

```
  - id: google
    url: "https://www.google.com/search?q=I'm+lucky"
```

Icon should be "static/fa-icons/google.svg"

If you want font awesome icons, download "Font Awesome For Desktop" and open svg directory.

### Google Analytics

Only works for production environment.

### Multilingual mode

Check config/example usage in [exampleSiteMultilingual](https://github.com/elibroftw/hugo-theme-anubis/tree/master/exampleSiteMultilingual) directory and documentation on [Hugo site](https://gohugo.io/content-management/multilingual/).

### RSS

RSS is available by site url + /index.xml. Also available for specific language, section, taxonomy.
`rssAsSocialIcon` parameter enables rss social icon with link to site current language RSS.

### Robots.txt

Based on environment.
For production — allow all, for other — disallow all.

### Favorite posts

Add `favorite: true` to post front matter. It adds a "★" icon nearby post's title.

### Featured

Feature selected blog posts on a dedicated Featured page. This is entirely
optional: without a `featured` param nothing is rendered, and the home page
is unaffected. (The `highlights` param is also accepted as an alias.)

To create the page, add a content file with the `featured` layout (or run
`hugo new featured.md` if your site uses the bundled archetype):

```markdown
---
title: "Featured"
summary: "Featured posts from the blog."
layout: featured
---
```

Then add a link to it in your menu, for example:

```yaml
menu:
  main:
    - identifier: featured
      name: Featured
      title: Featured
      url: /featured/
      weight: 0
```

Finally, add a `featured` list to the `params` section of your config. Each
entry can be a page path relative to `content/` (with or without `.md`), a
post slug, or a map with a `page` reference and optional overrides:

```yaml
params:
  featured:
    - posts/my-featured-post
    - slug: another-post
      label: "Editor's Pick"
      title: "A custom title for the card"
      summary: "A custom summary shown instead of the post summary."
      image: "/images/featured.webp"
```

- `page` / `path` / `slug` / `ref` identifies the post. A plain string entry
  works the same as `page`.
- `label` adds a small badge above the title (e.g. `Editor's Pick`).
- `title`, `summary`, and `image` override the values taken from the post.
  Without `image`, the post's `featuredImage` or `image` front matter param
  is used if set.
- Hidden posts can be featured too, since entries are chosen explicitly.
- Entries that do not match a page are skipped with a build warning.

Featured posts remain in the regular chronological post list as well.

### Related posts (Read Next section)

Based on `readNextPosts` config parameter. Check [this article](https://gohugo.io/content-management/related/#configure-related-content) for configuration details.

### Hiding posts from RSS

Add `disableFeed: true` to post front matter.

### Make post available only by link

Add `hidden: true` to post front matter. Post also is not available in RSS feed.

### Pagination on post single page

Enabled by `paginationSinglePost` param in `params` section of config.

### Webmentions

To provide webmention support you can **either** specify your webmention.io username with `login: webmentionusername` **or** specify a link to your custom webmention endpoint with `url: https://yourdomain.com/webemntions/receive`.
If you use webmention.io you can also enable pingback with `pingback: true`

### Disabling comments per-page basis

Add `disableComments: true` to post front matter.

## Giscus Configuration

Go to [https://giscus.app/](giscus.app) and start the configuration section. When adding the giscus app, limit it to your blog's repository.

I recommend using General and not Announcements for the discussion.

## Custom shortcodes

### Video (for local videofiles)

Example: `{{< video src="/media/movie.mp4" type="video/mp4" preload="auto" caption="Some caption" alt="Some alt" >}}`

## License

MIT

© Dmitry Kolosov
2020
