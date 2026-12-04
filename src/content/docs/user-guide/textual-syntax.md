---
title: Models as Text
description: Open a model as text in a syntax derived from its metamodel, edit it there, and choose the style of the notation.
sidebar:
  order: 12
  badge:
    text: "3.2"
    variant: default
    class: version-3-2
  label: Models as Text
---

A model in Jjodel can be read and edited as text as well as on the canvas. The text follows a notation derived from the metamodel: every class of the metamodel becomes a block, every attribute and reference a line inside it. You do not write a grammar first; it exists as soon as the metamodel does, and it changes when the metamodel changes.

Available since Jjodel 3.2, in **Advanced** mode.

:::note
The textual notation and code generation share one setting: **Settings › Advanced › Code generation › Textual notation and code generation**. It is on by default; in **Basic** mode neither is shown.
:::

## Opening the text of a model

Open a model, then click **Text** in the editor bar, next to **Diagram**. The text opens in a tab of its own, named after the model and the language (`demoESM · DemoESM`). The same entry is in the syntax chip of the editor bar, under the viewpoints, labelled with the language name.

![The text of a model, with the outline on the left and the bar above](./images/model-text-tab.png)

The text tab has three parts:

- the **outline** on the left, with the objects of the text and a filter box; **Hide the outline** in the bar removes it
- the **text** in the middle, a code editor with line numbers
- the **bar** above, with a breadcrumb of the current position, the status of the text, the **Notation style** selector, **Export the text** and **Import a text**

For the turnstile model of the Templates page, the text reads:

```text
Initial {
  transitions {
    Transition {
      effect ["model.[coins] := model.[coins] + 1"]
      nextState Initial[0]
      event coin
    }
  }
}
Event coin {}
```

A block opens with the name of its class, followed by the object's name when it has one. Attributes and references are lines inside it, and contained objects are nested blocks. A reference names its target, here `Initial[0]` and `coin`.

## Creating a model from text

A model can also start as text. In the project's left bar, the button next to a metamodel, **New model from text**, opens an empty text tab named `New model · <metamodel>`. Type the model in the notation of the language; the bar counts the objects read so far, and **Create model** creates the model with the name in the bar.

## Editing a model from its text

Type in the text and the model follows. After a pause of less than a second the text is compared with the model and the difference is applied: new objects are created, values change, objects that left the text are deleted, and moved or reordered objects keep their identity. The status in the bar says what happened:

- **Up to date**: text and model agree
- **Editing…**: you are typing
- **Applied**: the last edit reached the model
- **n problems · not applied**: the text does not parse or does not conform; nothing was written
- **Not applied · confirm below**: the edit renames, reorders or deletes objects in a way the comparison cannot settle alone

In the last case a confirm panel lists the pairings it plans (which object of the text is which object of the model) and the deletions. **Confirm** writes the edit as one undo step; closing the panel applies nothing.

Selection follows between the text and the canvas when both are open: select an object on the canvas and the text shows it, move the cursor into a block and the canvas selects its object.

## Language service

The text editor knows the grammar and the metamodel:

- **Completion** offers the keywords, features and targets valid at the cursor
- a **hover card** describes the element under the pointer; it can be pinned so that it stays open
- the **outline** and the **breadcrumb** show where you are
- **Rename** renames an object and every reference to it
- **Format Document** and **Format Selection** reindent the text in the current style
- **Quick fixes** correct a misspelled keyword or an unknown reference
- validation and conformance problems appear as markers on the lines that cause them

Expressions written in JjEL inside the text (a guard, an effect) are highlighted, checked and completed as JjEL.

## Notation styles

The **Notation style** selector in the bar changes how the text looks without changing the model:

- **C-like**: blocks in braces, the default
- **Pascal/Ada**: blocks opened and closed by keywords
- **Indentation**: blocks marked by indentation alone

The style is stored with the metamodel, so every model of the language uses it.

### Customizing the syntax

![The Syntax form at the level of the language, with the preview on the right](./images/model-text-syntax-form.png)

**Syntax** in the bar opens a form over the notation, with a live preview on the right. At the level of the language you set the language name, the style, the case of class names and of literals, whether a blank line precedes a containment, which classes may appear at the top level, and the tokens that open and close a block, assign a value, end a statement and write a list.

At the level of a class you choose whether the block starts with a keyword or is positional (no keyword), add a head prefix, and set the block tokens for that class only. At the level of a feature you set its keyword, whether each item of a list repeats the keyword, and whether the value is written inline.

**EBNF** shows the same notation as an EBNF grammar. The grammar is generated from the metamodel; the annotations you add on top of it are what the Syntax form edits, and you can also edit them in the EBNF view. Both views have **Save** and **Discard**: a change is a draft until you save it, and the issues of a draft are listed under the bar.

## Files

**Export the text** downloads the text of the model as a file. The ids of its objects travel as comments, so when the file is read back with **Import a text** each block finds the object it came from. An import is a change like any other: it is compared with the model and goes through the confirm panel when it needs one.

## What the text cannot change

The grammar always derives from the metamodel. To add a construct to the language, change the metamodel: the Syntax form and the EBNF view change how existing constructs are written, not which constructs exist.
