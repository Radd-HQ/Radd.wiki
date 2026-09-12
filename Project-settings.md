# Project settings

Project settings hold the configuration for one project: its workflow,
access, types, releases, and more. Open them at **Settings** on the
project, or at `/p/<project key>/settings`. There are nine sections.

## The two-scope cascade

Some settings cascade: an instance default applies to every project, and a
project can override it. **Settings → General** (the instance-wide page)
sets the default. A project settings page that edits one of these values
shows a badge next to it:

- **Set here** — this project overrides the instance default.
- **Inherited** — this project uses the instance default. Change it, then
  click **Save**, to override it for this project alone.

A **Reset** button appears next to an overridden value. It removes the
project's override and returns to the instance default.

## General

The General section holds cascaded settings that have no section of their
own. Today that is one setting:

| Setting | What it does | Default |
|---|---|---|
| Story points | Lets people estimate items in story points (0–999) alongside time tracking. | Off |

![The General project settings page for RADD: a "Story points" setting with its description, an unchecked Enabled checkbox, an Inherited badge, and a Save button](images/87f22bab-fd7b-4669-a204-6ae36251f3b2.png)

You need the `project.manage` permission atom in the project to change this
page.

Radd sets a project's name and key when you create the project. The
interface has no page to rename a project or change its key afterward.

## Access

Access lists who can act in this project. Each row grants one role to one
person, one team, or one directory group. A grant to a team or group
reaches every member of it, including nested members.

![The Access page for the RADD project: a list of grant rows for a person, a team named Cinesite, and several individual people, each with a role chip such as "Member" or "Cinesite Members", plus a "Person, team or group" search field, a Role select, and a Grant access button](images/e4c374e1-f1ef-4c10-ba41-43a581548a12.png)

To grant access:

1. Search for a person, team, or directory group.
2. Select a role.
3. Click **Grant access**.

To remove access, click the **X** on its row. This does not remove access
that came from an instance-wide role. Radd manages those on **Settings →
Roles**, not per project, and does not list them here.

You need the `member.create` permission atom to grant access, and
`member.delete` to remove it. The `project.manage` permission atom
includes both.

## Workflow

The Workflow section has two parts: the project's **states**, and its
**transitions**.

### States

A state is one step an item moves through, such as Backlog or In Progress.
Every state belongs to a fixed **category** (Triage, Backlog, Todo, In
Progress, Done, or Canceled) that drives reporting and board columns. You
name the state; the category is fixed.

![The Workflow states page for RADD: a list of states (Triage, Backlog, Todo, In Progress, Code Review, Done, Waiting for release, Canceled) each with a category dropdown, reorder arrows, and edit/delete icons, followed by the start of a Categories section](images/e968bf1c-33dc-433f-b8a7-18124e82cd53.png)

To add a state, type a name, select a category, and click **Add state**.
To reorder states, use the up and down arrows on a row. To delete a state,
click its trash icon, then select which state its items move to.

The **Categories** list below the states is instance-wide: every project
shares the same category names and colors, though the underlying six
behaviors are fixed. Only an administrator can add, rename, or remove a
category.

You need the `state.manage` permission atom to manage states in a project.

### Transitions and guards

A transition is an optional guard on one state change. Each transition
names a **from** state (or Any state) and a **to** state. It can carry
conditions an item must meet, and approvals it must collect, before Radd
allows the move. Radd checks rows top to bottom: the first transition
whose **Applies when** matches the item governs the move.

The **Enforcement** setting controls what happens when no transition
matches:

| Mode | What it does |
|---|---|
| Off | Anyone can move an item to any state. Radd ignores the transitions list. |
| Guarded | A move that has a transition defined must meet its conditions and approvals. A move with no transition defined stays allowed. |
| Strict | The transitions list becomes the complete map. Radd refuses a move with no transition defined. A defined move still checks its conditions. |

This is precise: in **Guarded** mode, an undefined move stays free, and
only a matching transition's conditions can stop a move. In **Strict**
mode, Radd always refuses an undefined move.

The instance-wide default is **Off**. A project can override it here.

