---
title: Actions on your page
description: What the agent does on your page, one step at a time, what the visitor sees while it works, and how it handles a step that fails.
---

The agent can do what a visitor would do: click a button, type into a field, pick an option, scroll to a section, move to another page, press a key, or add a product to the cart. It does this as a short list of steps, which the widget runs in order.

The full list of step types and their fields is on [Action types](/docs/api/actions/).

## What the visitor sees

Each step has a short label, such as "Clicking Add to cart" or "Typing your email", shown while the step runs. The cursor moves to the element first, and the element is highlighted. See [Watching and stopping the agent](/docs/features/watch-and-control/).

## When a step fails

If a step fails, the batch stops at that step. The agent is told which step failed and what went wrong. It can then try another way, ask the visitor for help, or explain what happened. A step that fails for a short-lived reason, such as a pop-up that is in the way, is tried again first.

## Products and carts

On Shopify stores, the agent can add a product to the cart by its name.

On other stores, the agent presses the product's own add-to-cart button. It never adds an item it cannot match to a product on the page.

## Moving between pages

What the visitor says decides how the agent moves:

- **Told to go:** "take me to pricing" or "open the contact page" opens it at once.
- **Asked a question:** "where are your prices?" gets the answer and a button to the page. The page moves only when the visitor taps it.
- **Given a job:** "send them a message that I need 20 plates" opens the right page and carries on with the job there.

This works in any language the visitor writes in. A page on another website always waits for a tap.

If your site has no such place, the agent says so and stays where it is. When something close exists, it offers a button to it. Clear headings, page titles and link texts help the agent find the right place.

If your site is a single-page app that the widget recognises, the agent moves within the app, without a full reload. Otherwise the page loads normally. See [Single-page navigation](/docs/features/spa-navigation/).

## Steps that need a yes

Anything that sends a form with personal details, sends a message, places an order, pays, deletes something, or changes an account asks the visitor first. The review card shows what will happen, and the step runs only after a yes. See [Watching and stopping the agent](/docs/features/watch-and-control/).
