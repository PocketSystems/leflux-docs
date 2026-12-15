---
title: Custom integrations
description: Add LeFlux to Vue, Angular, Svelte, other single-page apps, and server-rendered sites with the same script tag.
---

LeFlux works in any site that runs in a browser and lets you add a `<script>` tag. Use the same line everywhere. It needs no token or key, because the widget finds your site from the domain it runs on.

```html
<script src="https://leflux.ai/embed.js" async></script>
```

## Vue

In `index.html`, add the script before `</body>`:

```html
<body>
  <div id="app"></div>
  <script src="https://leflux.ai/embed.js" async></script>
</body>
```

## Angular

In `src/index.html`, add the script before `</body>`:

```html
<body>
  <app-root></app-root>
  <script src="https://leflux.ai/embed.js" async></script>
</body>
```

To load it from code instead, add a script element once, after your app starts:

```ts
export function loadLeflux() {
  if (document.getElementById('leflux-embed')) return;
  const s = document.createElement('script');
  s.id = 'leflux-embed';
  s.src = 'https://leflux.ai/embed.js';
  s.async = true;
  document.body.appendChild(s);
}
```

## Svelte and SvelteKit

In `src/app.html`, add the script before `</body>`:

```html
<body data-sveltekit-preload-data="hover">
  <div style="display: contents">%sveltekit.body%</div>
  <script src="https://leflux.ai/embed.js" async></script>
</body>
```

## Other frameworks

Add the same line to the root HTML template of Astro, Remix, Solid, or Qwik. The widget mounts itself, so it needs no framework setup.

## Server-rendered sites

Add the line to your shared layout template. Common examples:

| Platform | Template file                            |
|----------|------------------------------------------|
| Rails    | `app/views/layouts/application.html.erb` |
| Django   | `templates/base.html`                    |
| Laravel  | `resources/views/layouts/app.blade.php`  |

## Loading after login or consent

If you want the widget to start only after a user action, add the script when that action happens. Listen for the `leflux:ready` event to know when it is up:

```js
window.addEventListener('leflux:ready', () => {
  console.log('LeFlux is ready');
});

function loadLeflux() {
  if (document.getElementById('leflux-embed')) return;
  const s = document.createElement('script');
  s.id = 'leflux-embed';
  s.src = 'https://leflux.ai/embed.js';
  s.async = true;
  document.body.appendChild(s);
}

// Call after login or consent, for example:
loadLeflux();
```

After the widget connects, `window.LeFlux` is available. See [Programmatic API](/docs/advanced/programmatic-api/) for the methods.

## Mobile apps with a web view

A web view can show the chat only when it loads your site from a web address that is registered in your LeFlux dashboard. A page loaded from a local file has no domain that LeFlux can match, so the widget will not start there.
