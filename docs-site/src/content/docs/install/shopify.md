---
title: Shopify
description: Install LeFlux on a Shopify store by adding the script to your theme.
---

The direct route is to add the script to your theme's `theme.liquid` file. It works on any theme.

## Step-by-step

1. Shopify admin → **Online Store → Themes**.
2. On your live theme, choose **Actions → Edit code**.
3. Open **`layout/theme.liquid`**.
4. Find `</body>` and paste this line directly above it:

   ```html
   <script src="https://leflux.ai/embed.js" async></script>
   ```

5. Click **Save**.

Shopify's menu labels can change over time. If they differ, look for the theme code editor and the `theme.liquid` layout file.

## What the widget does on the store

The widget can open product pages, use quantity and variant pickers, and add items to the cart. It runs in the visitor's browser, so it works from the page the visitor is looking at. For cart actions it uses Shopify's standard cart endpoints (`/cart.js` and `/cart/add.js`) on the same store.

## Checkout

The widget is meant for the storefront. Test on product, collection, and cart pages. Whether it appears on checkout depends on your Shopify plan and the checkout settings you have, so check it on your own store.

## Verifying it works

1. Open your store in a private (incognito) window.
2. The launcher should appear in your chosen corner.
3. Ask for something in your catalogue, such as "show me your bestsellers", and check that the reply and any navigation match your store.

If the launcher does not appear, see [Widget not loading](/docs/troubleshoot/not-loading/).
