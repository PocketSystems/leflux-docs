---
title: WebSocket protocol
description: The real-time events the LeFlux widget sends and receives during a conversation.
---

The widget talks to LeFlux over one real-time connection. This page lists the event names and payloads, so you can read what the widget does and debug it.

**This protocol is meant for the widget itself.** It may change without notice. If you want to react to conversations from your own systems, use [webhooks](/docs/integrations/webhooks/) or the [JavaScript API](/docs/advanced/programmatic-api/).

## How the connection is used

- The widget joins a session when the page loads, and joins again after a reconnect.
- Only one browser tab owns a session at a time. If a second tab joins, the older one receives `session_taken_over` and rejoins before it sends its next message.
- Messages the widget missed while disconnected are not replayed over the socket. Saved messages can be fetched over REST (see [REST endpoints](/docs/api/rest/)).

## Events the widget sends

| Event | Payload | Purpose |
|---|---|---|
| `join_session` | `sessionId`, optional `{ caps }` | Join a conversation. `caps` lists the features this widget supports. |
| `update_context` | `{ sessionId, context }` | Send the current page: URL, title, visible text, and the elements the agent can use. |
| `continue_task` | `{ sessionId, context, originalRequest, turnId }` | Ask for the next step of a task that is still running. |
| `action_complete` | `{ sessionId, actionId, result }` | Report one step that ran, and whether it worked. |
| `action_error` | `{ sessionId, actionId, error }` | Report a step that failed. |
| `sequence_complete` | `{ sessionId, result }` | Report the results of a whole batch of steps. |
| `confirmation_response` | `{ sessionId, confirmed, actionId }` | Answer a yes or no question the agent asked. |
| `stop_task` | `{ sessionId, reason, turnId, ran }` | The visitor stopped the task. `reason` is `visitor`, `takeover`, `declined` or `voice`. |
| `request_handoff` | `{ sessionId, reason, message }` | The visitor asked for a person. |
| `heartbeat` | `{ sessionId, tabVisible }` | The visitor's tab is still open. |
| `visibility` | `{ sessionId, visible }` | The visitor's tab was shown or hidden. |

## Events the widget receives

| Event | Payload | Purpose |
|---|---|---|
| `session_joined` | `{ sessionId, history }` | The session is ready. `history` holds the earlier messages. |
| `session_taken_over` | `{ sessionId }` | Another tab now owns this session. |
| `message_chunk` | `{ delta, streamId, chunkIndex }` | A piece of a reply that is still being written. |
| `message_done` | `{ text, streamId, ... }` | The full reply. Ends the streamed bubble. |
| `message` | `{ text, isQuestion?, isError? }` | A reply that was not streamed. |
| `action_plan` | `{ actions, message, turnId, ... }` | Steps for the page to perform, for one visitor request. |
| `action_result` | `{ actionId, result }` | A step result, shared with the chat. |
| `action_error` | `{ actionId, error }` | A step failed, shared with the chat. |
| `confirmation_required` | `{ message, actions }` | The agent needs a yes or no before it acts. |
| `confirmation_received` | `{ actionId, confirmed }` | The answer was recorded. |
| `task_complete` | `{ summary, message, language }` | The task is finished. |
| `task_stopped` | `{ reason }` | The server ended the task after a stop. |
| `finish_refused` | `{ turnId }` | The batch that was expected to finish the task did not. The widget goes on. |
| `agent_status` | `{ status }` | A short status line while the agent works. |
| `ai_typing` | `{ on }` | Whether the agent is writing a reply. |
| `ui_block` | `{ block_type, data, message? }` | A rich card. See [Rich cards](/docs/features/ui-blocks/). |
| `error` | `{ message }` | Something went wrong. Shown to the visitor. |

When a person from your team takes over a chat (human handoff), the widget also receives events for that: `handoff_requested`, `agent_joined`, `agent_message`, `agent_typing`, `agent_left` and `support_state`.

## Payload notes

- `actions` and `result` objects use the step format described in [Action types](/docs/api/actions/).
- `turnId` ties a plan or stop to one visitor message. The widget drops anything that belongs to an older message.
- The field lists above are the ones the widget reads. Fields not listed here are for the widget's own use.
