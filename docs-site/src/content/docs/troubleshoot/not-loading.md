---
title: Widget not loading
description: Checklist for when the chat launcher does not appear on your site.
---

Paste the snippet, reload, and nothing shows up? Work through these checks in order.

## 1. Is the script on the page?

Open the developer tools, go to the Network tab, and filter for `leflux`.

- **No `embed.js` request.** The script tag is not in the page. View the page source and confirm the `<script src="https://leflux.ai/embed.js">` tag is there.
- **`embed.js` loads but nothing else does.** The site's domain is not set up in LeFlux. Open the `session/init` request. A `host_not_registered` error means the domain is missing from your site's settings. Check the site's primary domain under **Settings → Primary domain**.

## 2. Check the console for errors

The widget stays quiet on live sites. To see its log lines while you debug, add `data-debug="true"` to the script tag. Remove it when you are done.

```html
<script src="https://leflux.ai/embed.js" data-debug="true" async></script>
```

Look for red errors. Common ones:

- **A request to leflux.ai is blocked.** A firewall, proxy, or privacy extension is stopping the request. Allow `leflux.ai`.
- **A Content Security Policy error.** Your site's CSP blocks the script or the connection. See [Security model](/docs/advanced/security/#csp-compatibility).
- **Other errors that mention the widget.** Email support at ishaquehassan@digitalhire.com with the full message.

## 3. The launcher is there but hidden

In the Elements panel, search for `ai-chat-widget-container`.

- **Not found.** The widget did not start. Go back to steps 1 and 2.
- **Found.** The widget started, but something hides it. Common causes:
  - A host CSS rule hides it, such as a print stylesheet or a `display: none !important` rule. Check the computed styles.
  - A parent element has a `transform` or `filter` style. That can pin the widget to the parent instead of the window. See [Conflicts with host CSS](/docs/troubleshoot/css-conflicts/).
  - Another element sits above it with a very high `z-index`.

## 4. Check the exact domain

The domain must match the one in your site settings. Watch for these:

- `www.acme.com` and `acme.com` are treated as the same site.
- A subdomain such as `app.acme.com` is served by the site registered for `acme.com`, if no other site claims it.
- Testing from `localhost` does not connect to a live site. Use [preview mode](/docs/install/script-tag/#local-testing) for visual checks.

## 5. Clear the cache

The browser may have kept an older copy of the page. Reload without the cache: Ctrl+Shift+R on Windows and Linux, or Cmd+Shift+R on Mac. If you use a CDN, purge the cached copy of the page.

## 6. Check for duplicate snippets

If the snippet is on the page twice, the second copy does nothing. In the Elements panel, search for `ai-chat-widget-container`. You should see one. If you see more, remove the extra snippet.

## 7. Check mobile

If the launcher shows on desktop but not on a phone, try a different corner in **Settings → Launcher**. Some mobile data-saver modes also block third-party scripts. Test in the normal browser mode.

## 8. Still broken

Email ishaquehassan@digitalhire.com with:

- Your domain
- Your browser and its version
- The full console output
- A screenshot of the Network tab showing the status of the `embed.js` and `leflux-agent.js` requests
- The part of the page source that contains the snippet
