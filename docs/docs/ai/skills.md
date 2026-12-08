---
sidebar_position: 50
title: Skills and static prompts
---

Skills and static prompts
=========================

An [AI prompt](/make/ai/ai-prompts) (object `AIPrompt`, menu _AI > AI prompts_) is memory you give the agent, whether it is an external
LLM client or the [built-in chatbot](./chatbot.md). It comes in two modes, **skill** and
**static**, written the same way but delivered to the agent very differently.

Pick the wrong mode and you either burn context on every single request or make a critical
instruction invisible until it is too late to matter.

Which mode do I need?
-------

> **Does this apply to every task the agent will ever do ?** : **static**
>
> **Does this apply to a specific use ?** : **skill**

Most content belongs in a skill.

Skill mode (`STA`)
--------

:::note

The code of the _Skill_ type (`aiProType`) is `STA`, for "starter", which predates the "skill" naming.
They refer to the same thing.

:::

A skill is not preloaded. The agent discovers it by calling `get_skill("?")`, which returns
the catalog of names and descriptions, then loads the body with `get_skill("<name>")` only
when the task looks relevant.

`get_skill` only serves skills: a static prompt is never listed in the catalog and cannot be
loaded by name either.

Two consequences follow:

- **Changes take effect immediately.** The body is read fresh from the database on every
  call, so you can iterate without restarting anything.
