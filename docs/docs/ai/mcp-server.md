---
sidebar_position: 20
title: MCP server
---

MCP server
==========

An MCP Server is a lightweight bridge that exposes an application's capabilities as a set of callable tools, following the Model Context Protocol
designed to add relevant context to AI models (LLM).

In Simplicité's case, this means any MCP-compatible LLM can connect to a running Simplicité instance and interact with it autonomously:
exploring a module's structure, reading and writing business objects, managing records, and even editing server-side Java code,
all through natural-language requests instead of manual configuration or scripting.

The server is used in two ways:

- by the [built-in chatbot](./chatbot.md), available in the Simplicité UI without installing anything;
- by an external LLM client (Claude, Mistral, an IDE...): see [Connect an LLM client](./mcp-clients.md).

In both cases the LLM works with the rights of the connected user.

Endpoint
--------

Once the AI features are [activated](./overview.md#activation), the MCP server is available for the external clients at:

```text
YOUR_URL/api/mcp
```

It requires an [authentication](./mcp-clients.md#authentication), and is not available to the public user.

Tools
-----

The Simplicité MCP Server exposes a set of tools to any compatible LLM, organized into four categories, enabling it to interact with a Simplicité
application autonomously.

Discovery tools (`find_object_by_name`, `get_ai_doc`, `get_languages`...) let the LLM navigate a module: understand its structure, identify business
objects, and orient itself before acting.

CRUD tools read and change the application's data, and run its business actions.

Designer tools such as `edit_object_code` and `add_fields_to_object` directly modify the configuration or the code of the application.

Finally, `get_skill` is the contextualization tool: it loads a targeted prompt into the LLM's context based on the nature of the request.

| Tool | Category | Description |
| :--- | :--- | :--- |
| `get_skill` | Contextualization | Lists the available skills (`?`) or loads one of them into the LLM's context, based on the request type. |
| `find_object_by_name` | Discovery | Resolves a user-friendly name, in any installed language, to the technical object code. Call first when the technical name is uncertain. |
| `get_languages` | Discovery | Lists the installed languages, the user's language and the default one. Call before creating any label or translation. |
| `get_ai_doc` | Discovery | Compact, LLM-optimized documentation: list of the accessible modules, then a module, an object (fields, states, actions, hooks) or an enum. Preferred over `get_md_documentation`. |
| `get_md_documentation` | Discovery | Human-readable Markdown description of a module. More verbose than `get_ai_doc` — use only when more detail is needed. |
| `get_physical_mapping` | Discovery | Physical database mapping of a module. |
| `search_records` | CRUD | Searches records and returns JSON with `row_id` values. |
| `count_records` | CRUD | Counts records for a business object with optional filters. |
| `get_document_content` | CRUD | Extracts the text of the documents attached to a record (PDF, Word, Excel, PowerPoint, text...). Images have no text content. |
| `create_records` | CRUD | Creates one or more records in a single call. An object with a state model can only be created in its initial state. |
| `update_record` | CRUD | Updates an existing record by `row_id`, with the same rules as the form: a read-only field or a record that cannot be updated is refused with an explicit error. |
| `delete_record` | CRUD | Deletes a record (irreversible), with the same rules as the form: a record that cannot be deleted is refused. |
| `call_action` | CRUD | Invokes a server-side action granted to the user, on an object or a record. Prefer over manual field updates when an action exists. |
| `get_object_code` | Designer | Retrieves the full Java source of a business object or an external object. Always call before editing. |
| `edit_object_code` | Designer | Targeted search-and-replace in the Java source of a business object, an external object, a shared code or an adapter. Preferred over `set_object_code` for partial edits. |
| `set_object_code` | Designer | Replaces the full Java source of a business object or an external object. |
| `add_fields_to_object` | Designer | Adds fields to a business object (idempotent). Handles field, object-field link, and translations in a single call. |
| `clear_cache` | Designer | Clears the cache of the instance to apply a configuration change. **Disconnects every user.** |
| `commit_module` | Designer | Commits a module in its Git repository on the instance, created if needed, and returns its clone URL. |

:::warning[Designer tools]

The following tools are only available to **designer/administrator** users **and** when the instance is in [development mode](../security.md#development-mode):
`get_object_code`, `set_object_code`, `edit_object_code`, `add_fields_to_object`, `get_md_documentation`,
`get_physical_mapping`, `commit_module` and `clear_cache`.

Otherwise they are not listed by the server and any call to them is refused.

:::

Intended Workflow
-----------------

To interact effectively with Simplicité, the LLM should follow this lifecycle:

1. **Discovery**:
   - Call `get_ai_doc(name, type="module")` to explore a module's objects, then `get_ai_doc(name, type="object", sections=[...])`
     to get fields, states, actions, or hooks for a specific object. Fall back to `get_md_documentation` only if more detail is needed.
   - To create or edit Java logic, first call `get_object_code` to read the current source,
     then use `edit_object_code` for targeted changes or `set_object_code` for full rewrites.
2. **Identification**:
   - If the technical object name is uncertain, resolve it with `find_object_by_name` first.
   - Use `search_records` with filters to locate specific records and retrieve their `row_id`.
3. **Operation**:
   - Create records with `create_records` (supports batch).
   - Add fields with `add_fields_to_object` (idempotent — safe to re-run), with their labels in every language returned by `get_languages`.
   - Update or delete individual records with `update_record` / `delete_record` using the `row_id` from step 2.
   - Trigger business logic with `call_action` rather than manual field updates when an action exists for the operation.
   - Change the state of a record with `update_record` on its status field: only the transitions of the state model are accepted.
4. **Delivery** (designers):
   - Apply the configuration changes with `clear_cache`, then commit the module with `commit_module`.

Guiding the LLM towards best practices
--------------------------------------

In theory, an LLM could handle any request by freely combining discovery and manipulation tools. In practice, Simplicité often offers several ways to
accomplish the same thing — and without guidance, the LLM may take incorrect paths or produce inconsistent, even non-functional results.

Skills solve this problem. Each skill is a targeted prompt that gives the LLM the right approach for a given type of request,
avoiding the trial-and-error exploration phase.
To understand better when to use them, see [Skills and static prompts](./skills.md).

Improving over time
-------------------

When an LLM handles a request, it either succeeds on the first try or requires several attempts.
In the latter case, once the task is done, the agent offers to write a skill for that type of request,
or to improve the skill it used. It does so for every user allowed to write skills: designers,
administrators, and the business users of the groups you open it to.
The skill is then stored as an [AI prompt](/make/ai/ai-prompts) and, once granted to the right groups (or made public),
becomes immediately available for all similar requests going forward.
The system therefore becomes more reliable the more it is used.
See [Skills and static prompts](./skills.md), including how to let business users write their own skills.
