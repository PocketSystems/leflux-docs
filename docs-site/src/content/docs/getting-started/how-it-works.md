---
title: How it works
description: How the agent reads your page, works in steps, answers from your content, and asks before anything it cannot undo.
---

The widget is built on four ideas. Knowing them helps you explain the agent to your team, and helps you judge what it will do on your site.

## 1. It reads the page as a visitor sees it

The agent does not use CSS selectors, which break whenever a site changes its markup. Instead, the widget looks at the page and gives each thing a visitor can use a temporary number: links, buttons, form fields, drop-downs, headings and sections. The agent refers to those numbers.

The numbers are refreshed when the page changes, so they always match what is on screen. Elements inside an open dialog are marked as such, so the agent knows which part of the page it is in.

## 2. It works in steps

One request often needs more than one action. "Contact the team about pricing" might mean moving to the contact page, filling in the form, and sending it. The agent does this as a sequence of steps. After each step it looks at the new page, then decides what comes next.

The agent stops when the request is done, when it needs something from the visitor, or when it stops making progress. In that last case it says so, and offers a next step, such as contacting your team if that is turned on.

## 3. It answers from your site

Your public pages are read when you add your site. When a visitor asks a question that your pages answer, the agent replies in the chat. It only moves the visitor to a page when that helps, such as "take me to pricing".

## 4. It asks before anything it cannot undo

Sending a message, placing an order, paying, deleting something, or changing an account needs a yes from the visitor first. The visitor sees a review card that names the action. Until they say yes, the step does not run.

The visitor can also stop the agent at any time, with the Stop button or the Esc key. See [Watching and stopping the agent](/docs/features/watch-and-control/).

## Next step

[Install on any site](/docs/install/script-tag/)
