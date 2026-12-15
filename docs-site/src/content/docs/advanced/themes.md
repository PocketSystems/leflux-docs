---
title: Custom themes
description: How to adjust the widget's colours and fonts with CSS variables, when the dashboard settings are not enough.
---

Start with the dashboard. The colour, layout, launcher, nudge and welcome screen cover most needs, and they keep working when the widget is updated. Use CSS variables only for what the dashboard does not cover.

## Setting a CSS variable

The widget lives in its own shadow root, so your site's CSS does not reach inside it. You can still set the widget's CSS variables on its host element, `#ai-chat-widget-container`. The widget sets some of these values itself, so add `!important` to make yours win:

```css
#ai-chat-widget-container {
  --leflux-primary: #00d4ff !important;
}
```

Set variables from your own stylesheet, or from JavaScript after the widget loads (`window.addEventListener('leflux:ready', ...)`).

## Variables

| Variable | Controls |
|---|---|
| `--leflux-primary` | The accent colour: the launcher, the visitor's messages and buttons. The dashboard colour sets this. |
| `--leflux-bg` | The background of the chat window. |
| `--leflux-messages-bg` | The background of the message list. |
| `--leflux-bubble-assistant` | The background of the agent's messages. |
| `--leflux-input-bg` | The background of the message box. |
| `--leflux-input-border` | The border of the message box. |
| `--leflux-text-primary` | The main text colour. |
| `--leflux-text-secondary` | The colour of smaller text, such as status lines. |
| `--leflux-border` | Other borders. |
| `--leflux-card-radius` | The corner radius of cards. |
| `--leflux-heading-font`, `--leflux-body-font` | The fonts. The widget uses the fonts it finds on your site by default. |
| `--leflux-heading-weight` | The weight of headings. |

The fonts and colours of your site are picked up automatically when they can be read, so you usually do not need to set them.

## Dark and light

The widget chooses a dark or light look from the colour of your page's background. To force one look, set the background and text variables together:

```css
#ai-chat-widget-container {
  --leflux-bg: #1a1a1f !important;
  --leflux-messages-bg: #15151a !important;
  --leflux-text-primary: #f1f5f9 !important;
  --leflux-text-secondary: #9ca3af !important;
  --leflux-input-bg: #15151a !important;
}
```

## Keep it small

Every override is one more thing to maintain when the widget is updated. If you need a lot of custom CSS, check the dashboard first. There is usually a setting that does the same job.
