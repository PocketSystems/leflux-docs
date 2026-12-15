---
title: WebSocket events
description: The order in which the widget's events arrive during one visitor request.
---

This page shows how one visitor request moves through the real-time channel. It is for debugging. The full event list and payloads are on the [WebSocket protocol](/docs/api/websocket/) page.

**The protocol is meant for the widget itself and may change without notice.** To react to conversations from your own systems, use [webhooks](/docs/integrations/webhooks/) or the [JavaScript API](/docs/advanced/programmatic-api/).

## One visitor request, in order

1. The visitor sends a message. The widget posts it to the [REST endpoint](/docs/api/rest/) and gets back an acknowledgement. The reply comes over the socket.
2. The agent writes its reply. `message_chunk` events carry the text as it is written, and `message_done` closes the reply. A reply that is not streamed arrives as one `message` event.
3. If the agent needs to act on the page, it sends an `action_plan`. The widget performs the steps in order.
4. After each step the widget reports back with `action_complete` or `action_error`. The server shares the result with the chat as `action_result` or `action_error`.
5. When the batch is done, the widget reports it with `sequence_complete`. The agent looks at the new page and decides the next step, or the server ends the task with `task_complete`.
6. A step that needs the visitor's approval first is shown as a review card. If the visitor says no, the widget stops the task and tells the server with `stop_task`.
7. If the visitor stops the task, the widget sends `stop_task`, and the server confirms with `task_stopped`.

Each event carries a `turnId` where it matters, so a late event from an older message is ignored.
