---
sidebar_position: 10
title: AI in Simplicité
---

:::danger[Warning]
The AI features are [v7 features](../../versions/release-notes/v7-0.md). They are still in **ALPHA**: they will be completed and improved,
and so will this documentation.
:::

AI in Simplicité
================

Simplicité lets a large language model (LLM) work on your applications: answer questions about the data, change records, run business actions,
and even design the application itself.

| Component | Role |
| :--- | :--- |
| [MCP server](./mcp-server.md) | Exposes the application to an LLM as a set of tools |
| [Chatbot](./chatbot.md) | Assistant built into the Simplicité UI, which uses the MCP server |
| [LLM clients](./mcp-clients.md) | Claude, Mistral, an IDE... connected to the MCP server from outside |
| [Skills and static prompts](./skills.md) | Teach the LLM the tasks and the rules of your application |

```mermaid
flowchart LR
    U[User] --> C[Chatbot]
    U --> E[External LLM client]
    C --> M[MCP server]
    E --> M
    S[Skills and static prompts] --> M
    M --> A[Application data and configuration]
```

Whatever the way, the LLM works with **the rights of the connected user**.

Activation
----------

The AI features are **inactive by default**. To activate them, add the `mcp_server` flag to the `FEATURE_FLAGS`
[system parameter](/make/settings/system-parameters), then clear the cache:

```json
{
	"mcp_server": true
}
```

Without this flag, the MCP server answers with a 404 error and the chatbot cannot be opened.

Where to start?
---------------

| You want to... | Read |
| :--- | :--- |
| Give an assistant to the users of an application | [Chatbot](./chatbot.md) |
| Design an application with your favorite LLM client | [Connect an LLM client](./mcp-clients.md), then the [tutorial](./tutorial.md) |
| Know what the LLM can do, and for whom | [MCP server](./mcp-server.md) |
| Improve the answers of the LLM on your application | [Skills and static prompts](./skills.md) |

The `AI` module
---------------

The skills, the chatbot and its configuration are provided by the system module `AI`, installed with the platform.
Its screens are in the _AI_ menu:

| Menu | Reference |
| :--- | :--- |
| _AI prompts_ | [AI prompts](/make/ai/ai-prompts) |
| _Chatbot_ | [Chatbot](/make/ai/chatbot) |
| _Providers_ | [Providers](/make/ai/providers) |
| _LLM Configuration_ | [LLM configuration](/make/ai/llm-configuration) |

The rights are carried by these groups:

| Group | Rights |
| :--- | :--- |
| `AI_CLT_USER` | Use the chatbot |
| `AI_CLT_ADMIN` | Use the chatbot and configure the LLM. Included in `ADMIN`. |
| `AI_SKILL_AUTHOR` | Create and update the skills of their own business group |
| `AI_SKILL_MANAGER` | Create, update and delete the skills of their own business group |

Include them in the groups of your application with a [profile](/make/usersrights/profiles).

### Former `McpServer` module

This module was named `McpServer` in the first alpha versions. The upgrade renames the existing records,
but your own code, skills and module exports must use the new names:

| Former name | New name |
| :--- | :--- |
| Modules `McpServer`, `McpServerUser` | `AI`, `AIUser` |
| Objects `McpPrompt`, `McpPromptAccess`, `McpPromptHistoric` | `AIPrompt`, `AIPromptAccess`, `AIPromptHistoric` |
| Fields `mcpPro...` (e.g. `mcpProName`) | `aiPro...` (e.g. `aiProName`) |
| Object `LlmProvider` | `AILlmProvider` |
| External objects `LlmSetup`, `AiMcpClientApi`, `McpCounters` | `AILlmSetup`, `AIMcpClientApi`, `AICounters` |
| Groups `MCP_GROUP`, `MCP_CLT_USER`, `MCP_CLT_ADMIN`, `MCP_SKILL_AUTHOR`, `MCP_SKILL_MANAGER` | `AI_GROUP`, `AI_CLT_USER`, `AI_CLT_ADMIN`, `AI_SKILL_AUTHOR`, `AI_SKILL_MANAGER` |
| Domain `McpDomain` | `AIDomain` |
| System parameter `MCP_MUTE_TOOLS` | `AI_MUTE_TOOLS` |
