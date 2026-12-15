---
title: Single-page navigation
description: How the widget follows page changes on single-page sites, and how it moves the visitor to another page.
---

Many sites change pages without a full reload. The address changes, and the page content is swapped by the site's own code. This is common on sites built with React, Vue, Angular, Next.js, Nuxt or Svelte.

The widget copes with both kinds of site.

## Following page changes

The widget notices when the address changes without a reload, whether through the browser's history or a change to the part of the address after `#`. Each time, it looks at the page again, so the agent sees the new content.

## Moving the visitor

When the agent needs to move to another page on your site, the widget decides how to do it:

- If your site is a single-page app the widget recognises, it moves inside the app, so the chat and the conversation stay as they are.
- If the move inside the app does not change the page, the widget falls back to loading the page normally.
- If the link goes to another site, or your site is not a recognised single-page app, the page loads normally.

The chat keeps the conversation when the visitor moves, so the agent can continue the task on the new page. See [Session persistence](/docs/features/sessions/).

## Smooth scrolling

Smooth-scrolling libraries, such as Lenis, are recognised. The chat panel scrolls on its own, so the page's smooth scrolling does not affect it.

## If something does not work

See [Single-page routes](/docs/troubleshoot/spa-routes/) and [Smooth scrolling](/docs/troubleshoot/smooth-scroll/).
