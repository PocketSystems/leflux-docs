---
title: REST endpoints
description: The HTTP endpoints the LeFlux widget uses, what they accept, what they return, and how errors look.
---

The widget calls these endpoints on the LeFlux API. Base path: `/api`. All request and response bodies are JSON.

These endpoints are used by the widget. Your own systems should use [webhooks](/docs/integrations/webhooks/) to receive conversations and leads.

## How the server knows which site is calling

The browser sends the page's `Origin` with every request. The server matches it against the allowed hosts of your registered site (see [Allowed hosts](/docs/config/allowed-hosts/)). There is no API key or secret for visitors, so there is nothing to put in the page.

If the origin does not belong to a registered site, the request is refused. The widget then does not load on that page.

## POST /api/session/init

Start a conversation. The widget calls this when it loads on a page.

**Request body (fields the server reads)**

| Field | Type | Notes |
|---|---|---|
| `websiteUrl` | string | The page the visitor is on. |
| `visitor` | object | Optional. What the page already knows about the visitor, such as `name`, `email` or `phone`. |
| `previousHistory` | array | Optional. Recent messages from this browser, so the agent keeps the thread. |

**Response 200**

```json
{
  "sessionId": "5b7c1f0e-7d2a-4f7e-9d3a-2c1b0a9e8f71",
  "siteConfig": {
    "layout": "floating",
    "primaryColor": "#F14E0A",
    "greeting": "Hi! How can I help?",
    "welcomeStyle": "minimal",
    "launcher": { "shape": "circle", "size": "md", "glow": true },
    "nudge": null,
    "preChat": null,
    "voiceInput": true
  }
}
```

`siteConfig` holds the settings from your dashboard. Fields you have not set are `null` or missing, and the widget uses its defaults. See [Config schema](/docs/api/config-schema/).

## GET /api/session/:id

Check a saved conversation and read its settings again. The widget calls this when the page loads again and a session id is already saved in the browser.

**Response 200**

```json
{
  "sessionId": "5b7c1f0e-7d2a-4f7e-9d3a-2c1b0a9e8f71",
  "createdAt": 1790000000000,
  "lastActivity": 1790000600000,
  "messageCount": 7,
  "siteConfig": { "layout": "floating" }
}
```

**Response 404** when the session has expired or does not belong to this site.

## GET /api/session/:id/messages

Return saved messages newer than a time, so the widget can show replies that arrived while the visitor was away, such as a reply from your team by email.

Query: `since` (milliseconds since epoch). Returns `{ "messages": [ { "id", "role", "text", "agentName", "channel", "ts" } ] }`.

## DELETE /api/session/:id

End a conversation. Returns `{ "success": true }`, or 404 if the session is not found for this site.

## POST /api/chat

Send one visitor message.

**Request body**

| Field | Type | Notes |
|---|---|---|
| `sessionId` | string (UUID) | The session from `session/init`. |
| `message` | string | The visitor's text. At most 5000 characters. |
| `context` | object | The current page: URL, title, visible text, and the elements the agent can use. |
| `clientMsgId` | string | Optional. The same id on a retry means the message is not handled twice. |
| `visitor` | object | Optional. Visitor details, as in `session/init`. |
| `recentHistory` | array | Optional. Recent messages, used when the server has lost its copy. |

The reply is not in this response. It arrives over the real-time channel (see [WebSocket protocol](/docs/api/websocket/)).

**Response 200**

```json
{ "messageId": "msg-1790000000000", "status": "processing" }
```

`status` tells you what happened to the message. Common values: `processing` (the agent will reply), `duplicate_ignored` (the same message was already received), `validated` (the answer to a form question was accepted), and `routing_handoff` (the message is being passed to a person on your team).

## GET /api/welcome-suggestions

Starter questions for the welcome screen, based on your site's content. Query: `websiteUrl`. Returns `{ "suggestedWelcomePrompts": [ "..." ] }`.

## GET /health

Returns `{ "status": "ok", "timestamp": "..." }`. Use it for uptime checks.

## Errors

Errors are JSON. Most have an `error` code. Many also have a `message` you can show to the visitor.

| Status | `error` | When |
|---|---|---|
| 400 | (varies) | A required field is missing or has the wrong format. |
| 402 | `site_paused_billing` | The site is paused until its subscription is active again. |
| 403 | `host_not_registered` | The page's domain is not on any registered site. The body includes a `signupUrl`. |
| 403 | `site_paused` | The owner has paused the widget. |
| 404 | (varies) | The session has expired, or it does not belong to this site. |
| 409 | `domain_unverified` | More than one account has added this domain, and the owner has not verified it yet. |
| 429 | `rate_limited` | The visitor is sending messages too quickly. Wait and try again. |
| 429 | (varies) | A message limit has been reached for this visitor or this site for now. |
| 451 | `content_policy` | The site cannot use LeFlux under the content policy. |
| 500 | (varies) | Something went wrong on our side. |
