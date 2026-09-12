# Search and the query language

Radd gives you three ways to find work, and one query language, **SLQ**,
that two of them speak. This page is the SLQ reference.

## Three ways to find work

- **The command palette** (Ctrl+K, or ⌘K on a Mac) is for jumping to a known
  issue or page, or for navigating to another part of Radd. See [The application window](The-application-window) for how it opens and what it lists.
- **The query bar** is for filtering the page you are on, by SLQ or by a
  plain-language question. It works on My Work, a view, the timesheet, a
  cycle, and a report.
- **A view's filter bar** is for the quick, shared filters a view's owner set
  up, plus your own saved filters. It sits under the view's header, not in
  the top bar.

## The query bar's two modes

The query bar has two modes, **SLQ** and **Ask**. Press Ctrl+I (⌘I on a Mac)
while the bar has focus to switch between them. Or click the mode buttons at
the bar's right edge.

An empty query bar opens in **Ask** mode. A query bar that already holds a
query opens in **SLQ** mode instead — for example, one carried in the page's
address. The applied query stays visible.

![The query bar in SLQ mode, showing the query "type = Bug AND assignee = me ORDER BY updated DESC".](images/395f694f-b0fc-4b4d-ba19-f1f3e481c565.png)

Type a question into **Ask** mode. Press Enter. Radd turns it into an SLQ
query, and switches the bar to SLQ mode to show what it built.

**The answer is a query you can read and check. It is not a black box.**
Read it the way you would read any SLQ query. Correct it if it is not quite
right.

![The query bar in Ask mode, showing its placeholder text and the SLQ/Ask toggle.](images/9f27bded-239f-437c-8b06-acdfd3440338.png)

**Ask** appears only when an administrator has turned on the Natural
language → SLQ feature, under Settings → AI. Without it, the query bar is
the SLQ editor with no toggle.

## The command palette

![The command palette open, showing matching issues, a matching wiki page, and the Ask row.](images/1072dd71-562e-45cc-8376-219a3faf1b32.png)

Press Ctrl+K to open the command palette. Type to search. Radd lists
matching issues and wiki pages as you go. See [The application window](The-application-window)
for the full list of what the palette shows, and how to move through it.

## A view's filter bar

A view can carry its own **quick filters** — named SLQ snippets the view's
owner set up, shown as chips under the header. Click a chip to turn it on or
off. Every chip you turn on narrows the results together.

You can also save your own filter.

1. Type a query into the query bar.
2. Click **Save filter**.
3. Type a name. Click **Save**.

Your saved filters show as chips on every view. They follow your account to
any browser, and only you see them.

## SLQ: the query language

SLQ (the Radd Query Language) is a small text language for filtering work
items. A query is one or more conditions joined by **AND**, **OR**, and
**NOT**, plus an optional sort.

### Grammar

| Piece | Meaning |
|---|---|
| `field op value` | One condition, for example `priority = high` |
| `field IN (a, b)` | Matches any value in the list |
| `field NOT IN (a, b)` | Matches none of the values in the list |
| `field IS EMPTY` | The field has no value |
| `field IS NOT EMPTY` | The field has a value |
| `AND` | Both sides must be true |
| `OR` | Either side may be true |
| `NOT` | Reverses the condition that follows |
| `( … )` | Groups conditions. `AND` binds tighter than `OR` — use parentheses to control the order |
| `ORDER BY field [ASC\|DESC]` | Sorts the result. Add a second field, separated by a comma, to break ties |

An empty query matches every item in scope. Keywords such as `AND`, `OR`,
`IS`, `EMPTY`, and `ORDER BY` are not case-sensitive. Field names and most
values are.

### Operators

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `!=` | Not equal to |
| `~` | Contains, case-insensitive (fields that hold text, such as `title`) |
| `>` `<` `>=` `<=` | Greater than, less than, and their "or equal to" forms (numbers and dates) |

