---
title: Filling in forms
description: How the agent finds form fields, asks for what is missing, remembers details in the browser, and waits for a yes before sending anything.
---

The agent can fill in a form on your page for the visitor: a contact form, a booking request, a quote, a sign-up. It reads the form's fields, asks the visitor for anything it is missing, and fills the form in.

## Which fields it understands

The widget knows how most form controls work, including text boxes, email and phone fields, date fields, drop-downs, radio buttons, check boxes, and the custom drop-downs many sites build. Each field is passed to the agent with its label and whether it is required.

## Asking for what is missing

For a required field the visitor has not given, the agent asks in the chat, one question at a time. For an optional field, the agent asks, and the visitor can skip it.

Check boxes that a form needs ticked, such as "I agree to the terms", are ticked as part of filling the form.

## Remembering details

Details the visitor gives (name, email, phone) are kept in their browser for 30 days. On the next form, the agent uses them without asking again. The visitor can clear them by clearing your site's data in the browser.

## Sending the form

A form that carries the visitor's personal details waits for a yes on the review card, unless the visitor has just asked for exactly that step. The card shows what will be sent. If the visitor says no, the form is not sent. See [Watching and stopping the agent](/docs/features/watch-and-control/).

Payment steps wait for a yes in the same way.

After sending, the agent reads what your page says. It tells the visitor the form was sent only when the page confirms it, for example with a thank-you message or a new page. If the page says nothing, the agent says so, and does not press the button again.

## Sending the same form again

The agent never sends the same details twice, also after the page has been reloaded. If the visitor asks for it again, the agent says it was already sent. A second, different question through the same form is sent as usual.

## Forms with several steps

The agent fills in one step, presses its button, looks at the next step, and goes on. It tells the visitor the form was sent only after the last step.

## What the agent cannot do

- **File uploads.** The agent cannot choose a file for the visitor. The visitor picks the file in the form themselves.
- **Anything the page does not show.** If a field is not on the page, the agent cannot fill it.
