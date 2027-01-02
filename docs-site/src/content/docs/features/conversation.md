---
title: Conversations
description: How the agent handles a visitor's message, keeps a multi-step task going, and what happens when it cannot finish.
---

Each message from a visitor goes through the same steps. The agent reads the message, the page the visitor is on, and your site's content. Then it replies in the visitor's language, and if the request needs action on the page, it performs the steps.

## One message, one turn

A visitor message starts a turn. The turn may be a simple answer, such as the opening hours from your contact page. It may also be a task with several steps, such as booking an appointment.

For a task, the agent keeps going after each step. It looks at the page again, and decides what comes next. It stops when the task is done and says what it did, when it needs something from the visitor, or when it cannot make progress.

## When the agent needs something

If the agent needs a detail to finish, such as an email address for a form, it asks for it in the chat. The visitor's answer is used to carry on.

## Sending a new message

If the visitor sends a new message while the agent is still working, the current task stops and the agent starts on the new message. The visitor can also stop the agent with the Stop button or the Esc key. See [Watching and stopping the agent](/docs/features/watch-and-control/).

## When the agent cannot finish

The agent will not keep trying forever. If it stops making progress, it says so, and suggests a next step the visitor can take. If your team takes live chats, that next step can be a handoff to a person.

The chat shows a short summary when a task ends. If the agent did some of the work, the summary says so.

## When the visitor wants a person

A question about refunds, returns or support is answered from your site like any other. A visitor who asks for a person, or wants their own money back, is passed to your team at once. If nobody is available, the chat says so, saves the request and tells the visitor where the answer will come. The visitor can keep chatting with the agent in the meantime.

Asked whether it is a person, the agent says that it is an AI assistant.

## Memory within a visit

The agent keeps the conversation in mind while the visitor stays in the same browser. The conversation is kept in the browser for up to 24 hours. See [Session persistence](/docs/features/sessions/).

## Replies appear as they are written

Replies appear word by word while the agent writes them. See [Streaming replies](/docs/features/streaming/).
