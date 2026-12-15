---
title: React / Next.js
description: Install LeFlux in a React, Vite, or Next.js app.
---

LeFlux runs in the visitor's browser, so it works in a React or Next.js app the same way as a plain script tag. You do not need a token or key.

## Next.js (App Router)

In `app/layout.tsx`, add the script inside `<body>`:

```tsx
import Script from 'next/script';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Script src="https://leflux.ai/embed.js" strategy="afterInteractive" />
      </body>
    </html>
  );
}
```

## Next.js (Pages Router)

In `pages/_document.tsx`, add the script inside `<body>`:

```tsx
import { Html, Head, Main, NextScript } from 'next/document';
import Script from 'next/script';

export default function Document() {
  return (
    <Html>
      <Head />
      <body>
        <Main />
        <NextScript />
        <Script src="https://leflux.ai/embed.js" strategy="afterInteractive" />
      </body>
    </Html>
  );
}
```

## Create React App and Vite

Add the script to the HTML file that your app loads. For Create React App that is `public/index.html`. For Vite it is `index.html` in the project root.

```html
<body>
  <div id="root"></div>
  <script src="https://leflux.ai/embed.js" async></script>
</body>
```

## Client-side navigation

The widget watches route changes made with the History API, which covers React Router and the Next.js `Link` component. After a route change it reads the new page again, and the conversation continues.

If your app changes pages in a way the widget does not see, call the reindex method after the change:

```js
window.LeFlux?.reindex();
```

## Conditional rendering

To show the widget only in some environments, render the script only in those environments:

```tsx
const showWidget = process.env.NEXT_PUBLIC_ENABLE_LEFLUX === '1';

return (
  <>
    {/* your app */}
    {showWidget && <Script src="https://leflux.ai/embed.js" strategy="afterInteractive" />}
  </>
);
```

Keep production and staging as separate sites in the LeFlux dashboard, each with its own settings and crawled pages. The same snippet works on both.

## Verifying it works

1. Deploy, then open the site in a private window.
2. In the browser's developer tools, open the Network tab and reload. You should see a request for `embed.js` and a request for `leflux-agent.js`, both from `leflux.ai`.
3. If `embed.js` loads but `leflux-agent.js` does not, the site's domain is not set up in LeFlux. Check the site's primary domain in the dashboard under **Settings → Primary domain**.
