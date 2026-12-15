---
title: Launcher button
description: The chat button's shape, size, corner, distance from the edge, icon, glow, and the options to hide it or open the chat on load.
---

The launcher is the button visitors tap to open the chat. Set it in **Settings → Launcher**. Changes show up in the preview as you make them, and reach visitors on their next page load.

## Shape

| Option | Look |
|---|---|
| **Sharp** | A square with sharp corners. |
| **Rounded** | A square with rounded corners. |
| **Circle** | A circle. This is the default. |

## Size

| Option | Size |
|---|---|
| **Small** | 52 px |
| **Medium** | 60 px. This is the default. |
| **Large** | 72 px |

## Corner and distance from the edge

Choose the corner the launcher sits in. The default is the bottom right.

Use the X and Y distance to move it away from the edge. The default is 24 px on each side. This helps when your site has its own fixed elements, such as a cookie banner or a sticky bar, near the corner.

## Icon

Pick an icon from the icon library in the dashboard. The default is a chat bubble.

## Glow

The launcher has a soft pulsing glow by default. Turn it off for a plainer look.

## Hide the button

Turn on **Hide the button entirely** to remove the launcher. The chat still loads in the background. Use this when your site has its own "Need help?" button, and open the chat from there:

```js
document.querySelector('#help-button').addEventListener('click', () => {
  window.LeFlux.open();
});
```

To hide the button on one page only, call `window.LeFlux.showLauncher(false)` after the `leflux:ready` event. This does not change the setting in the dashboard, so a page reload shows the saved setting again. See the [JavaScript API](/docs/advanced/programmatic-api/).

## Open the chat on page load

Turn on **Open the chat on page load** to open the chat by itself when the page loads. If a visitor closes it, it stays closed for them on later pages.
