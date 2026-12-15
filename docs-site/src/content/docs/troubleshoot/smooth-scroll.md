---
title: Smooth-scroll libraries (Lenis, GSAP)
description: When your site's smooth-scroll library scrolls the page instead of the chat.
---

Smooth-scroll libraries such as Lenis, GSAP ScrollSmoother, and locomotive-scroll take over the mouse wheel for the whole page. Without a fix, wheel scrolling inside the chat can move the page behind it instead.

## What the widget does

When it starts, the widget:

1. Marks its container with `data-lenis-prevent` and `data-lenis-prevent-wheel`. Lenis reads these attributes and leaves wheel events inside that container alone.
2. Adds a window-level wheel listener that stops wheel events inside the chat from reaching other listeners. The chat still scrolls normally.

In most cases this is enough. If it is not, try the fixes below.

## Fix 1: tell the library to skip the chat

For Lenis, pass a `prevent` function:

```js
const lenis = new Lenis({
  prevent: (node) => node.closest && node.closest('#ai-chat-widget-container'),
});
```

Other libraries have a similar exclude option. Check their documentation.

## Fix 2: stop the chat from passing scroll to the page

While the chat is open, stop smooth scrolling and start it again when the chat closes. This needs your smooth-scroll instance to be available on `window`:

```js
window.addEventListener('leflux:open', () => window.lenis?.stop());
window.addEventListener('leflux:close', () => window.lenis?.start());
```

## Fix 3: check for overridden overscroll rules

The chat's scrolling areas already set `overscroll-behavior: contain`. If your site's CSS overrides it on a parent of the chat, the scroll can pass through to the page. Remove that override for the chat container.

## Touch devices

On phones, the chat uses the device's own scrolling. Check that your page's CSS does not turn off momentum scrolling on the chat container, and that your meta viewport tag matches your layout.

## Check the fix

Open the developer console on your page and run:

```js
const host = document.getElementById('ai-chat-widget-container');
const messages = host.shadowRoot.getElementById('chat-messages');
setInterval(() => console.log('page:', window.scrollY, 'chat:', messages.scrollTop), 500);
```

Open the chat, then scroll with the wheel inside it. The chat value should change and the page value should stay the same. If the page moves, try Fix 1 or Fix 2.
