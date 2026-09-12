# The card designer

The card designer sets which fields show on a board's cards, and where. The
layout belongs to the view, so everyone who opens the board sees the same
cards.

## What a card layout is

A board view has a `card_layout`: a set of placed fields, called cells. A
view with no layout uses the type's built-in default card — the same
layout every board used before the designer existed. You can clear a
view's layout back to that default. A view left at the default
automatically gets any later change to it.

## The grid

A card is an 8-column grid. Each placed cell has a row, a column, a width
(its span, 1–8 columns) and an alignment (start or end). The designer draws
each occupied row as a wrapping line of chips, not a rigid grid. A cell's
span is a sizing hint, not a fixed width. Growable fields (the title,
labels) stretch to fill their span; other fields keep their natural width.

**Row 0 is the header lane.** It sits inline with the card's fixed chrome —
the item's key, its star, and its flag — instead of forming a line of its
own. A start-aligned cell in row 0 renders after the key. An end-aligned
cell renders after the flag.

In any row, the first cell set to **end** alignment takes up the rest of
that row's space. It pushes every cell after it to the right edge. This is
how the default card puts the assignee avatar in the corner.

**Title is mandatory.** Every layout needs exactly one title cell, and the
designer will not let you remove it. **Type** is never a cell — it is
structural, fixed chrome. So are the card's other fixed parts: the
selection checkbox, the key, the star, the flag. You cannot place, move, or
remove any of them.

## What you can place

The palette lists every placeable field, grouped like the list column
picker: Work item, People, Dates, Delivery, and Custom fields. A custom
field appears as `cf.<key>` when it is in scope for the view: the
project's own fields, plus every global field. An all-projects view offers
only the global ones.

Each field can appear once. A field already on the card shows dimmed in
the palette. If a custom field in the layout no longer exists in the
registry, the palette flags it with a warning. The card skips that cell.

**Labels shown** sets how many label chips a card displays before folding
the rest into a `+N` chip. The choices are 1, 2, 3, 5, or all.

## Opening the designer

1. Open a board view.
2. Click **Display**.
3. Click **Design card…**.

Without edit access to the view, the button reads **View card layout…**,
and the designer opens read-only.

## Using the designer

![The card designer modal: a palette on the left grouped into Work item, People, Dates, Delivery and Custom fields, a live sample card on the right showing a title, labels, an epic chip, a progress bar, a cycle, a release and logged time, a Labels shown selector, and Reset to default, Cancel and Save buttons](images/c300eb2f-c299-4a3a-8e83-f53c207f59f9.png)

*The card designer. The preview on the right is the real card renderer —
this is what boards using this layout look like once saved.*

- **Drag a field** from the palette onto the preview card to place it.
  Drop it onto an occupied cell to push the cells after it to the right,
  within the row. If there is no room, the drop does nothing. Drop between
  two rows to insert a new row there.
- **Drag a placed cell** to move it elsewhere on the card.
- **Drag the handle on a cell's right edge** to resize its span.
- **Click a cell**, then use the align control to set it to start or end.
- **Click ✕** on a hovered cell to remove it — the title cell has no ✕.

With a cell selected, the keyboard works too: arrow keys move it, **+** and
**−** resize it, and **Delete** or **Backspace** removes it.

The preview is the real card renderer, not a mockup. It shows a sample
item with a value in every field. What you see is what a card looks like
once saved. Click **Save** to write the layout to the view, or **Cancel**
to discard your changes. **Reset to default** clears the draft back to the
built-in card.

## Scale is personal, the layout is shared

The layout you design is part of the view: every person who opens this
board sees the same fields in the same places. Card **scale** (zoom) is
different. It is a personal setting, stored in your browser, so it never
changes what a teammate sees.

## Presets

The **Presets** panel lists named layouts from a shared, instance-wide
library. Apply a preset to **copy** its layout into your draft — the view
never links to the preset itself. A later edit or removal of the preset
does not change a board that already applied it.

Click **Save current as preset…** to add the current draft to the library,
for reuse on other boards. You need the `cardpreset.create` permission
atom to save one; an administrator holds it through `global.manage`.

## Why every card is the same height

Radd reserves space by layout, not by content. An empty row still
reserves one chip row's height. The title cell always reserves room for
two lines, even when an item's title is one line long. A card's height
comes from the fields you placed, not from which of them happen to carry a
value on a given item.

The result: cards in the same column line up at the same height. One
thing can still make a card taller than its neighbors: real content
wrapping to a second line, like a long list of labels. No fixed
reservation can predict that.

---
*Mirrored from [project.radd-hq.com](https://project.radd-hq.com) on 2026-09-12. Documentation is written there; this copy is regenerated by `scripts/publish_wiki.py` and hand edits do not survive it.*
