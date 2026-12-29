---
sidebar_position: 60
title: Actions
---

Actions
=======

What is an Action?
------------------

Actions allow the user to interact with a business object. Some of them are provided by default by the platform (create, copy, edit in bulk, etc.),
but it is often necessary to add business-specific actions.

At the meta-model level, the action is linked to the object by a function, which allows an action to be shared by several objects.

The type of action and the type of action execution allow to distinguish various usage scenarios:

| Type | List | Item (Line / form) | Hidden |
| ---- | ---- | ------------------ | ------ |
| Front-end | Run front-end script on a set of elements (e.g. copy a list of user emails to the clipboard) | Run front-end script on a single element (e.g. copy user's email to clipboard) | No use case possible |
| Back-end | Execute a script on a set of elements (e.g. have the platform send an email to a set of users) | Execute a script on a single element (e.g. have the platform send an email to the user) | Provide an action accessible via web service or via code without displaying a button |
| None | Display of a button in the interface for use from front-end scripts | Display of a button in the interface for use from front-end scripts | No use case possible |

Front-end actions
-----------------

Simpler than back actions, clicking on a front action button only triggers the execution of the content of the "URL" field.

- if the field contains an internal URL (such as `[EXPR:HTMLTool.getExternalObjectURL("DemoOrderAgenda")]`) then the platform redirects to that page
- if the field contains the syntax `javascript:` (for example `javascript:alert('Hello World');`) then the platform will execute the javascript code

If this syntax is suitable for the simplest cases, it is often preferred to use a **non-executing** action that allows to provide a button,
whose click will be detected in the front-end scripts. This is discussed in the "Frontend Development" section.

Back-end actions
----------------

Back actions execute a service call to the back end, which will execute a script: either a Simplicité expression or a business object function,
as discussed in the "Back End Development" section.

Some actions may not be visible to users because they are only used by web services or other business objects.

A back action can be executed synchronously (the user waits for the end of the execution), asynchronously
(executes on the calling object instance in an independent thread, without blocking the interface)
or asynchronously independently (executes on an independent object instance in an independent thread, without blocking the interface).

### Method of a back-end action

The **Method** field holds the name of a **public** method of the object class. The name is case-sensitive.
The platform accepts these signatures, in this order:

| Signature | Usage |
| --- | --- |
| `public String myMethod(Action action)` | Gives access to the action and to its fields with `action.getConfirmField("name")` |
| `public String myMethod(Action action, AsyncTracker tracker)` | Reports progress of a long action to the user interface |
| `public String myMethod()` | When nothing is needed from the action |

The returned text is displayed to the user (build it with `Message.formatInfo`, `Message.formatWarning` or `Message.formatError`).
Return `null` to display nothing.

:::warning

If the method is not found, the user gets no error: the click has no effect and
`Action method ... not found in object ...` is written to the system logs.

:::

The platform checks the object on save, not the business meaning of the action fields: check the values typed by the user
(for instance, a quantity that must be positive) in the method, before changing anything.

See [custom actions examples](/docs/core/codexamples/custom-actions-examples).

Troubleshooting
---------------

The symptom tells where to look first.

| Symptom | What to check |
| --- | --- |
| Nobody sees the button | The function: does it exist, on the right object? Is it granted, and is the grant enabled? |
| Only some users see the button | Their groups, and the `isActionEnable` hook if the object implements it |
| The button is on the list instead of the form (or the reverse) | The **Type** of the action |
| The click does nothing | The system logs, then the **Method** name and the method visibility (`public`) |
| A message is displayed but the data is unchanged | The method: is the record saved? |

Clear the cache after changing an action, a function or a grant.
