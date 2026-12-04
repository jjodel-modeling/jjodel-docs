---
title: Tabs and Editor Groups
description: Open metamodels, models and generators in tabs, split the editor into groups side by side, and give each tab its own viewpoint.
sidebar:
  order: 2.5
  badge:
    text: "3.2"
    variant: default
    class: version-3-2
  label: Tabs and Editor Groups
---

Every artifact you open in a project, a metamodel, a model, a text, a generator, opens in a **tab**. Tabs live in **editor groups**: by default there is one, and you can split the editor to put a second group beside it. Each tab keeps its own view settings, so the same model can be open twice, as a diagram in one viewpoint and as text or in another viewpoint next to it.

Available since Jjodel 3.2.

## Tabs

Clicking an artifact in the project's left bar opens it in a tab of the active group, or brings its tab forward if it is already open. Each tab carries, independently of the others:

- the **syntax** it shows: the abstract syntax, a viewpoint, the [textual notation](../textual-syntax/) or the Data manager, chosen from the syntax chip in the editor bar
- the **style** and **colors** of the abstract syntax, from the **View** menu
- whether the classes show their members, from **View › Show members**

The [Tree View](../tree-views/) adds two entries to the context menu of a model: **Open in new tab**, which opens another tab on it, and **Open beside**, which opens it in the group on the right. Both offer the viewpoints that apply, so the new tab starts in the one you pick.

## The editor bar

Above the canvas, the editor bar holds the controls of the current tab: undo and redo, snap to grid and **Auto layout**, delete and duplicate, validation, zoom, the **syntax chip**, the **Diagram** and **Text** switch, and **Split editor right**. When the bar is too narrow for all of them, the ones that do not fit move into an overflow menu.

The syntax chip reads the name of what the tab shows (`Structured`, `ChenNotation`, the language name for the text). It lists the abstract syntax, the viewpoints of the model and, in Advanced mode, its textual notation, followed by the Data manager.

## Editor groups

![A model as a diagram in the first group and as text in a second group on the right](./images/editor-groups-split.png)

**Split editor right** opens a second group beside the current one, with its own tab strip, and shows the current artifact there. Drag the divider between the groups to resize them. Some actions use the second group on their own: the **Code generation** button of a model opens the generator beside it.

When two groups are visible, one of them is **active**: the one you last clicked. The palette on the left serves the active pane, and the inactive pane runs no command, so a click on the palette never lands in the pane you are not working in.

The arrangement of groups and tabs is saved per user and per project, and comes back the next time you open the project.

## The project dashboard

Clicking the project name in the top bar opens the project dashboard full screen, over the groups. The groups and their tabs stay as they were underneath, and opening an artifact from the dashboard brings them back.
