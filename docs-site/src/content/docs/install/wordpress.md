---
title: WordPress
description: Install LeFlux on a WordPress site without editing a theme that updates often.
---

There are three ways to add the snippet to WordPress. The first is the easiest and survives theme updates.

```html
<script src="https://leflux.ai/embed.js" async></script>
```

## Option A: header and footer plugin (recommended)

1. Install a header and footer plugin, such as **WPCode**.
2. Open its header and footer settings.
3. Paste the snippet into the **Footer** section.
4. Save, then open your site in a private window to check the launcher.

Plugin menus change, so use the footer or "scripts in body" field of whichever plugin you choose.

## Option B: theme file

Use this only with a child theme, or a theme you will not update.

1. Open **Appearance → Theme File Editor**.
2. Open `footer.php`.
3. Paste the snippet right before `</body>`.
4. Save the file.

A normal theme update replaces this edit.

## Caching

If you use a page cache (WP Rocket, LiteSpeed Cache, W3 Total Cache, WP Super Cache), clear it after you add the snippet. If the cache plugin combines or defers scripts, exclude `https://leflux.ai/embed.js` from that setting.

## Verifying it works

1. Open your site in a private window and wait for the launcher.
2. If it does not appear, see [Widget not loading](/docs/troubleshoot/not-loading/).

The most common cause is a domain that is not set up for this site. Check the site's primary domain in your LeFlux dashboard (Settings → Primary domain). The `www` and bare forms of a domain count as the same site.

## Multilingual sites

You do not need a separate snippet for each language. The widget answers in the language the visitor writes in.
