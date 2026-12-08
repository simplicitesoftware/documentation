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
| `AI_CLT_USER` | [Group](/make/usersrights/groups) | Grants the three items above, see [Giving access to the users](/docs/ai/chatbot#giving-access-to-the-users) |

System parameters
-----------------

| Parameter | Description |
| :--- | :--- |
| `FEATURE_FLAGS` | The `mcp_server` flag [activates](/docs/ai/overview#activation) the chatbot |
| `AI_API_PARAM` | [LLM configurations](/make/ai/llm-configuration#advanced-configuration) |
| `AI_API_PROVIDER` | Default provider, can be overridden by each user in the settings of the chatbot |
| `AI_MUTE_TOOLS` | [Executes the tools without asking](#executing-the-tools-without-asking) |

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
