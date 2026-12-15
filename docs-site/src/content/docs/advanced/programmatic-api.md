---
title: Programmatic API
description: The JavaScript API on window.LeFlux, the browser events the widget sends, and the script attributes you can set.
---

The widget exposes a small API on `window.LeFlux`. Use it to open and close the chat from your own buttons, send messages, pass in what you already know about the visitor, and listen for what happens in the chat.

## Availability

`window.LeFlux` is set once the widget has loaded. Wait for the `leflux:ready` event before you call it:

```js
window.addEventListener('leflux:ready', (event) => {
  console.log('LeFlux is ready', event.detail);
  window.LeFlux.open();
});
```

Before that event, `window.LeFlux` may be undefined.

## Methods

### Showing and hiding the chat

| Method | What it does |
|---|---|
| `LeFlux.open()` | Opens the chat panel. Does nothing if it is already open. |
| `LeFlux.close()` | Closes the chat panel. |
| `LeFlux.toggle()` | Opens the panel if it is closed, and closes it if it is open. |
| `LeFlux.dock()` / `LeFlux.undock()` | Switches the chat between the floating panel and the docked side panel. |
| `LeFlux.showLauncher(visible)` | Shows or hides the chat button on this page only. The dashboard setting is not changed, so a page reload brings back the saved setting. |

Example: open the chat from your own "Need help?" button.

```js
document.querySelector('#help-button').addEventListener('click', () => {
  window.LeFlux.open();
});
```

### Talking to the chat

| Method | What it does |
|---|---|
| `LeFlux.send(text)` | Sends `text` as if the visitor had typed it and pressed Enter. Empty text is ignored. |
| `LeFlux.ask(text)` | The same as `send()`. |
| `LeFlux.clearConversation()` | Clears the saved conversation in this browser and starts a new one. Useful for a "Reset chat" button, or after the visitor logs out. |

Example: an "Ask about pricing" link on your page.

```js
document.querySelector('#pricing-question').addEventListener('click', () => {
  window.LeFlux.open();
  window.LeFlux.send('What do your plans cost?');
});
```

### Telling the widget who the visitor is

| Method | What it does |
|---|---|
| `LeFlux.identify({ name, email, phone })` | Passes in details your site already knows about the visitor. Values that do not look right are dropped. Returns the values that were accepted. |
| `LeFlux.setVisitorData({ ... })` | Saves details in this browser, so the agent does not ask for them again. |

```js
window.LeFlux.identify({ name: 'Sara Khan', email: 'sara@example.com' });
```

Details saved in the browser are kept for 30 days. Use `identify()` on pages where your site already knows who is logged in. The agent then does not ask for them, and they are part of the conversation your team and your [webhooks](/docs/integrations/webhooks/) receive.

### Page and layout

| Method | What it does |
|---|---|
| `LeFlux.reindex()` | Rescans the page for the elements the agent can use. The widget already does this when the page changes. Call it only after a change the widget could not see. |
| `LeFlux.destroy()` | Removes the widget from the page. To load it again, reload the page. |

### Owner methods

These matter only when the site owner is previewing the widget on their own site.

| Method | What it does |
|---|---|
| `LeFlux.isOwner()` | `true` when the server has confirmed that the visitor is the site owner. |
| `LeFlux.refreshOwnerMode()` | Checks owner mode again. Returns a promise of `true` or `false`. |
| `LeFlux.adminLogout()` | Leaves owner mode and removes the owner token from this browser. |

## Reading the state

| Method | Returns |
|---|---|
| `LeFlux.isReady()` | `true` once the chat is loaded and has a session. |
| `LeFlux.isOpen()` | `true` if the chat panel is open. |
| `LeFlux.isExpanded()` | `true` if the chat is in the docked side panel. |
| `LeFlux.getLanguage()` | The language code the chat is using, such as `en`. |
| `LeFlux.getSessionId()` | The current conversation id, or `null` before the widget is ready. |
| `LeFlux.getState()` | All of the above in one object. |

`getState()` returns:

```js
{
  ready: true,
  open: false,
  expanded: false,
  conversation: 'idle',     // for example 'idle', 'typing', 'processing', 'awaiting-input'
  language: 'en',
  sessionId: '...',
  layout: 'floating',
  host: 'example.com'
}
```

## Subscribing to events

`LeFlux.on(name, handler)` listens for one of the events below. It returns a function that stops listening:

```js
const stop = window.LeFlux.on('reply', (event) => {
  console.log('The agent said:', event.detail.text);
});

// Later:
stop();
```

`LeFlux.off(name, handler)` stops listening when you still have the handler.

You can also use `window.addEventListener('leflux:<name>', handler)` directly.

## Events

Each event is a `CustomEvent` on `window`. Its `detail` holds the values listed.

| Event | When it fires | `detail` |
|---|---|---|
| `leflux:ready` | The widget is loaded. | The `getState()` object. |
| `leflux:open` | The chat panel opens. | `source`: what opened it. |
| `leflux:close` | The chat panel closes. | `source`: what closed it. |
| `leflux:expand` | The chat is docked into the side panel. | |
| `leflux:collapse` | The chat returns to the floating panel. | |
| `leflux:layout-change` | The layout changes. | `layout` |
| `leflux:message` | The visitor sends a message. | `text`, `ts`, `sessionId` |
| `leflux:reply` | The agent finishes a reply. | `text`, `ts`, `isQuestion`, `isError`, `sessionId`. Replies from a person on your team also have `from` and `agentName`. |
| `leflux:typing-start` | The agent starts to reply. | |
| `leflux:typing-end` | The agent stops typing. | |
| `leflux:state-change` | The chat moves to a new state. | `state`, `prev`, `ts` |
| `leflux:language-detected` | The language of the chat changes. | `lang`, `prev` |
| `leflux:action` | The agent is about to perform a step on the page. | `type`, `target`, `description` |
| `leflux:navigating` | The agent is about to move to another page. | `url`, `method` |
| `leflux:task_complete` | A task has finished. | `summary` |
| `leflux:error` | Something went wrong in the chat. | `message`, optional `code` |
| `leflux:identify` | The visitor gives their details in the pre-chat form. | The accepted fields and `source`. |
| `leflux:admin` | Owner mode turns on or off. | `on` |
| `leflux:handoff-requested` | The visitor asked for a person. | |
| `leflux:agent-joined` | A person on your team joins the chat. | |
| `leflux:agent-message` | A person on your team sends a message. | |
| `leflux:agent-left` | The person on your team leaves the chat. | |
| `leflux:destroy` | `LeFlux.destroy()` has finished. | |

Example: send each visitor message to your own analytics.

```js
window.addEventListener('leflux:message', (event) => {
  analytics.track('chat_message', { text: event.detail.text });
});
```

## Script attributes

Some options are read from the `<script>` tag when the widget loads.

| Attribute | Effect |
|---|---|
| `data-preview="true"` | Shows the widget without making any network calls. Used for visual testing. |
| `data-debug="true"` | Turns on the widget's console logs on a live site. |

Other `data-*` attributes on the snippet are covered in the install guides for each platform.

## Server-side integrations

The JavaScript API runs in the visitor's browser. To send conversations, leads and handoffs to your own systems, use [webhooks](/docs/integrations/webhooks/). Webhooks are signed and sent as they happen.
