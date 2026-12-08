---
sidebar_position: 40
title: LLM configuration
---

LLM configuration
=================

Introduction
------------

The LLM configuration defines the provider, the model and the API key used by the [chatbot](/make/ai/chatbot).
It is not needed by the external LLM clients connected to the [MCP server](/docs/ai/mcp-server), which use their own model.

The page _AI > LLM Configuration_ (external object `AILlmSetup`) is granted to the `AI_CLT_ADMIN` [group](/docs/ai/overview#the-ai-module).

:::tip[Quick Start]

For a step-by-step walkthrough, see [Configuring the LLM](/docs/ai/chatbot#configuring-the-llm).

:::

Configuration
-------------

![LLM configuration page](img/llm-configuration.png)

| Setting | Description |
| :--- | :--- |
| **Provider** | One of the [providers](/make/ai/providers) |
| **Model** | One of the models available with your API key. It must support tool calls (_function calling_). |
| **Data disclaimer** | Displays a message above the conversation, warning the users that their data is sent to the provider |
| **Max token** | Maximum number of tokens of **one answer**. A low value truncates the long answers. |
| **History depth** | Not applied yet: the whole conversation is sent to the model, see [Conversation context](/docs/ai/chatbot#conversation-context) |
| **API key** | Stored on the server and not displayed again by this page. Leave it empty to keep the current key when you change another setting. |
| **Completion endpoint URL** | URL called for each message |
| **Models URL** | URL listing the available models |
| **Ping URL** | URL called to check the connection each time the chatbot is opened. Enter `/` to disable this check: **if it is empty, the chatbot cannot be opened**. |
| **Speech to text URL** | Not used yet: dictation is not available in the chatbot |

Some settings are specific to a provider, such as the workspace ID for Anthropic or the organization and project IDs for OpenAI.

Behavior
--------

- The configuration is tested with the **Ping URL** when it is saved.
- **One configuration is stored per provider.** Saving another provider keeps the existing configurations.
- The last provider saved becomes the default one of the instance, stored in the system parameter `AI_API_PROVIDER`.
  Each user can choose another configured provider in the [settings of the chatbot](/docs/ai/chatbot#settings-and-tool-permissions).

Advanced configuration
----------------------

The configurations are stored as a JSON array in the private [system parameter](/make/settings/system-parameters) `AI_API_PARAM`:

```json
[
  {
    "provider": "mistral",
    "model": "mistral-medium-latest",
    "completion_url": "https://api.mistral.ai/v1/chat/completions",
    "api_key": "YOUR_API_KEY",
    "model_url": "https://api.mistral.ai/v1/models",
    "ping_url": "https://api.mistral.ai/v1/models",
    "default_max_token": 5000,
    "context_window": 128000,
    "showDataDisclaimer": true
  }
]
```

Some optional keys can only be set there. They are kept when the configuration is saved again from the page:

| Key | Description |
| :--- | :--- |
| `context_window` | Maximum size of a conversation for the model, in tokens (see the documentation of the provider). It enables the [automatic compaction](/docs/ai/chatbot#conversation-context). |
| `temperature`, `top_p`, `frequency_penalty`, `presence_penalty` | Sampling parameters, sent as is to the provider. Some models refuse them. |
| `reasoning_effort` | Reasoning effort, OpenAI only. It is removed when the model or the completion URL changes. |

For Anthropic Claude, the configuration must also contain `"ClaudeAPI": true` (added by the page).

### With an environment variable

To keep the API key out of the database, give the whole value of the parameter in the
`SIMPLICITE_SYSPARAM_AI_API_PARAM` [environment variable](/make/settings/system-parameters):

```yaml
environment:
  SIMPLICITE_SYSPARAM_AI_API_PARAM: |
    [{
      "provider": "mistral",
      "model": "mistral-medium-latest",
      "completion_url": "https://api.mistral.ai/v1/chat/completions",
      "api_key": "${MISTRAL_API_KEY}",
      "ping_url": "https://api.mistral.ai/v1/models",
      "default_max_token": 5000,
      "context_window": 128000,
      "showDataDisclaimer": true
    }]
```

The _LLM Configuration_ page can no longer change the configuration in this case.

Learn more
----------

- [Chatbot](/docs/ai/chatbot): configuration steps, access rights and use
- [System parameters](/make/settings/system-parameters): overrides and environment variables
