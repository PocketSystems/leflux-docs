---
title: Introduction
description: Learn what the LeFlux AI website assistant does, how it uses public site knowledge, and where to start with installation and testing.
---

LeFlux is a self-contained AI chat widget for the web. Drop one script tag on your site and visitors get a natural-language assistant that can read the current page, navigate across pages, fill out forms, and answer questions from a knowledge base built by crawling your site.

## What you get

- **Conversational agent**. The visitor types in any language; the agent reads context (current page, indexed elements, your site's knowledge base) and replies with both a message and, when needed, an action that's executed in the browser.
- **Your site's content**. Your public pages are read when you add your site. The agent uses them to answer many questions in the chat, without moving the visitor to another page.
- **Action execution**. Click, type, scroll, pick options and move between pages, one step at a time. Works on single-page sites as well as classic ones.
- **Shadow DOM isolation**. Widget styles live in their own shadow root. They can't break your site's CSS, and your site's CSS can't break the widget.
- **Three layouts**: floating bubble, bottom-bar pill, side-panel drawer. Pick per-site from the dashboard.
- **Hosted service**. One script works for every site you add. Each site has its own look, greeting, allowed-host list and content.

## Who it's for

| You are                                        | LeFlux is                                                                 |
|------------------------------------------------|---------------------------------------------------------------------------|
| A SaaS founder with a docs/marketing site     | An AI concierge that answers product questions + walks visitors to features. |
| A portfolio / agency site owner                | A "hire me" / "tell me about X project" agent that helps the visitor fill in your contact form. The visitor confirms before it is sent. |
| An e-commerce store                            | A pre-purchase assistant that finds products, answers FAQs, walks the visitor to checkout. |
| A team that already built a custom chatbot     | A faster, generic alternative that doesn't need per-page rules.           |

## What LeFlux is NOT

- **Not a generic chatbot**. It's tied to your site: it reads your pages, moves between your pages, and helps with your forms.
- **Not framework-specific**. It runs on any HTML page. React, Vue, Angular and static sites use the same script.
- **Not a code generator**. It executes pre-built primitives (click/type/scroll/navigate/select), not arbitrary JS.

## Next step

Follow the [quick start](/docs/getting-started/quick-start/) for dashboard setup, or use the [AI chat for your website guide](/docs/guides/ai-chat-for-website/) for an installation and testing checklist.
