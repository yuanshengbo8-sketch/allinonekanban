# Bolt SEO paste-in

These files must be **real static files** in the Bolt project `public/` folder. Do not add SPA routes named `/robots.txt` or `/sitemap.xml` — crawlers currently get the login shell instead.

After pasting, **Publish** the Bolt project. Then submit the sitemap in Google Search Console. Indexing usually takes days to weeks.

## 1. Copy these two files into Bolt `public/`

| Local file | Bolt path |
| --- | --- |
| `bolt-seo/public/robots.txt` | `public/robots.txt` |
| `bolt-seo/public/sitemap.xml` | `public/sitemap.xml` |

After publish, these URLs must return plain text / XML, not the React login page:

- https://allinonekanban.com/robots.txt
- https://allinonekanban.com/sitemap.xml

## 2. Put crawlable title and description in `index.html`

In Bolt, open the root `index.html` (the Vite HTML shell, not a React component). Replace the `<head>` title/meta, or add them if missing:

```html
<title>All-in-One Kanban — International Student Academic Dashboard</title>
<meta
  name="description"
  content="Week grid, course cards, and a per-course AI tutor for international students who use Canvas. Try guest mode or sign in at allinonekanban.com."
/>
<link rel="canonical" href="https://allinonekanban.com/" />
<meta property="og:type" content="website" />
<meta property="og:title" content="All-in-One Kanban" />
<meta
  property="og:description"
  content="International student academic dashboard: week grid, course cards, and a per-course AI tutor."
/>
<meta property="og:url" content="https://allinonekanban.com/" />
<meta
  property="og:image"
  content="https://allinonekanban.com/allinone-guide-images/07-week-gantt.png"
/>
```

Keep a visible fallback in the HTML body (even a short heading) so a crawler that does not run JavaScript still sees “All-in-One Kanban”, not only `Loading…`.

## 3. Google Search Console

1. Open [Google Search Console](https://search.google.com/search-console).
2. Add property: **Domain** `allinonekanban.com` (DNS TXT) or **URL prefix** `https://allinonekanban.com/`.
3. After verification, open **Sitemaps** and submit: `https://allinonekanban.com/sitemap.xml`
4. Use **URL Inspection** on `https://allinonekanban.com/` and request indexing.

Do **not** point the `allinonekanban.com` DNS at GitHub Pages. The production app stays on Bolt.