Not every field accepts every operator. `title` accepts only `=` and `~`,
for example, because a title is text, not a range. Autocomplete offers only
the operators a field actually supports.

### Values, quoting, and dates

Type a plain word, number, item key, or email with no quotes, for example
`RADD-123` or `hussein@hjarrar.com`. Quote a value that contains a space or
punctuation, or that would otherwise read as a keyword: `label = 'needs
design'` or `state = "Waiting for release"`.

A date is `YYYY-MM-DD`, for example `2026-08-01`. It can also be relative:
`today`, `today+3d`, `today-2w`. Radd works a relative date out against
today's date when the query runs (units: `d` for day, `w` for week).
`created` and `updated` match the whole day. `start` and `target` compare
the date directly.

### The `me` and `none` sentinels

`me` stands for you, the signed-in user. Use it on a person field, for
example `assignee = me`.

`none` stands for an unset relation. Use it on `assignee`, `reporter`,
`team`, `type`, `parent`, `cycle`, `release`, or `epic`, for example
`release = none`. A text field such as `label` has no `none` value — use
`label IS EMPTY` instead.

Quote a value that happens to be the literal word `me` or `none`. Otherwise
SLQ reads it as the sentinel.

### Fields

| Field | Matches | Notes |
|---|---|---|
| `project` | A project's key, for example `RADD` | |
| `state` | A state's exact name | Quote a name with a space, for example `"Code Review"` |
| `category` | `triage`, `backlog`, `todo`, `in_progress`, `done`, `canceled` | The fixed underlying name, not a display name an administrator renamed |
| `kind` | `epic`, `issue`, or `subtask` | Sortable |
| `type` | An issue type's name, or `none` | Types are defined per project |
| `priority` | `low`, `normal`, `high`, `blocker` | Sortable |
| `assignee` | An email, `me`, or `none` | |
| `reporter` | An email, `me`, or `none` | |
| `team` | A team's name, or `none` | |
| `label` | A label's name | `=` has it, `!=` lacks it, `IN` has any of a list, `IS EMPTY` has none |
| `title` | Text | `=` exact, `~` contains. Sortable |
| `key` | An item key, for example `RADD-123` | |
| `parent` | The direct parent's key, or `none` | |
| `epic` | The item's epic key, or `none` | An epic matches its own `epic.*` conditions too |
| `epic.state`, `epic.category`, `epic.assignee`, `epic.priority` | The same fields, read from the item's epic | |
| `parent.state`, `parent.category`, `parent.assignee`, `parent.priority` | The same fields, read from the item's direct parent | |
| `number` | The project-local number | Sortable |
| `created`, `updated` | A date | Sortable |
| `start`, `target` | A date | |
| `cycle` | A cycle's name, or `none` | |
| `past_cycle` | A cycle the item carried over out of | |
| `release` | A release's version, or `none` | |
| `flagged` | `true` or `false` | Sortable |
| `starred` | `true` or `false`, your own star | |
| `points` | Story points | Sortable |
| `rank` | The manual sort order | `ORDER BY` only, no filtering |
| `blocks` | An item key this item blocks, or `IS [NOT] EMPTY` | |
| `blocked` | An item key blocking this item, or `IS [NOT] EMPTY` | |
| a custom field's key | Whatever your administrator set it to hold | Ask an administrator for the key, or use autocomplete |

### Examples

| Query | Finds |
|---|---|
| `assignee = me AND category != done` | Work assigned to you that is not finished |
| `priority IN (high, blocker) AND category = todo` | High-priority or blocker work that has not started |
| `type = Bug AND created >= today-7d` | Bugs filed in the last 7 days |
| `label = 'needs design' AND assignee IS EMPTY` | Items tagged `needs design` with nobody assigned |
| `state = "Waiting for release"` | Work that is finished but has not shipped |
| `cycle = "0.4.0" AND category != done ORDER BY priority DESC` | Open work still in cycle 0.4.0, most urgent first |
| `epic = RADD-1000 AND kind = issue` | The issues under one epic |
| `parent.assignee = me AND kind = subtask` | Subtasks whose parent issue is assigned to you |
| `points IS EMPTY AND kind = issue AND category != done` | Open issues nobody has estimated |
| `blocked IS NOT EMPTY AND category != done` | Open work that something else is blocking |

