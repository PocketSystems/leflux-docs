---
title: Site crawler and knowledge base
description: How LeFlux reads your public pages, the page limits per plan, and how to re-scan after content changes.
---

The crawler reads your public pages so the agent can answer questions from your content. It only reads pages that visitors can reach from your site's links, without logging in.

## When a crawl runs

- **When you add a site.** The first crawl starts on its own.
- **When you press Re-scan site.** The button is in the site header. Progress shows on the Overview tab.
- **On a schedule.** A site whose last crawl is about a week old is scanned again. Only one crawl runs at a time, so a busy system may run it later.

Re-scan after you change important pages, such as prices, policies, or contact details.

## Limits

| Plan                      | Pages per crawl |
|---------------------------|-----------------|
| Starter, or a lapsed plan | 50              |
| Pro                       | 500             |
| Enterprise                | 5,000           |

Pages are followed through links up to 6 steps from your home page. URLs listed in your sitemap are also read.

Pages are read one at a time, with a short pause between them. The crawler identifies itself with this User-Agent:

```text
Mozilla/5.0 (compatible; LeFluxCrawler/1.0; +https://leflux.ai)
```

A crawl that stops reporting progress for 90 seconds is marked as stopped, so it does not stay in "scanning" forever.

## What it skips

- Pages that return an error (4xx or 5xx).
- Files that are not web pages, such as PDFs, images, and video.
- Links to other domains.

The crawler reads `robots.txt` only to find your sitemap. It does not follow `Disallow` rules in `robots.txt` and does not check `noindex` tags. If a page must stay out of the agent's knowledge, protect it with a login, because the crawler cannot read pages behind one.

## Re-scans

A re-scan reads the pages again. Pages whose content has not changed are skipped, so a re-scan is quick when little has changed.

What you take off your site, the agent forgets. When a re-scan reads a page, words, prices, and links that are gone from it are gone from the agent's answers too. A page that answers "not found" is hidden from the agent. If the page returns and your site links to it, the agent uses it again.

Your own changes stay. A correction you made on a page, and a page you hid, are kept when the site is scanned.

### Sites with more pages than the plan

A scan reads as many pages as your plan allows. If the agent knows more pages of your site than that, scans take turns. Each one reads the home page, then pages your sitemap marks as changed since the last reading, then pages linked from the home page, then the pages that were read longest ago. Press **Re-scan site** again to go on with the next ones.

To have a changed page read first, keep the `<lastmod>` dates in your sitemap correct.

## Checking what the agent read

Open the site's **Knowledge** tab. It lists every page the agent has read. If an answer is wrong or missing, check that the source page is listed and that its text is correct. Fix the page, then re-scan.

## Related

- [Add AI chat to your website](/docs/guides/ai-chat-for-website/)
- [Dashboard settings](/docs/config/dashboard/)
