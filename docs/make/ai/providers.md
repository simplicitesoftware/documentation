---
sidebar_position: 30
title: Providers
---

Providers
=========

Introduction
------------

A provider (object `AILlmProvider`) describes the API of an LLM provider. The providers are the catalog used by the
[LLM configuration](/make/ai/llm-configuration) page to fill in the URLs and display the settings specific to each API.

**They hold no API key**, and changing a provider does not change the configurations already saved.

The platform comes with Mistral AI, Anthropic Claude, OpenAI, Mammouth AI and Albert API.

Configuration
-------------

| Field | Required | Description |
| :--- | :--- | :--- |
| **Provider** (`aiPrvProvider`) | Yes | Unique code of the provider, value of the `AI_LLM_PROVIDER` list |
| **Default URL** (`aiPrvDefaultUrl`) | Yes | Base URL of the API, with a trailing `/` (e.g. `https://api.mistral.ai/v1/`) |
| **Models URL** (`aiPrvModelsUrl`) | No | List of the available models. On creation, default URL followed by `models` if empty |
| **Completion endpoint URL** (`aiPrvCompletionUrl`) | No | URL called for each message. On creation, default URL followed by `chat/completions` if empty |
| **Ping URL** (`aiPrvPingUrl`) | No | URL used to check the connection. On creation, default URL followed by `models` if empty |
| **Speech to text URL** (`aiPrvSttUrl`) | No | Not used yet by the chatbot |
| **Specific parameter** (`aiPrvDataModel`) | Yes | JSON describing the settings specific to the provider, `{}` if there is none |
| **Key and endpoints help** (`aiPrvHelp`) | No | Help displayed by the LLM configuration page |
| **User parameters** (`aiPrvUserParameters`) | No | No longer used: the sampling parameters are set in the [advanced configuration](/make/ai/llm-configuration#advanced-configuration) |

:::warning

The providers delivered by the platform are updated by each upgrade: your changes on them may be overwritten.
To use another URL, for example a proxy, change it in the [LLM configuration](/make/ai/llm-configuration) instead.

:::

Learn more
----------

- [LLM configuration](/make/ai/llm-configuration): provider, model and API key of the chatbot
- [Guide of the chatbot](/docs/ai/chatbot)
