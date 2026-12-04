---
title: Code Generation
description: Write generators as templates over a metamodel, preview the text they produce from a model, run the generated JavaScript and check it against the simulator.
sidebar:
  order: 13
  badge:
    text: "3.2"
    variant: default
    class: version-3-2
  label: Code Generation
---

A generator turns a model into text: source code, a configuration file, a report. In Jjodel a generator is a set of **templates** written over a metamodel, so it works on every model that conforms to that metamodel. You write the templates in a tab of the editor and see the generated text, from a model you choose, while you type.

Available since Jjodel 3.2, in **Advanced** mode. Code generation and the [textual notation](../textual-syntax/) share one setting, **Settings › Advanced › Code generation › Textual notation and code generation**, which is on by default.

## Generators

A generator belongs to a metamodel, and a metamodel can have several. The project's left bar lists them under **GENERATORS**, each with its metamodel; **+ New generator** adds one. The project dashboard has a **Generators** section too, showing how many templates each generator holds, with **Import** and **Export all**.

Click a generator to open its tab, the **Template Editor**, named after the generator and the metamodel (`Default · DemoESM`). From a model, the **Code generation** button at the bottom of the canvas opens the same tab beside the model, in a second editor group.

![The Template Editor of the Turnstile generator: templates on the left, the main template in the middle, the preview on the right](./images/code-generation-template-editor.png)

The column on the left of the tab manages the generator:

- the **Generator** selector switches between the generators of the metamodel
- **New generator**, **Rename the generator** and **Delete the generator**
- **Import a generator** reads a generator from a JSON file, **Export the generator** writes one
- below them, the generator's target profile and its entry file (for example `target js · main.js`)
- the list of **Templates**, each with its parameters, and **+ New template**

## Templates

Selecting a template opens it in the middle of the tab. A template has:

- a **Name**, by which other templates call it
- its **Parameters**, written as a comma-separated list
- a **Type**: the class of the first parameter. Several templates can share a name with different types; a call runs the template of the most specific class of its argument. A template with no type accepts any value and is the fallback for its name
- a **Mode**, **Text** or **Expression**

In **Text** mode the body is the output, with holes: `${expression}` writes the value of a JjEL expression at that point. To write the characters `${` themselves, escape them as `\${`. In **Expression** mode the whole body is one JjEL expression whose value is the output.

Templates call each other by name, as functions, and a hole can hold any JjEL expression. Two lines from the `main` template of the Turnstile example:

```text
// States: ${stc.nodes.map(s => s.name).join(", ")}
${target.ids}
```

The first writes the names of the states as a comment; the second writes the table of element ids that the JavaScript target provides.

Typing changes a draft, not the generator. **Save** (`Ctrl+S` or `Cmd+S`) writes every draft of the tab at once, as one undo step; **Revert** drops the draft of the current template, and **Delete** removes it.

The template language is called JjGen. Its holes and expressions are JjEL, so everything in the [JjEL reference](../../languages/jjel/) is available inside them.

## Preview, Run and Check

The right side of the tab has three views, all over the model chosen in **Model**, which lists the models that conform to the metamodel.

**Preview** shows the generated text, file by file, and updates as you edit. The text is linked to what produced it: hover a span to see its origin, click a model value to select its element on the canvas, and **Alt+click** to go to the template that wrote it.

**Run** executes the generated JavaScript in the browser, in an isolated worker, with the **Timeout** you set (2000 ms by default), and shows its output.

**Check** runs the generated program and the Jjodel [simulator](../simulation/) on the same scenario and compares the two runs step by step. It needs a metamodel bound to a simulation profile and a scenario stored on the model; the select next to **Check** lists the stored scenarios. The result says on how many steps the two agree, or at which step they diverge.

## Limits on a generation

A generation stops with an error when it takes more than 2000 ms, when its output passes 1,000,000 characters, or when templates nest more than 64 calls deep. A runaway template therefore cannot freeze the tab.

## Worked examples

The [Templates](../templates/) page has two projects with complete generators: **Turnstile**, a state machine with a scenario to check, and **Producer-consumer**, a Petri net with two models of one metamodel. Clone one, open its generator from the left bar, and choose the model in **Model** to see the generated program.
