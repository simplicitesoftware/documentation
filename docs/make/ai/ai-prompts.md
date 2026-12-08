---
sidebar_position: 10
title: AI prompts
---

AI prompts
==========

Introduction
------------

An AI prompt (object `AIPrompt`) is an instruction given to the LLM that works on your application, in the [chatbot](/make/ai/chatbot)
or in an [external client](/docs/ai/mcp-clients). It is either:

- a **skill**, loaded by the LLM only when it matches the request of the user;
- a **static** prompt, always present in the context of the LLM.

:::tip

To choose between both and write an efficient prompt, see [Skills and static prompts](/docs/ai/skills).

:::

Configuration
-------------

![Form of an AI prompt](img/ai-prompt.png)

| Field | Required | Description | Default |
| :--- | :--- | :--- | :--- |
| **Name** (`aiProName`) | Yes | Unique technical name, used by the LLM to load the skill | - |
| **Active** (`aiProIsActive`) | Yes | An inactive prompt is not given to the LLM | Yes |
| **Type** (`aiProType`) | Yes | Skill (`STA`) or static (`SYS`) | Skill |
| **Visibility** (`aiProVisibility`) | Yes | Public (`PUB`) or [restricted](/docs/ai/skills#visibility-and-permissions) (`RES`) to some groups | Restricted |
| **Description** (`aiProDescription`) | No | For a skill, text used by the LLM to decide whether to load it: use the words of the users | - |
| **Order** (`aiProOrder`) | No | Position among the other prompts, see [Ordering](/docs/ai/skills#ordering) | - |
| **Content** (`aiProContent`) | Yes | Text given to the LLM, in Markdown | - |
| **Module** | Yes | [Module](/make/project/module) to which the prompt belongs | - |

The permissions of a restricted prompt are set in the **Permissions** panel of its form, and its changes are kept in its history.

The rules are explained in the guide:

- [Visibility and permissions](/docs/ai/skills#visibility-and-permissions): who can use a prompt, and when a change applies
- [Skills provided by the platform](/docs/ai/skills#skills-provided-by-the-platform): read-only prompts of the `AIUser` module
- [Letting business users write skills](/docs/ai/skills#letting-business-users-write-skills): rights of the skill authors

Learn more
----------

- [Skills and static prompts](/docs/ai/skills): when and how to write them, troubleshooting
- [MCP server](/docs/ai/mcp-server): tools available to the LLM