- **The description does all the work.** `aiProDescription` is the only signal the agent
  has when deciding whether to load the skill. A vague description means a skill that is
  correct, granted, active, and never used. See [Writing the description](#writing-the-description).

Use a skill for anything task-specific: a playbook for one kind of request, a niche
convention, a multi-step procedure with an order that matters.

Static mode (`SYS`)
-------

A static prompt sits in the agent's context on every request, relevant or not.

Static prompts are compiled into the server's instructions once, at server startup, and are
compiled separately for the designer and standard access profiles. Editing the content of a
static prompt does nothing until that compilation is redone, which means a **server restart**.

That one-shot compilation also changes how access rules behave for static prompts, in a way that
is easy to get wrong — see [Visibility and permissions](#visibility-and-permissions).

Because it costs context on every request, a static prompt should be short and should be
reserved for instructions that genuinely apply to everything: a house rule, a standing
constraint, something you cannot trust a catalog lookup to surface in time.

Visibility and permissions
--------

A prompt's audience is set by its **Visibility** (`aiProVisibility`), then, for a restricted
prompt, by the platform's standard group permissions.

| Visibility | Who can use it |
| --- | --- |
| **Public** | Every MCP user. Permissions are ignored. |
| **Restricted** (default) | Only the groups granted by its permissions, with read access. A restricted prompt **without any permission is available to nobody**. |

:::caution

A new prompt is **Restricted** by default. Until you grant it to at least one group, or switch it
to Public, nobody can use it.

:::

- On a **Public** prompt, the Permissions panel is hidden from the form. Existing permissions are
  kept, not deleted: switching the prompt back to Restricted applies them again immediately.
- Removing the last permission of a restricted prompt closes it to everyone. It never makes the
  prompt public: only the visibility does.
- If the permissions cannot be read at all, access to a restricted prompt is denied rather than
  granted.
- A permission can also be marked **Updatable**: the business authors of that group can then
  improve the skill (see [Letting business users write skills](#letting-business-users-write-skills)).
  Without it, the group can only use the skill.

:::note

Prompts created before the visibility was introduced have an empty visibility and keep the
former rule: no permission means everyone, one or more permissions restrict the prompt to those
groups. Set an explicit visibility on them: the field is required on the next save.

:::

### Where the check happens

Both modes are filtered, but not at the same moment.

| | Skill | Static |
| --- | --- | --- |
| Evaluated | On every `get_skill` call | Once, when the MCP server is built |
| Against | The calling user's own grant | The grant of whoever triggered that build |
| Granularity | Per user | Per access profile (`designer` / `standard`) |

For skills the check is exact and immediate: visibility or permission changes apply on the next
call, without a restart. `get_skill("?")` hides what the caller may not use, and asking for such a
skill by name is refused. The refusal is the same whether the skill does not exist, is inactive,
is not granted to the caller, or is a static prompt: the actual reason is only written to the
server logs.

For static prompts it is not. The instructions are compiled once per access profile and reused
for everyone on that profile, which has three consequences:

- Every user of a profile receives the **same** instructions, whatever their groups.
- A static prompt can only reliably separate what the profile already separates: designers and
  administrators on one side, everyone else on the other. A finer split (two business
  departments for example) will not hold.
- If the first user to open a profile is not in a granted group, **no** user of that profile
  gets the prompt until the next restart.

:::tip

What this means in practice for a static prompt:

- Meant for everyone → set it to **Public**.
- Meant for designers → keep it **Restricted** and grant `DESIGNER` and `ADMIN`.
- Meant for business users → keep it **Restricted** and grant their groups. A public prompt also
  lands in the designers' context, where business instructions usually contradict the designer
  prompt.

:::

Ordering
----------

`aiProOrder` does two things depending on the mode:

| Mode | What `aiProOrder` controls |
| --- | --- |
| Static | Concatenation order into the server instructions, lowest first. Matters when one instruction needs to set context before another. |
| Skill | Display order in the `get_skill("?")` catalog. Cosmetic. It has no effect on whether or when a skill gets loaded. |

Skills provided by the platform
----------

The platform ships its own prompts, installed in the `AIUser` module and kept up to date
after each startup or clear cache:

- the **static prompts** and the skills meant for every user (such as `CREATE_BUSINESS_SKILL`)
  are installed on every instance;
- the **designer skills** (objects, forms, code, state models…) are only installed when the
  instance is in [development mode](../security.md#development-mode), like the designer tools
  that they rely on.

Their content is read-only: only their **Active** flag can be changed, and they cannot be
deleted. To adapt one, write your own skill instead. You can still change the groups they are
granted to.

When to write a skill
------------

Write a skill when a task needs real judgment from the agent, not when it is one obvious
tool call.

The signal to watch for is a task the agent did not get right on the first try. If it took
several rounds of correction, extra context, or trial and error before the result was
correct, the task probably has a hidden structure: an ordering, a gotcha, a convention that
is not visible in the tool schemas. Capturing that structure is what a skill is for.

:::note

If the agent succeeds in one shot, there is nothing to capture. Do not write skills
speculatively for tasks that have not yet caused friction.

:::

When a task on the application's data took several turns, many tool calls or clarifications,
the agent offers by itself to write a skill for it, or to improve the skill it used. It only
does so for users allowed to write skills. Deciding whether the task is worth it is your call.
Extracting the playbook is the agent's.

How to write a skill
---------

Do not start from a blank page. Let the agent write the first draft.

1. **Work the task through with the agent.** Give it the inputs, correct it, iterate until
   it actually succeeds.
2. **Accept its offer, or ask it to turn what it just did into a skill.** It will retrieve
   `CREATE_BUSINESS_SKILL`, which defines the record shape, the naming convention, and how to
   compile a successful run into task-oriented steps. This skill covers tasks on the
   application's data, not platform configuration.
3. **Review the draft before you consider it final.** Check that the name is findable, the
   description matches how someone would actually phrase the request, and the steps reflect
   what really worked rather than what the agent tried first.
4. **Decide who can use it.** A skill written by a designer is Restricted with no permission, so
   nobody can use it yet: grant the groups that need it, or set it to Public. See
   [Visibility and permissions](#visibility-and-permissions). A skill written by a business
   author is granted to their group automatically.

Writing the description
----------

The body of a skill only matters if the description gets it loaded. Write the description
for the moment of decision: the agent is holding a user request and scanning a catalog.

Include the words a user would actually use, the object or domain involved, and the
situation that should trigger it. Leave out anything the agent already knows from the tool
schemas.

**Too vague to trigger:**

> Helper for working with objects.

Nothing here overlaps with a real request. The agent has no reason to load it over anything
else in the catalog.

**Findable:**

> Add fields to an existing business object, including joined fields that reference another
> object. Covers field type codes, ordering, and the FK-then-joined-field sequence that must
> be respected.

Names the operation, the vocabulary a user would type, and the gotcha that justified writing
the skill in the first place.

Letting business users write skills
----------

Business users can create and improve the skills of their own group, from the chat or from the
application's screens. The agent then offers them to save a task that took several attempts, as
it does for designers.

### Setting it up

Prerequisite: to write skills from the chat, the group already has [access to the chatbot](./chatbot.md#giving-access-to-the-users).

1. **Choose the level.** Two groups of the `AI` module carry the rights:

   | Group | Rights on skills |
   | --- | --- |
   | `AI_SKILL_AUTHOR` | Create and update (deactivating a skill is an update) |
   | `AI_SKILL_MANAGER` | Create, update and delete |

2. **Include it in the business group with a profile**, never as a responsibility given directly
   to a user. With scopes, only the responsibilities of the scope's groups stay active in the UI:
   a direct responsibility on `AI_SKILL_AUTHOR` would be silently ignored there.
3. **Add the skills to the application's menu**: a menu entry for `AIPrompt` (_AI prompts_) in
   the application's domain. Do not grant the _AI_ domain (`AIDomain`) to business groups: it also holds
   the LLM configuration pages.
4. **Check the owner group of each author.** A skill created by a business author belongs to the
   one application group assigned to that user (directly, not through a profile). It is granted
   to that group, read and update, and attached to its module. A user with several application
   groups, or none, cannot create a skill.
5. **Hand over existing skills if needed**: add or edit the permission of the group on the skill
   and mark it **Updatable**.

### What a business author can and cannot do

- They only see the public skills and the skills granted to their groups, history included. The
  prompts provided by the platform are not listed, even though the agent uses them.
- They write the name, the description, the content and the Active flag. The type (always a
  skill, never a static prompt), the visibility (Restricted) and the module are set by the
  platform and hidden from them.
- They can only update or delete a skill granted to one of their groups as **Updatable**, and never
  a skill provided by the platform.

These rules apply whatever the channel: the screens, the chat, the MCP tools or the API.

Troubleshooting
----------

| Symptom | Likely cause |
| --- | --- |
| Skill does not appear in `get_skill("?")` at all | It is inactive, or it is Restricted and none of its permissions covers the user's group (with read access). A Restricted skill with no permission is available to nobody. |
| `get_skill("<name>")` answers that the skill is not available | Same causes as above, or the name is wrong, or it is a static prompt (never served by `get_skill`). The exact reason is in the server logs. |
| A prompt reaches users who should not see it | It is Public, or it has no visibility yet and no permission. Set it to Restricted and grant the right groups. |
| The Permissions panel is missing from the prompt form | The prompt is Public. Switch it to Restricted to see and edit its permissions. |
| Skill appears in the catalog but the agent never loads it | The description does not overlap with how requests are actually phrased. Rewrite it with the user's vocabulary. |
| Edits to a static prompt have no effect | Static prompts compile at server startup. Restart, or move the content to a skill while iterating. |
| Static prompt works for designers but not standard users | Instructions compile once per access profile, against the grant of whoever triggered that build. Set it to Public, or grant a group covering _every_ user of the standard profile, then restart. |
| A designer skill is missing from the catalog | The instance is not in development mode: designer skills are only installed there. |
| A business author has no skills entry in the menu | No menu entry for `AIPrompt` in the application's domain, or the group does not include `AI_SKILL_AUTHOR` / `AI_SKILL_MANAGER`. |
| The author's rights apply in the chat but not in the screens | `AI_SKILL_*` was given as a direct responsibility and is deactivated by the scope. Include it in the business group with a profile. |
| "Several business groups of the user can own the prompt" / "No business group…" | The author has several application groups assigned directly, or none. Leave exactly one. |
| "Prompt not granted for update" | The skill is not granted to the author's group as Updatable, or it is a skill provided by the platform. |
| The agent never offers to save a skill | The user has no access to `CREATE_BUSINESS_SKILL` (not an author, or its permission is missing on an instance where it already existed). |
