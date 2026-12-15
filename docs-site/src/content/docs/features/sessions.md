---
title: Session persistence
description: How a conversation carries on across page loads, tabs, dropped connections and server restarts, and what is stored where.
---

A session is one visitor's conversation, in one browser. It survives page loads and moves between pages. It also recovers from a dropped connection, and in most cases from a server restart.

## What is stored, and for how long

| Where | What | How long |
|---|---|---|
| The visitor's browser | The session id | Until it is cleared or replaced. |
| The visitor's browser | The chat history | 24 hours from the last save. |
| The visitor's browser | The widget's state, such as whether the chat is open | 24 hours. |
| The visitor's browser | Details the visitor gave (name, email, phone) | 30 days. |
| The server, in memory | The active conversation and any task in progress | 30 minutes without activity. |
| The server, saved | The conversation messages, for your dashboard | Kept with your site's records. |

The browser's history expires after 24 hours. That does not delete the messages saved on the server.

## What happens when the page loads

1. The widget reads the saved session id and asks the server for that conversation.
2. If the server still has the conversation, it sends back the settings and the history. If the server has lost it after a restart, it restores the saved copy when that copy is less than 24 hours old.
3. The widget joins the conversation and shows the earlier messages.
4. If the conversation cannot be restored, the widget starts a new one. It passes along the recent messages from this browser, so the agent keeps the thread.

A conversation that started but never got a reply may not have a saved copy on the server, so a new one starts instead.

## Several tabs of the same site

Tabs on the same site share the browser's storage, so they see the same session id.

Only one tab holds the live connection at a time. When a second tab joins, the first receives a notice that another tab has taken over. It rejoins before it sends its next message. Changes in one tab do not appear in another tab straight away.

## Dropped connections and missed messages

If the connection drops, the widget reconnects and joins the conversation again. It also tells the server the visitor is still there, so the team can see whether the visitor is online.

Messages sent while the connection was down are not replayed over the live channel. The widget can fetch saved messages from the server to fill the gap. This covers messages from your team, such as replies sent by email.

## Clearing a conversation

- The page can clear the conversation with `LeFlux.clearConversation()`. See the [JavaScript API](/docs/advanced/programmatic-api/).
- Clearing the site's data in the browser removes the saved session id, the history and the remembered details.
- The copy saved on the server stays with your site's records. Ending a session with `DELETE /api/session/:id` only removes it from the server's active memory. See [REST endpoints](/docs/api/rest/).

## Across devices

There is no sync between devices. A conversation on a phone and one on a laptop are two separate conversations.

## Interrupted tasks

If the agent moves the visitor to another page as part of a task, the widget remembers the task and carries on on the new page. The agent is told which steps have already run, so it can continue from there. Recovery depends on the saved task and the page the visitor lands on, so it is not a guarantee that every step will run again.