![The Transitions section of the RADD project's Workflow page: an Enforcement select set to "Guarded — moves listed below must meet their conditions; other moves stay free" with a Set here badge, its description text, and a transition row from "Any state" to "Done" with an "Applies when" condition (Release is set) and a "Require approval" checkbox](images/c5b5345f-5c2a-42df-8466-f5463c16382e.png)

To add a transition, select a **From** state (or Any state) and a **To**
state, then click **Add transition**. Add conditions with **+ Add a
condition…**. Scope the transition to specific items with **+ Scope by a
field…** under **Applies when**.

## Types

An issue type classifies what an item is, such as Bug, Task, or Story. A
type is a separate axis from the epic, issue, and subtask hierarchy — a Bug
and a Story can both be issues. Each type has its own color, shown as a
chip on boards, lists, and the issue view.

![The Issue types page for RADD: a list of types (Task marked Default, Bug, Story, Feature, Epic) each with an icon, a Make default link, a Template button, a color swatch, and a delete icon, plus a New type form](images/581c72b6-b5ca-4908-8f43-ba3bffc1c5eb.png)

To add a type, type a name, select a color, and click **Add type**. Click
**Make default** to make a type the one new items get. Click **Template**
to set text that pre-fills the description of a new item of that type.

You need the `project.manage` permission atom to manage issue types.

## Screens

A screen arranges which fields show on the issue view, per issue type. Each
field is **Shown**, **Collapsed** (behind the peek panel's "More fields"
toggle), or **Hidden**. A screen controls what shows, not what a field can
hold: it never deletes a field's value or changes its validation.

An issue type with no screen of its own falls back to the project default.
Core fields (state, type, priority) always show and are not listed.

![The Screens page for RADD, set to "Project default (all types)": a list of fields (Assignee, Reporter, Team, Cycle, Release, Start date, Target date, Labels, SLA timers, Time tracking, Points, Feature Type) each with Shown/Collapsed/Hidden buttons, and Save layout / Reset to default buttons](images/3705bee6-12a9-4cf8-867f-0736ac85b68b.png)

Select an issue type at the top to edit its own screen. Leave **Project
default** selected to edit the fallback every type without its own screen
uses. Reorder fields with the up and down arrows, set each field's
placement, then click **Save layout**. Click **Reset to default** to clear
the screen for the selected scope.

You need the `project.manage` permission atom to change a project's
screens.

## Releases

A release is a target work items point at, with its own version string
(such as `1.2.0`) and name. Its status is **planned** until you mark it
released.

![The Releases page for RADD, listing 52 releases with version, name, a RELEASED status chip, and a released date on each row, plus a New release button](images/043803a7-c40d-46a5-b9a7-1ffa62d2e3d9.png)

To create a release, click **New release**, enter a version and a name,
and click **Create release**. To mark a planned release as shipped, click
**Mark released** on its row.

### The release pipeline

Two settings, further down this page, name the states a **sweep** uses:

| Setting | What it does | Default |
|---|---|---|
| Waiting-for-release state | The state a merged change moves work to: finished, not yet shipped. In the **Done** category, so throughput counts the day the work finished. | Empty (off) |
| Shipped state | The state a sweep moves waiting items to. | Empty (off) |

A sweep moves every item sitting in the waiting-for-release state into the
shipped state, and records the release on each one. This page has no
button that runs a sweep. Radd runs one automatically when a connected
Forgejo repository publishes a matching release (**Settings → Forgejo**).
An administrator can also run one directly through the API or an MCP
tool. Leave either setting above empty to turn the pipeline off.

You need the `release.update` permission atom to manage releases in a
project.

## Forms

An intake form creates a work item from a title and a set of registry
fields you select. Read [Intake forms and the portal](Intake-forms-and-the-portal) for how to build a
form and where people submit it from.

![The Intake forms page for RADD: two forms, "Cinesite Bug Report" (0 fields) and "Cinesite Feature Request" (1 field), each with a Submit page link, an Enabled checkbox, and edit/delete icons, plus a New form button](images/22c632e9-d7ea-4cb2-b38e-f8b042e68103.png)

You need the `form.manage` permission atom to manage a project's forms.
Without it, this page shows nothing to edit.

## Time logging

Time logging is off for a project until you turn it on here. When on,
people can log worklogs and estimates on the project's issues.

![The Time logging page for RADD: the project row with an Enabled checkbox checked, and a Working days section below showing a "Working week" setting set to "mon,tue,wed,thu,fri" with an Inherited badge](images/d4698166-7c17-4589-928b-67cb8e9e2c1c.png)

Below the on/off toggle, **Working days** names which days count as worked
in this project. The timesheet flags days logged under or over that
target. Business-day SLA targets also resolve this setting per item
project. The instance sets the default (`mon,tue,wed,thu,fri`); a project
can override it.

You need the `project.manage` permission atom to change either setting.

## SLA

An SLA policy sets response and resolution targets for a project's service
desk. Policies resolve **first-match**. For each item, the first enabled
policy — top to bottom — whose priority filter matches is the one policy
that governs it. Put specific tiers above catch-alls. Read [The service desk](The-service-desk)
for how SLA timers, breaches, and business hours fit the rest of the
service desk.

![The SLAs page for RADD showing an empty state ("No SLA policies for this project yet") and an open new-policy form with Policy name, Response target, Resolution target, Warn before breach, Applies to priorities, Business hours, and Pause in states fields, and a Create policy button](images/f59e93a4-c251-4d24-bd4c-550cbf168318.png)

To create a policy, fill in the form and click **Create policy**. Reorder
policies with the up and down arrows on a row — order decides which
policy wins a tie. Click **Enabled** or **Disabled** on a row to turn a
policy on or off. Click the trash icon on a row to remove that policy.

Below the policy list, an **After resolution** section holds the CSAT
(satisfaction survey) setting for the project — off by default. Read [The service desk](The-service-desk) for what the survey does.

You need the `sla.update` permission atom to manage SLA policies. This is
an instance-wide permission atom, not a per-project one — unlike every
other section on this page, it does not delegate to `project.manage`.

---
*Mirrored from [project.radd-hq.com](https://project.radd-hq.com) on 2026-09-12. Documentation is written there; this copy is regenerated by `scripts/publish_wiki.py` and hand edits do not survive it.*
