---
title: Webflow / Framer
description: Install LeFlux on a Webflow or Framer site through the custom code settings.
---

Webflow and Framer both let you add custom code to every page. Paste the same script in each.

```html
<script src="https://leflux.ai/embed.js" async></script>
```

## Webflow

1. Open your project and go to **Project Settings → Custom Code**.
2. Paste the script into **Footer Code**.
3. Save, then publish the site.

Custom code only runs on published pages, not in the Designer preview. Check the widget on your published domain.

## Framer

1. Open your project and go to **Site Settings → Custom Code**.
2. Paste the script into **End of `<body>` tag**.
3. Save, then publish the site.

Menu names can change in either tool. The label to look for is "custom code" or "end of body".

## Verifying it works

1. Open the published site in a private (incognito) window.
2. The launcher should appear in your chosen corner.
3. If it does not, see [Widget not loading](/docs/troubleshoot/not-loading/).
