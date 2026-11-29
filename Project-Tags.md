# Project tags

> **Available since:** v1.6.0 · **Settings:** **Settings → Project tags**

Self-repair projects can carry free-form **tags**: the project type, the affected subsystem, the part manufacturer, or whatever helps you find things again. Priorities sort, tags filter.

## On projects

Add tags when creating or editing a project. Existing tags are suggested, and typing "brembo" picks up an existing "Brembo", so the same tag isn't created twice. A new tag is created simply by typing it.

Tags are 1–40 characters and can't contain commas or double quotes, since the search uses them. They have no colors, so they stay apart from the colored [priorities](Project-Priorities).

## One shared list

Under **Settings → Project tags**, rename a tag on every project at once, or delete it.

## Filtering and search

| Method | How it works |
|---|---|
| **Filter** | Pick one or more tags in the board and the list to see projects that have **all** of them. The filter is part of the address, so a filtered view can be bookmarked. |
| **Search** | Start the search with `tags:` to filter by tags and keep searching the rest as before, e.g. `tags:brake-fluid,brake-discs weak braking`. Use quotes for tags with spaces: `tags:"rear axle"`. Plain text doesn't match tags. |

## Display

Board cards and list rows show the first three tags and `+ n more`. Under **Settings → Preferences** you can show more, fewer, or all of them.

## API

`GET /repair-tags`, `PATCH/DELETE /repair-tags/{id}`; projects carry `tags`, and `GET /repairs` takes `tag` (repeatable) and the `tags:` prefix in `q`. See [API and apps](API-and-Apps).

---
**Related:** [Project priorities](Project-Priorities) · [API and apps](API-and-Apps)
