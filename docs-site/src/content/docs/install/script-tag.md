---
title: Script tag, works on any site
description: Install LeFlux on a plain HTML or static website with one async script, check the site's domain, and verify the chat widget appears.
---

Use this script after you have added your site in the LeFlux dashboard and confirmed its domain. You can paste it into plain HTML, or into any site builder that lets you add custom code.

## The snippet

```html
<script src="https://leflux.ai/embed.js" async></script>
```

The snippet has no token or API key. The widget identifies your site from the domain in your dashboard settings, so the domain must be set up there before the widget will run.

LeFlux checks the page's domain against the sites you registered. Pages on a domain that is not registered do not get the widget.

## Where to paste it

| HTML location           | When to pick                                                                 |
|-------------------------|------------------------------------------------------------------------------|
| Right before `</body>`  | Recommended. The page content loads first and nothing waits on the script.   |
| `<head>`                | Works too, if your page needs the widget to start as early as possible.      |

## Verifying it works

After you paste the snippet and reload:

1. The launcher button appears in the corner you chose (bottom right by default).
2. Click the launcher. The chat opens.
3. If nothing appears, see [Widget not loading](/docs/troubleshoot/not-loading/).

## Separate environments

Create one site for your live domain and another for a staging domain, so test conversations do not mix with live ones. Each site has its own settings and crawled pages. The same snippet works on both, because the widget picks the site from the domain it runs on.

## Local testing

Localhost is not a registered domain, so the widget will not connect to a live site from `localhost`. For visual testing without a registered site, add `data-preview="true"` to the script tag. The widget then runs in preview mode and does not contact the server.

```html
<script src="https://leflux.ai/embed.js" data-preview="true" async></script>
```

## Next platform

- [WordPress](/docs/install/wordpress/)
- [Shopify](/docs/install/shopify/)
- [Webflow / Framer](/docs/install/webflow-framer/)
- [React / Next.js](/docs/install/react-nextjs/)
- [Custom (Vue / Angular / Svelte / vanilla SPA)](/docs/install/custom/)
