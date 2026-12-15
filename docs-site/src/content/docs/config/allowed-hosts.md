---
title: Allowed hosts
description: Which domains can show the widget, how subdomains are matched, and how to change your domain.
---

The widget only shows on the domains that belong to your site. These are your allowed hosts. On any other domain, the widget does not load.

## Your primary domain

When you add a site, you give it a primary domain, such as `acme.com`. The primary domain is always allowed.

Subdomains of your domain are allowed too. A staging site at `staging.acme.com` works without any extra setup, as long as `acme.com` is your registered domain.

The `www.` prefix is ignored, so `acme.com` and `www.acme.com` are treated the same way.

## Changing your domain

In the dashboard, open **Settings**, then **Primary domain**, and use **Move primary domain**. The other allowed hosts follow the new domain. There is no separate list to edit.

## Local development

Local addresses such as `localhost` work while you develop on your own computer. They are not used on your live site, so do not rely on them there.

## When the widget does not show

- **The domain is not registered.** The widget does not load, and the browser's developer console shows a message that says so. The message includes a link to sign up.
- **Two accounts have added the same domain.** The widget waits until the owner verifies the domain in the dashboard. Verify your domain under **Primary domain** to get it running.
- **The widget is paused.** Either the owner has paused it, or the site's subscription has lapsed. Check the dashboard.

Changes to your domain can take a short while to reach visitors.
