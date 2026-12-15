---
title: Config schema
description: The settings each site saves in the dashboard, what values they accept, and what the widget does with them.
---

Your dashboard saves a set of settings for each site. The widget reads them when it loads, through the `siteConfig` part of the [session response](/docs/api/rest/). Any setting you leave unset falls back to the widget's default.

You set these in the dashboard. You do not need to write this JSON yourself.

## Settings

| Field | Accepted values | Default | Set in |
|---|---|---|---|
| `layout` | `floating`, `bottom-bar`, `side-panel` | `floating` | Settings → Layout |
| `layoutLocked` | `true` or `false` | `false` | Settings → Layout, "Lock this layout" |
| `primaryColor` | a hex colour, such as `#F14E0A` | your site's colour, detected when possible | Settings → Look |
| `greeting` | text, up to 200 characters | `Hi! How can I help?` | Settings → Welcome |
| `welcomeStyle` | `minimal`, `avatar`, `suggestions`, `gradient`, `cards` | `minimal` | Settings → Welcome |
| `welcomePrompts` | up to four starter questions, one per line | suggested from your site's content | Settings → Welcome |
| `launcher` | see below | widget defaults | Settings → Launcher |
| `nudge` | see below | off | Settings → Nudge |
| `preChat` | see below | off | Settings → Ask before chatting |
| `voiceInput` | `true` or `false` | `true` | Settings → Voice input |

### Welcome styles

| Value | Name in the dashboard | What the visitor sees |
|---|---|---|
| `minimal` | Minimal | The greeting with a small spark. |
| `avatar` | Concierge | A centred avatar that shows the assistant is online. |
| `suggestions` | Suggestions | The greeting, with starter questions. |
| `gradient` | Gradient hero | A bold banner in your brand colour. |
| `cards` | Quick actions | Starter questions shown as cards. |

`welcomePrompts` are used only with `suggestions` and `cards`. If you leave them empty, the widget suggests questions based on your site's content.

### `launcher`

| Field | Values | Default |
|---|---|---|
| `shape` | `sharp`, `rounded`, `circle` | `circle` |
| `size` | `sm`, `md`, `lg` | `md` |
| `position` | `bottom-right`, `bottom-left`, `top-right`, `top-left` | `bottom-right` |
| `offsetX`, `offsetY` | pixels from the corner | `24` |
| `glow` | `true` or `false` | `true` |
| `hidden` | `true` or `false`. Hides the button. | `false` |
| `openByDefault` | `true` or `false`. Opens the chat on page load. | `false` |
| `icon` | a name from the icon library in the dashboard | chat bubble |

### `nudge`

| Field | Values | Notes |
|---|---|---|
| `enabled` | `true` or `false` | Off by default. |
| `message` | text, up to 140 characters | Shown next to the launcher. |
| `style` | `bubble`, `card`, `minimal` | |
| `delay` | milliseconds | The dashboard asks for seconds and stores milliseconds. |
| `dismissable` | `true` or `false` | Shows a close button. |

### `preChat`

| Field | Values | Notes |
|---|---|---|
| `enabled` | `true` or `false` | Off by default. |
| `fields` | `name`, `email`, `phone`, each set to `off`, `optional` or `required` | Visitors who already gave these details are not asked again. |
| `askOncePerBrowser` | `true` or `false` | Default `true`. Ask once per browser, not on every visit. |

## Invalid or missing values

A value the widget does not recognise is ignored, and the default is used instead. For example, an unknown launcher shape is shown as a circle.

## Where the settings are read

The widget reads these settings when it loads, and again when it restores a saved conversation. A change in the dashboard reaches visitors on their next page load.
