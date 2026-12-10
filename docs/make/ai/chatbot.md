---
sidebar_position: 20
title: Chatbot
---

Chatbot
=======

Introduction
------------

The chatbot is an assistant built into the UI. It answers the users from the data of the application, or changes it,
with the rights of the user who is chatting.

This page is the reference of its configuration items. To set it up, open it to users and use it, see the [guide of the chatbot](/docs/ai/chatbot).

Configuration items
-------------------

| Item | Type | Role |
| :--- | :--- | :--- |
| `AIChatBot` | [External object](/make/userinterface/externalobjects/basic) | Page of the chatbot, to add to the menu of an application |
| `OpenChat` | [Shortcut](/make/userinterface/shortcuts) | Opens the chatbot next to the current page |
| `AIMcpClientApi` | External object | Service called by the page, required to use the chatbot |
| `AIConversation` | [Business object](/make/businessobjects/business-objects) | Conversations of the users: owner, title, date of the last message, optional record |
| `AIMessage` | Business object | Messages of a conversation, written by the chatbot only |
| `PruneAIConversations` | [Cron job](/make/settings/cron-table) | Deletes the old conversations every night, see `PRUNE_AI_CHAT_DEPTH` |
| `AI_CLT_USER` | [Group](/make/usersrights/groups) | Grants the items above, see [Giving access to the users](/docs/ai/chatbot#giving-access-to-the-users) |

Each user only reads their own conversations and messages, administrators included.
A user can rename and delete their conversations; the messages are written by the chatbot only.
The conversations are listed, opened and deleted from [the history of the chatbot](/docs/ai/chatbot#conversations): the objects are not in the menu.

System parameters
-----------------

| Parameter | Description |
| :--- | :--- |
| `FEATURE_FLAGS` | The `mcp_server` flag [activates](/docs/ai/overview#activation) the chatbot |
| `AI_API_PARAM` | [LLM configurations](/make/ai/llm-configuration#advanced-configuration) |
| `AI_API_PROVIDER` | Default provider, can be overridden by each user in the settings of the chatbot |
| `AI_MUTE_TOOLS` | [Executes the tools without asking](#executing-the-tools-without-asking) |
| `PRUNE_AI_CHAT_DEPTH` | Retention period of the conversations: number of days after the last message (default `-90`, the sign is ignored), `0` to keep them. Read by the `PruneAIConversations` cron job |

Messages
--------

These texts are values of the `TEXT` [list](/make/businessobjects/Listofvalues) and can be translated like any other text:

| Code | Text |
| :--- | :--- |
| `CHATBOT_WELCOME` | Welcome message, in Markdown. It is only displayed, not sent to the model. |
| `AI_DISCLAIMER_DATA` | Data disclaimer, `[PROVIDER]` is replaced by the name of the provider |

Display in your own page
------------------------

The chatbot can be displayed in any container with `$ui.displayAIChatBot`, for example from your own external object:

```java
@Override
public Object display(Parameters params) {
	setTitle(false);
	// Chatbot without the image buttons
	return javascript("$ui.displayAIChatBot(ctn, { addImage: false, takePicture: false });");
}
```

The users of this page also need the rights of the `AI_CLT_USER` group.

The options of `$ui.displayAIChatBot`:

| Option | Default | Role |
| :--- | :--- | :--- |
| `specialisation` | | Specialisation of the assistant |
| `disclaimer` | Text `AI_DISCLAIMER_DATA` | Data disclaimer displayed above the messages (HTML) |
| `conversation` | New ID | ID of the conversation |
| `addImage`, `takePicture`, `speech` | `true` | Buttons to add an image, take a photo and dictate |
| `conversations` | `true` | History of the conversations and title of the conversation. Set to `false` for a simple chat in your page |

The last argument receives the chatbot once displayed. Without the history, you can start a new conversation with your own button:

```javascript
$ui.displayAIChatBot(ctn, { conversations: false }, bot => {
	ctn.prepend($tools.button({ name: "myNewChat", label: "New chat", click: () => bot.newConversation() }));
});
```

`bot.focus()` puts the focus on the message input. It is done when the chatbot is displayed in a visible container.

Executing the tools without asking
----------------------------------

When the system parameter `AI_MUTE_TOOLS` is set to `true`, the assistant executes all the tools by itself and only displays its final answer.
It can be set for the instance or for a user, who must reconnect for the change to apply.

:::warning

In this mode **nobody confirms the changes** made by the assistant, including deletions.
Only the rights of the user and the **Forbidden** tools limit it.
Prefer the **Always** permission on the reading tools.

:::

Learn more
----------

- [Guide of the chatbot](/docs/ai/chatbot)
- [Skills and static prompts](/docs/ai/skills): teach the assistant the tasks of your application
