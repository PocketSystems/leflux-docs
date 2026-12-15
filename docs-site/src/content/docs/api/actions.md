---
title: Action types
description: The steps the widget can perform on a page, the fields each one takes, and how results are reported back.
---

The agent does things on your page by sending a list of steps. The widget performs them in order, one at a time, and reports each result. This page lists the steps the widget can run. It is useful when you are trying to understand what the visitor saw.

## Steps

Each step names what to do. Most steps point at an element on the page by its `elementId`, the number the widget gave that element in the current scan.

| Step | Also accepted as | Fields | What it does |
|---|---|---|---|
| `click` | `click_element` | `elementId` | Clicks the element. |
| `type` | `type_text` | `elementId`, `inputData` | Types the text into an input or text area. |
| `select` | `select_option` | `elementId`, `inputData` | Picks the option that matches `inputData` in a drop-down. |
| `scroll_to` | `scroll` | `elementId` | Scrolls the element into view. |
| `navigate` | | `url` | Moves to another page on your site. A path or a full URL. |
| `wait` | | `elementId` | Waits until the element appears on the page. |
| `keyboard` | `key` | `key`, optional `elementId` | Presses a key, such as `Enter` or `Escape`. |
| `hover` | | `elementId` | Moves the pointer over the element. |
| `double_click` | `doubleclick` | `elementId` | Double-clicks the element. |
| `add_to_cart` | | product details | Adds a product to the cart. See below. |
| `remove_from_cart` | | product details | Removes a product from the cart. |
| `clear_cart` | | none | Empties the cart. |

Any step can also have a `description`. It is a short label, such as "Add to cart", that the visitor can see while the step runs.

### Notes on specific steps

- **`select`** chooses an option by its label. If no option matches, the step fails and the result says so.
- **`navigate`** moves within your site. If your site is a single-page app that the widget recognises, the move happens without a full page reload. Otherwise the browser loads the page. Links that are not web addresses are refused.
- **`wait`** does not take a fixed time. It waits for the element to appear, and then the batch goes on. If the element does not appear in time, the step fails.
- **Cart steps** depend on the store. On Shopify the widget adds an item by product name. On other stores it presses the product's own add button. It never adds an item it cannot match to a product on the page.

## Review before a step that cannot be undone

Some steps would send, pay, delete or change something the visitor cannot take back. The widget shows a review card first. The card names the action in a short label, such as "Place order", and waits for the visitor to say yes.

The kinds of step that get a review are:

| Kind | Examples |
|---|---|
| `payment` | Placing an order, paying, or subscribing to a paid plan. |
| `submit` | Sending a form with the visitor's personal details. |
| `send` | Sending a message, review or comment in the visitor's name. |
| `delete` | Deleting or cancelling an order, a subscription or an account. |
| `account` | Logging out, or changing a password or email address. |

If the visitor says no, the task stops. See [Watching and stopping the agent](/docs/features/watch-and-control/).

Older widgets, which do not support review cards, ask the visitor a plain yes or no question in the chat instead.

## Results

For each step the widget reports `success` (true or false), the `description`, and an `error` when the step failed. A batch of steps is reported as one result that lists each step. The batch stops at the first step that fails, and the result says which step that was.

These results are sent back to the server. The agent reads them and decides what to do next, such as trying again, asking the visitor for help, or ending the task.
