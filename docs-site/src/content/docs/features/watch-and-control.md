---
title: Watching and stopping the agent
description: What visitors see while the agent works, how they stop it, and when it asks before acting.
---

When the agent acts on your page, the visitor can follow every step, stop it at any time, and is asked before anything that cannot be undone.

## What the visitor sees

- A cursor moves to the element the agent is about to use, with a highlight around it.
- A small status pill names the current step and has a **Stop** button.
- On a phone, the chat folds into its button when a page opens or the agent works on it, so the visitor sees it happen. This is the same whether the agent moves by itself or the visitor taps a button or a link in the chat. A bubble beside the button says what is opening, then "You're here now" with the name of the place, and leaves after a few seconds. For other work it shows the current step, then the answer, which stays until it is tapped or closed. The bubble has the same style as your welcome message. Tapping it or the button brings the chat back. The visitor can also tap a button to see the page underneath at any time.

The pill speaks the visitor's language. If the visitor prefers reduced motion, the cursor moves without gliding, and the animations are turned off.

## Stopping and taking over

Any of these stops the agent before its next step:

- the **Stop** button on the pill
- the **Esc** key, unless the visitor is typing in a field on the page
- typing or saying "stop"
- sending a new message
- clicking or typing on the page

Scrolling and moving the mouse do not stop it. Once the agent has stopped, the visitor can write "continue", and it carries on from where it stopped. The agent decides from the visitor's words whether that is what they mean.

## When it asks first

The agent shows a review card with the details it is about to send, and waits for a yes, before it:

- places an order, pays, or subscribes to a paid plan
- sends a form with the visitor's personal details
- sends a message, review or comment in the visitor's name
- deletes or cancels something
- logs the visitor out, or changes their password or email

The card has a Yes button and a Not now button. While the card is showing, Esc means Not now.

The agent skips the card when the visitor has just asked for exactly that step, such as "send it". For a payment, this counts only if they said it on the same page as the button.

Searching, opening pages, filling in fields and adding to a cart do not need a review.

## Voice input

Visitors can press the microphone in the chat box and speak instead of typing. It is on by default.

Site owners can turn it off in the dashboard: go to **Settings**, then **Voice input**. Visitors cannot change this setting.

The microphone appears only where it can work: on secure (HTTPS) pages, in browsers that can turn speech into text. On an iPhone that means Safari. Chrome and other browsers there, and the browsers inside apps such as Instagram, cannot do it, so the chat does not show the microphone. The visitor has to press it first, and the browser asks them to allow the microphone for your site. After a spoken question it keeps listening for "stop" until the agent is done, and the chat box shows that it is listening.

### If the microphone does not appear

Some sites switch the microphone off for their own pages with a security header. The browser then never asks the visitor, so the chat does not show the microphone. Look for this header on your site:

```
Permissions-Policy: microphone=()
```

Change it so that your own site may ask:

```
Permissions-Policy: microphone=(self)
```

Visitors still decide for themselves, and pages from other sites inside yours still cannot use the microphone.

See [Visitor privacy](/docs/advanced/security/#visitor-privacy) for where the audio goes.
