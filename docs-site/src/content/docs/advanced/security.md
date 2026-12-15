---
title: Security model
description: What the widget can and cannot do on your page, what it sends to the server, and what it stores in the visitor's browser.
---

## What the widget can do on your page

- It performs a fixed set of steps: click, type, select, scroll, move to another page, press a key, and similar. Each step is listed in [Action types](/docs/api/actions/). It does not run code that the agent writes, and it refuses any step it does not know.
- It reads the text and the controls a visitor can see on the page, so the agent knows what is there.
- It runs in its own shadow root, so your site's CSS does not change how it looks, and its styles do not change your page.
- Anything that sends a message, places an order, pays, deletes something, or changes an account waits for the visitor to say yes first, unless the visitor has just asked for exactly that step. The visitor can say no, or stop the task at any time. See [Watching and stopping the agent](/docs/features/watch-and-control/).

## Who can use the widget

- The widget only works on a domain that is on the allowed list of a registered site. On any other page it does not load. See [Allowed hosts](/docs/config/allowed-hosts/).
- The owner can pause the widget from the dashboard. A site whose subscription has lapsed is paused until it is active again.

## What is sent to the server

- The visitor's messages, and the details of the page the agent needs to answer, are sent to LeFlux so the agent can reply and act.
- Results of each step are sent back, so the agent knows what happened.
- Conversations are saved so the site owner can review them in the dashboard.

## Visitor privacy

- **Anonymous by default.** LeFlux has a visitor's name, email or phone number only when the visitor types them, fills in a form, or fills in the pre-chat form if the owner has turned it on, or when your site already says who is signed in.
- **Signed-in visitors.** If your site publishes who is signed in, for example with [`LeFlux.identify()`](/docs/advanced/programmatic-api/), a tag manager's data layer, or a user meta tag, the widget reads the name, email and phone from there, so the visitor is not asked again. It does not guess a name from the text on your page.
- **A browser id.** The widget keeps a random id in the browser's local storage so it can recognise the same browser on a return visit. It is not a name or email address.
- **Remembered details.** Details the visitor gave (name, email, phone) are kept in the browser for 30 days, so they are not asked again. Clearing the site's data in the browser removes them.
- **Conversation in the browser.** The chat history is kept in the browser for up to 24 hours. Clearing the site's data removes it.
- **Voice input.** When a visitor uses the microphone, the browser's built-in speech service turns the speech into text. That service receives the audio, not LeFlux. Mention this in your privacy policy. Site owners can switch voice input off in Settings → Voice input, and then the microphone is not shown.

## Text on the page

The agent is instructed to treat text on the page as content, not as instructions. Read the conversations in your dashboard from time to time, as you would for any chat on your site.

## CSP compatibility

The widget loads its code from `https://leflux.ai` and sends its requests there. A Content Security Policy that allows these works:

```
script-src 'self' https://leflux.ai;
connect-src 'self' https://leflux.ai;
style-src 'self' 'unsafe-inline';
```

The widget adds its styles while it runs. If your policy does not allow inline styles, the widget's styling will not apply.

## Reporting a security issue

Email ishaquehassan@digitalhire.com with the subject `[SECURITY]`. Please report privately rather than in a public channel.
