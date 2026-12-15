---
title: How the agent reads the page
description: Which parts of the page the agent can use, how they are numbered, and when the numbers are refreshed.
---

Your site has no special setup for the agent. The widget reads the page itself and gives each part the agent can use a number for the current view. The agent then refers to parts by number, such as "click 12", so it does not depend on how your site is built.

## What gets a number

The widget looks at the page for things a visitor can act on:

- links and buttons
- text fields, text areas, drop-downs, check boxes and radio buttons
- headings and sections, so the agent can scroll to them
- tabs, menu items and similar controls

Elements that are hidden from view are skipped. Check boxes, radio buttons and drop-downs that are visually hidden but still take up space on the page are included, because they can still be used.

Each element is given its text, its type, and its place on the page, such as the section or dialog it sits in. Form fields also carry their label, placeholder, whether they are required, and whether they are disabled.

The agent is given the most useful elements first. It does not see the whole page at once.

## When the numbers are refreshed

The widget refreshes the numbers when the page changes: when content is added or removed, when a field is typed into, when the address changes, or when the window is resized. Between those changes, the same numbers are reused.

If the agent refers to a number that no longer matches anything on the page, the widget tries to find the same element again. If it cannot, the step fails and the agent is told.

## Page text

The agent also receives the visible text of the page, so it can answer questions about what is on screen.
