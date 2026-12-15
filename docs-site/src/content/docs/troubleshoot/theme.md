---
title: Theme and colour issues
description: When the widget's colours do not match what you set, and how to check why.
---

The most common report is "I set the colour to blue, but the widget is still orange." The colour the widget uses comes from one of these sources, in this order:

1. **Your setting.** Set the colour in the site's **Settings → Look**. This wins over everything else.
2. **The colour found on your site.** The crawler samples the main colour from your pages and uses it when you have not set one.
3. **The LeFlux default.** If neither is set, the widget uses its default orange, `#F14E0A`.

## Check the saved colour

1. Open the site's **Settings → Look**.
2. Confirm the colour shown is the one you expect, then save again.
3. Reload your page. The widget reads the saved colour when it starts.

If the value does not stick, check the browser console for an error when you save, and try again.

## Colour detected from your site is wrong

The crawler picks the most common brand-like colour on your pages. Large dark or grey areas can make it pick the wrong colour. Set the colour in **Settings → Look** to override it.

## Dark or light theme is wrong

The widget chooses a dark or light look from your page's background colour. A near-white page gets the light look, and a near-black page gets the dark look. If the wrong look appears, check the background colour of your page's body.

## Your site's CSS changes the widget

The widget is inside a shadow root, so most of your CSS cannot reach it. A rule that targets `#ai-chat-widget-container` directly, or sets an inline style on it, can still change it. Search your CSS and templates for that selector and remove it. See [Conflicts with host CSS](/docs/troubleshoot/css-conflicts/).

## Changes not showing

After you save a new colour, a visitor who already has the page open keeps the old colour until they reload. Reload your own page to see the change.

## Different colours on different pages

Not supported. The widget uses one look for the whole site.
