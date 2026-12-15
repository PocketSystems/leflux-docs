---
title: SPA route changes
description: When the widget does not pick up page changes in a single-page app.
---

The widget follows page changes made with the browser's History API (`pushState`, `replaceState`) and with the back and forward buttons. It also follows hash changes. When it sees a change, it reads the new page again and keeps the conversation going.

## Route changes that are full page loads

A link that sets `window.location.href` or calls `window.location.assign()` loads a new page. The widget starts again on the new page, and the conversation continues from the saved session. Nothing needs to be detected in this case.

## Your router does not use the History API

Some older routers change the page without the History API. After the page has finished changing, ask the widget to read the page again:

```js
window.LeFlux?.reindex();
```

## Your code replaces the History API methods

Analytics and other tools sometimes replace `history.pushState` after the widget has loaded. That can stop the widget from seeing route changes. After each route change in your code, call the reindex method above.

## Reading the page too early

The widget reads the page when the route changes. If your new page loads its content after a delay, the widget can read the page before the content appears. Call `window.LeFlux?.reindex()` once the content has loaded.

## Checking that it works

1. Open a page on your site, then navigate to another page with an in-app link.
2. Ask the agent about something that only appears on the new page, such as a product or a heading.
3. The answer should match the new page. If it describes the old page, call `window.LeFlux?.reindex()` after the route change.

## Related

- [React and Next.js installation](/docs/install/react-nextjs/)
- [Programmatic API](/docs/advanced/programmatic-api/)
