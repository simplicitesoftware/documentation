---
sidebar_position: 40
title: Home page
---

Home Page
=========

What is a home page?
--------------------

A view is an aggregation of components that can be used:

- a domain home page,
- a group home page,

The main components are:

- predefined searches,
- pivot tables,
- external objects (particular objects allowing, among other things, to create specific components to be inserted in the views)

Scopes
------

When a user has many groups of rights, it is often useful to offer him a way to limit his rights. For example,
an application administrator may want the application to behave as if he were a regular user. This use case is made possible thanks to scopes.

A scope is a group homepage that defines a certain number of active groups. When the user uses this scope, only these groups remain active.

As a designer, it is easy to test this functionality with the scopes already available:

- Application design
- Platform operation
- Rights management
- Simplicité Administrator (wildcard scope where all groups are active)
- etc.

To create a scope and make it available to a user:

1. Create a View (Interface > Views)
2. Add an Active Group ("Active group" tab)
3. Set the View as the Group's Home page
4. Add the user to the Group

How to create a home page?
--------------------------

We recommend to use the **View editor**
![](img/home-page/homepage1.png)

Displaying a filtered list
--------------------------

A view area of type search displays the list of a business object, optionally filtered by a
[saved search](/make/userinterface/objectsrendering/searches).

The **Additive SQL filter** of the area is added to the filter of the object. It is written in SQL, so it uses
**column names** (physical names), not field names. It accepts tags which are substituted each time the list is displayed:

| Tag | Replaced by |
| --- | ----------- |
| `[USERID]` | The ID of the current user, without quotes |
| `[LOGIN]` | The login of the current user, between quotes |
| `[NOW]` | The current date **and time** of the database |
| `[NOW:n]` | The current date shifted by `n` days (`[NOW:0]` is today) |

For instance, to list the validated orders to be delivered in the next seven days:

```sql
ord_status = 'V' and ord_delivery_date between [NOW:0] and [NOW:7]
```

To list the records owned by the current user:

```sql
ord_user_id = [USERID]
```

:::note

These SQL tags differ from the tags of [expressions](/docs/core/expressions) and of the
[search syntax](/docs/ui/search-syntax). For a date without time, use `[NOW:0]` rather than `[NOW]`.

:::

A view only **shows** a selection of records: it does not restrict the rights of the user on the object.
