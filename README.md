<p align="center">
  <img src=".github/banner.jpg" alt="LeFlux, give your website hands" width="100%">
</p>

<h1 align="center">LeFlux Docs</h1>

<p align="center">
  <strong>Your visitors ask. LeFlux does.</strong><br>
  Add AI chat to your website to answer from your public pages, guide visitors to the right page, assist with forms, and connect them with your team.
</p>

<p align="center">
  <a href="https://leflux.ai/">Website</a> ·
  <a href="https://leflux.ai/docs/">Documentation</a> ·
  <a href="https://github.com/PocketSystems/leflux-docs/issues">Report an issue</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/install-one%20line-ee5a30?style=for-the-badge" alt="One line install">
  <img src="https://img.shields.io/badge/setup-dashboard%20guided-ee5a30?style=for-the-badge" alt="Dashboard guided setup">
</p>

---

## What is LeFlux?

LeFlux is a JavaScript widget you add to your website. Visitors chat in natural language. The agent uses your site's public pages to answer questions, helps visitors navigate, assists with supported forms, and can hand a conversation to your team.

Add your site in the dashboard, then install the widget:

```html
<script src="https://leflux.ai/embed.js" async></script>
```

The script does not need a public API key. Your domain and allowed hosts must be configured in the dashboard first. See the [installation and testing guide](https://leflux.ai/docs/guides/ai-chat-for-website/).

## Works with common platforms

Same one line, whatever you built with.

![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=flat-square&logo=shopify&logoColor=white)
![Webflow](https://img.shields.io/badge/Webflow-146EF5?style=flat-square&logo=webflow&logoColor=white)
![Framer](https://img.shields.io/badge/Framer-0055FF?style=flat-square&logo=framer&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-149ECA?style=flat-square&logo=react&logoColor=white)
![Squarespace](https://img.shields.io/badge/Squarespace-000000?style=flat-square&logo=squarespace&logoColor=white)
![Wix](https://img.shields.io/badge/Wix-000000?style=flat-square&logo=wix&logoColor=white)
![HTML5](https://img.shields.io/badge/Plain%20HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Vue](https://img.shields.io/badge/Vue%20%2F%20Nuxt-42B883?style=flat-square&logo=vuedotjs&logoColor=white)

Any other site that lets you add a script tag works too. Find the install guides in the [docs](https://leflux.ai/docs/).

## What it does

- **Universal indexing** so the agent references elements by id, not brittle CSS selectors, and works on any site.
- **Knowledge base** built by a crawler that walks your site, so answers come from your content first.
- **Action execution** for click, type, scroll, navigate, and select, composed into multi-step workflows.
- **Form auto-fill** that asks for missing values one at a time, then fills and submits in one atomic step.
- **Multi-language** detection every message, mirroring the visitor's language.
- **Three layouts**: floating bubble, bottom-bar pill, and dockable side panel.

## This repository

This is the source for the LeFlux documentation site, served live at **[leflux.ai/docs](https://leflux.ai/docs/)**. It is built with [Astro Starlight](https://starlight.astro.build).

### Local development

```bash
cd docs-site
npm install
npm run dev
```

Pushes to `main` build the site and publish it with the workflow in `.github/workflows/deploy.yml`.

## Found a bug or have a feature request?

Please open it here: **[github.com/PocketSystems/leflux-docs/issues](https://github.com/PocketSystems/leflux-docs/issues)**

That is the right place for anything LeFlux related: docs fixes, widget bugs, integration questions, or feature ideas. We read every one.

---

<p align="center">
  <a href="https://leflux.ai/">leflux.ai</a>
</p>
