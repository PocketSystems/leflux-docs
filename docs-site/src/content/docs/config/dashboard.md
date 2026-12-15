---
title: Dashboard overview
description: The tabs for each site and the sections under Settings, and where to find each setting in this guide.
---

Each site has its own page in the dashboard, with these tabs:

| Tab | What it is for |
|---|---|
| **Overview** | A summary of the site. |
| **AI** | How the agent introduces itself, the voice it answers in, what it knows beyond your pages, and where it may take visitors. |
| **Knowledge** | Every page the agent has read. Open one to hide it from answers or correct what it says. |
| **Components** | The repeated blocks found on your site, such as pricing tables and FAQs, each listed once. |
| **Sessions** | Every visitor conversation on this site, newest first. Open one to read it. |
| **Support** | Chats handed to your team, and email threads from visitors who left. |
| **Integrations** | Connections to your own tools, such as webhooks. |
| **Settings** | The widget's look and behaviour. |

## Settings

Under **Settings**, the sections are:

| Section | What you set | Guide |
|---|---|---|
| **Layout** | Where the chat sits on your site, and whether visitors can change it. | [Appearance & layout](/docs/config/appearance/) |
| **Look** | The colour of the widget. | [Appearance & layout](/docs/config/appearance/) |
| **Welcome** | The greeting and the welcome screen, with starter questions. | [Greeting & branding](/docs/config/greeting/) |
| **Ask before chatting** | An optional form for name, email and phone before the chat starts. | [Config schema](/docs/api/config-schema/) |
| **Voice input** | Whether visitors can use the microphone in the chat box. | [Watching and stopping the agent](/docs/features/watch-and-control/) |
| **Launcher** | The chat button: its shape, size, corner and icon. | [Launcher button](/docs/config/launcher/) |
| **Nudge** | A short message next to the chat button. | [Nudge messages](/docs/config/nudge/) |
| **Primary domain** | The domain your site uses. | [Allowed hosts](/docs/config/allowed-hosts/) |
| **Where it runs** | The domains the widget is allowed on. They follow your primary domain. | [Allowed hosts](/docs/config/allowed-hosts/) |
| **Transfer ownership** | Moves the site to another account. | |
| **Delete this site** | Deletes the site. | |

## Installing the widget

The install code is a plain script tag, with no secret or token in it. Add it to your pages, using the guide for your platform. See [Script tag](/docs/install/script-tag/).

## When changes appear

Changes you save reach visitors when they next load a page.