## Autocomplete

While you type in SLQ mode, a menu under the bar suggests what belongs
next. Press Ctrl+Space to open it again. Move with the arrow keys. Accept a
suggestion with Tab or Enter.

The menu suggests:

- A field name, at the start of a condition.
- An operator, once you name a field — only the operators that field
  supports.
- A value, once you pick an operator. Values come from live data: real
  state names, people, labels, teams, cycles, release versions, and
  matching item keys or titles.
- A keyword, such as `AND`, `IN`, `IS EMPTY`, or `ORDER BY`, at each point
  one is valid.

![Autocomplete open on a partial field name "pri", suggesting the fields priority, epic.priority, and parent.priority.](images/c06fcd8d-259a-48d0-870a-256772476d43.png)

A custom field's suggestion shows its display name and type, since its key
alone may not say what it holds.

## Values are exact

SLQ compares a value exactly, including case.

A few fields hold a fixed set of values: `priority`, `category`, and
`kind`. A value outside that set is a query error. The error names the
values that are valid.

Every other field takes what you typed literally — a person, a label, a
team, a cycle, a release, an issue type, and the rest. A typo does not
raise an error. It compiles into a condition that matches nothing. The
query returns zero rows, silently.

**Ask** repairs this before the query runs, because it is the one place a
guess is safe. Suppose you ask for work assigned to "jimmy". Ask matches
the name against a real account, and rewrites the query to name the
account exactly. Its answer says so, for example: *matched 'jimmy' to
Jimmy Lee Boisvert (jimmy@example.com)*. SLQ itself never guesses. Only Ask
repairs a value, and only once, before the query compiles.

## Full-text and semantic search

Full-text search is not a filter. It is what the command palette runs by
default.

Full-text search ranks your typed words against an item's key, title,
description, and public comments. The best matches come first, and Radd
highlights the matching words. Full-text search answers "what talks about
this". SLQ answers "which items hold this exact value".

An administrator can turn on **semantic search**, under Settings → AI. On,
search also ranks results by meaning, not only by matching words, and
blends the two rankings together.

The command palette's **Ask** row is a separate feature from the query
bar's Ask mode. It searches by meaning alone, and shows a match percentage
next to each result. Off, search stays full-text only, and the palette's
Ask row does not appear.

Only public comments are indexed. An internal comment never surfaces in
search, in any mode.

## The worklog dialect

The timesheet has its own query bar, and it speaks a second SLQ dialect
rooted at the **worklog**, not the item. See [Time logging and the timesheet](Time-logging-and-the-timesheet) for the timesheet itself.

A dialect is rooted at what it returns. An item query returns items, so it
can never say "a worklog with no issue" — a general worklog has no item to
return. The worklog dialect returns worklogs, so it can say exactly that:
`issue IS EMPTY`.

The worklog dialect's own fields are `author`, `category`, `project`,
`worked_on`, `time`, and `note`. Its one relational field, `issue`, takes
three forms:

- `issue IS EMPTY` — a general worklog, with no item behind it.
- `issue = RADD-123` — worklogs logged on one item.
- `issue.<field>` — delegated to the item language above, for example
  `issue.assignee = me`.

The timesheet's query bar is ad hoc only. Unlike a view, the timesheet has
no quick-filter chips and no saved-filter list. A worklog query lives in
the query bar and the page's address, and nowhere else.

---
*Mirrored from [project.radd-hq.com](https://project.radd-hq.com) on 2026-09-12. Documentation is written there; this copy is regenerated by `scripts/publish_wiki.py` and hand edits do not survive it.*
