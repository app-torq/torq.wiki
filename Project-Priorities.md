# Project priorities

> **Available since:** v1.4.0 · **Settings:** **Settings → Project priorities**

Every self-repair project can have a **priority**: how urgent it is. The board and the list sort projects by it, and you can filter by it.

## The priority list

Each garage has one ordered list of priorities under **Settings → Project priorities**. torq starts with **Urgent**, **High**, **Normal** and **Low**; users whose [role](Roles-and-Permissions) allows managing priorities and tags (every member by default) can:

- **rename** a priority (clear the name to get the translated built-in name back),
- **recolor** it from a fixed palette of 12 colors that stay readable in the dark theme,
- **reorder** the list with the arrow buttons (top = most urgent),
- **add** your own, for example "Before winter",
- **delete** one; its projects either move to another priority or lose theirs,
- mark one as the **default for new projects** (initially Normal), or have none.

## On projects

- New projects get the default priority, preselected in the **New project** dialog. Change it there or later with **Edit**. "No priority" is allowed.
- Projects without a priority sort after all others. Projects that existed before v1.4.0 have none.
- Chips show the priority on board cards, in the list, on the project page and on the dashboard.

## Sorting and filtering

| View | Behaviour |
|---|---|
| **Board** | Each status column is sorted by priority, then by last update |
| **List** | **Sort by** Priority (default), Status or Last updated (remembered in the browser) |
| **Dashboard** | Open projects by status, then priority |
| **Filter** | **Priority** filter selects one or more priorities and/or "No priority" (saved in the URL so you can bookmark it) |

> [!NOTE]
> Manual drag ordering of projects isn't part of this version; it may follow if there's demand ([#15](https://github.com/app-torq/torq/issues/15)). To group projects further, use [project tags](Project-Tags).

## Display

Under **Settings → Preferences → Show project priorities as**, each user chooses **Color and name**, **Color only** or **Name only**. With color only, the name appears when you point at the dot and is read out by screen readers.

## API

`GET/POST /repair-priorities`, `PATCH/DELETE /repair-priorities/{id}` and `PUT /repair-priorities/order`; projects carry `priority_id`, and `GET /repairs` takes `priority` (repeatable, an id or `none`) and `sort` (`status`, `priority`, `updated`). See [API and apps](API-and-Apps).

---
**Related:** [Project tags](Project-Tags) · [Roles and permissions](Roles-and-Permissions) · [API and apps](API-and-Apps)
