---
sidebar_position: 40
title: Chatbot
---

Chatbot
=======

The chatbot is an assistant built into the Simplicité UI. Users ask questions or give instructions in natural language,
and the assistant answers from the application's data, or changes it, with the tools of the [MCP server](./mcp-server.md).

- It works with **the rights of the user who is chatting**: it never reads or changes more than the user can.
- It asks the user **before using a tool**, unless the user decides otherwise.
- It uses the **LLM provider of your choice**, with your own API key.
- It follows the [skills](./skills.md) of the application.
- It keeps the **conversations** of each user, who can resume them later.

![Conversation with the chatbot](./img/chatbot/conversation.png)

Prerequisites
-------------

1. The AI features are [activated](./overview.md#activation).
2. You have an API key of a supported provider.
3. The server can reach the URLs of this provider, and **its own URL** (the one used by the users' browsers):
   the chatbot calls the MCP server of the instance through it.

Configuring the LLM
-------------------

The provider is configured in _AI > LLM Configuration_ (external object `AILlmSetup`).
It requires the `AI_CLT_ADMIN` [group](./overview.md#the-ai-module).

1. Select the **Provider**. Its default URLs are filled in, and a help text explains where to find the API key for some providers.
2. Enter the **API key**.
3. Click on **Fetch models**: the key is checked with the provider, and the other settings are displayed.
4. Select the **Model** and adjust the settings if needed.
5. Click on **Confirm**. The configuration is saved, then the connection to the provider is tested and the result is displayed.

All the settings, the options only available in JSON and the configuration with an environment variable are described in
[LLM configuration](/make/ai/llm-configuration).

To let the users choose between several providers, repeat these steps for each of them:
see [how the configurations are stored](/make/ai/llm-configuration#behavior).

Giving access to the users
--------------------------

To open the chatbot to the users of an application:

1. Include the `AI_CLT_USER` [group](./overview.md#the-ai-module) in the application's group with a [profile](/make/usersrights/profiles).
   Do not copy its permissions: the rights added by a later version would be missing.
2. Clear the cache and ask the users to reconnect.
3. Test with a **real user of the group**, not with a designer, who has more rights.

The users then open the chatbot with the **Chat** shortcut, next to their current page. You can also add the external object `AIChatBot`
to the menu of the application. Do not grant the _AI_ domain to business groups: it also holds the configuration pages.

:::tip

The assistant uses the labels of the application in the user's language. A missing translation is as visible in the chat as on the screens.

:::

Using the chatbot
-----------------

When the chatbot opens, the focus is on the message input.
Type a message and press <kbd>Enter</kbd> to send it, or <kbd>Shift</kbd> + <kbd>Enter</kbd> to add a line.
The **+** button gives access to the other actions: add an image, take a photo, and open the settings.

![Actions and context of the conversation](./img/chatbot/options.png)

An image is sent with its message only, and is not kept in the conversation: describe what matters in it if you want to refer
to it later.

### Conversations

The conversations are saved: the button at the top left of the chatbot opens the **history** of your conversations,
the last used first.

- **New conversation**, at the top of the history, starts a new one. It is saved with its first message, and its title is the beginning of this message.
- A click on a conversation **resumes** it: its messages are displayed again, and the assistant remembers the whole conversation.
- The pen and the bin of a conversation **rename** or **delete** it. A deleted conversation cannot be restored.

When the chatbot is narrow, the history is displayed above the messages and closes once a conversation is chosen.
It also closes with a click outside of it.

A resumed conversation displays:

- the messages and the answers, and the answers that were stopped or that failed;
- the tools proposed by the assistant, with your answer: accepted, refused, or not answered when you sent another message instead.
  The results of the tools are not displayed;
- the place where it was [compacted](#conversation-context).

If the conversation ended on tools waiting for your answer, you can still accept or refuse them, and the assistant continues.
The tools set to **Always** in the [settings](#settings-and-tool-permissions) are asked too: resuming a conversation never runs a tool by itself.

The conversations are deleted automatically after a period without new message, see [Data and privacy](#data-and-privacy).

### Using the keyboard

The chatbot can be used without a mouse. The tab order is: the message input, the **+** button, the context, **Send**, then the button of the history.

- Opening the history puts the focus on **New conversation**. The next <kbd>Tab</kbd> goes to the list of the conversations:
  <kbd>↑</kbd> and <kbd>↓</kbd> move from one conversation to another, <kbd>Home</kbd> and <kbd>End</kbd> to the first and the last one,
  and <kbd>Tab</kbd> reaches the rename and delete buttons of the current one.
- When the history is displayed above the messages, <kbd>Esc</kbd> closes it and puts the focus back on its button.
- The chatbot is a landmark named _AI assistant_, and the title of the conversation is a heading.

### Accepting or refusing a tool

When the assistant needs to read or change data, it proposes one or several tools with their parameters.
Nothing is executed until you have accepted or refused each of them.

![Tool waiting for an answer](./img/chatbot/tool_approval.png)

If you refuse a tool, the assistant is told so and asks you how to continue.

### Stopping the assistant

While the assistant is working, the **Send** button is replaced by a **Stop** button.

![Stop button](./img/chatbot/stop.png)

The assistant then stops calling the model and the tools. Keep in mind that:

- a tool already running ends normally, and the **changes already made are not undone**;
- the assistant may not remember the request you stopped, nor the last tools it used: repeat what matters in your next message.

### Settings and tool permissions

The settings let each user choose the provider, when several are configured, and the permission of each tool:

| Permission | Effect |
| :--- | :--- |
| **Ask** (default) | The user accepts or refuses each use of the tool |
| **Always** | The tool is executed without asking |
| **Forbidden** | The tool is not proposed to the assistant |

![Tool permissions](./img/chatbot/tool_permissions.png)

The tools are grouped by risk: _Read and search_, _Modify data_, and _Developer tools_ (only for designers, in
[development mode](../security.md#development-mode)). The permission of a group applies to all its tools,
and the arrow shows the permission of each tool.

:::tip

Setting _Read and search_ to **Always** makes the conversation much smoother, and you still confirm every change.

:::

These permissions can only restrict what the assistant does: they never give it more rights than the user has.

### Conversation context

The whole conversation is sent to the model with each message. The longer it is, the more tokens it uses.
The pie chart button displays its size, the model, and the tokens used by the last answer.

A long conversation can be **compacted**: the assistant replaces the previous messages by a summary and continues from it.
The messages stay displayed, also when the conversation is resumed later, with a mark where the compaction took place.
The details missing from the summary are lost for the assistant.

- **Manually**, with the button of the context panel.
- **Automatically**, after an answer, when the conversation reaches 80% of the
  [`context_window`](/make/ai/llm-configuration#advanced-configuration) of the configuration.
  Without this key, the gauge uses a default maximum of 250k tokens and there is no automatic compaction.

Customizing the chatbot
-----------------------

Use [skills and static prompts](./skills.md) to teach the assistant the tasks and the rules of your application.
You can also [let the business users write their own skills](./skills.md#letting-business-users-write-skills) from the chat.

The messages, the display in your own page and the execution of the tools without confirmation are described in
[the reference of the chatbot](/make/ai/chatbot).

Data and privacy
----------------

- The messages, the images and the **results of the tools** (so the data of the application read by the assistant) are sent to the LLM provider.
  Check its terms of use, in particular the data retention and the use of your data to train models.
- The conversations are also stored on the instance: the text of the messages, the tools used with their parameters and their results.
  The images are not stored.
- Each user only sees their own conversations, administrators included.
- A user deletes their conversations from the history of the chatbot. Deleting a user also deletes their conversations.
- The conversations without new message for **90 days** are deleted every night by the `PruneAIConversations`
  [cron job](/make/settings/cron-table). The period is set by the `PRUNE_AI_CHAT_DEPTH`
  [system parameter](/make/ai/chatbot#system-parameters): a number of days, `0` to keep the conversations.
  Set it according to your data retention policy (GDPR).

Troubleshooting
---------------

| Symptom | Likely cause |
| :--- | :--- |
| "AI features are disabled" | The `mcp_server` feature flag is not active. |
| "Your AI assistant has not been configured yet, or is not configured correctly" | No LLM is configured, the provider refuses the API key or cannot be reached from the server, or the ping URL is empty. |
| The chatbot is not available for a user | Their group does not include `AI_CLT_USER`, or they have not reconnected since. |
| The chatbot opens but every message fails | The server cannot reach its own URL, or the provider refuses the request: the detail is displayed below the error and in the server logs. |
| "The usage limit of the AI provider is reached" | Limit of your subscription. Wait, compact the conversation, or use another provider. |
| "Your session has ended (the cache has been cleared)" | The cache was cleared during the request, by the assistant itself or by someone else. Reload the page. |
| The answers are truncated | **Max token** is too low. |
| The assistant says that it cannot access some data | The user has no right on it: the assistant has the same rights. |
| The assistant never uses the tools | The model does not support tool calls, or the tools are **Forbidden** in the settings. |
| A conversation is missing from the history | It was deleted, by the user or after the retention period (`PRUNE_AI_CHAT_DEPTH`). |
| A conversation is not saved | Check the server logs for "Unable to store the messages": the chatbot still answers, but the messages are not kept. |
