---
title: Conflicts with host CSS
description: When your site's CSS changes the widget, or the widget affects your layout.
---

The widget draws inside a shadow root, so most of your site's CSS cannot reach it, and the widget's CSS does not reach your page. A few properties still pass through, and those cause most of the issues below.

## Your CSS changing the widget text

Inherited properties such as `color`, `font-family`, and `line-height` pass into the widget from its container. If the widget's text looks wrong, reset them on the container. Try this only if the problem remains:

```css
#ai-chat-widget-container {
  font-family: initial;
  color: initial;
  line-height: initial;
}
```

## Z-index

The widget uses a very high z-index, `2147483646`. An element on your page with `2147483647` can sit above it. Lower that element's z-index.

## Parent elements that change the position

The chat panel uses `position: fixed` to stay on the screen. If a parent of `#ai-chat-widget-container` has a `transform`, `filter`, `will-change: transform`, or `contain: paint` style, the browser pins the panel to that parent instead of the window.

Check the parents in the console:

```js
const host = document.getElementById('ai-chat-widget-container');
let n = host.parentElement;
while (n) {
  const cs = getComputedStyle(n);
  if (cs.transform !== 'none' || cs.filter !== 'none' || cs.willChange !== 'auto' || cs.contain.includes('paint')) {
    console.warn('Parent that changes fixed positioning:', n);
  }
  n = n.parentElement;
}
```

To fix it, move the container to be a direct child of `<body>`:

```js
document.body.appendChild(document.getElementById('ai-chat-widget-container'));
```

## Scrolling the page instead of the chat

Wheel scrolling inside the chat should scroll only the chat. If the page scrolls instead, a smooth-scroll library is taking over the wheel events. See [Smooth-scroll libraries](/docs/troubleshoot/smooth-scroll/).

## Cookie banners and overlays

Cookie banners often sit high on the page and can cover the launcher. Hide the banner while the chat is open, or move the launcher to another corner in **Settings → Launcher**.

## Print styles

Some sites hide everything except the article when printed, which also hides the widget. This is usually fine. To keep the launcher visible in print, add:

```css
@media print {
  #ai-chat-widget-container { display: block !important; }
}
```

## Swipe and touch libraries

If a swipe library on your page stops touch scrolling inside the chat, exclude the chat container from that library.

## Widget styles leaking out

The widget's styles stay inside its shadow root. If your page changes after the widget loads, the cause is usually another script or stylesheet on the page. Check the page's own styles first.
