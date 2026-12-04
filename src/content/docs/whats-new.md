---
title: What's New
description: Recent changes and updates to Jjodel.
sidebar:
  order: 2
---

## v3.2, December 2026

Jjodel 3.2 was released on 4 December 2026 and is live at [app.jjodel.io](https://app.jjodel.io). A model now opens as text beside its diagram, code can be generated from templates over a metamodel, and editors sit side by side in groups.

Projects: 3.2 saves in format 2.231 and opens projects saved by 3.0 and 3.1. An older save is migrated when you open it. A project saved by 3.2 cannot be opened by an earlier version.

**Models as text**

- A model also opens as text, in a syntax derived from its metamodel and named after the language. See [Models as Text](../user-guide/textual-syntax/). The Text tab sits beside the canvas, and selection follows between the two; a click on a generated span reveals where it comes from.
- Edit the text and the model follows: the edit is compared with the model and applied, moves and reorders included. When objects are renamed or reordered, a confirm panel lists the planned pairings before anything is written.
- The Text tab has completion, a hover card that can be pinned, outline and breadcrumb, rename, Format Document and Format Selection, and quick fixes for a misspelled keyword or an unknown reference. Validation and conformance problems show as markers, and JjEL inside the text is highlighted, checked and completed.
- Syntax styles: C-like, Pascal/Ada or indentation-based, and keyword overrides per token and per block, in a Syntax form or in EBNF. Expressions can be written with operators.
- A model's text can be exported and imported as a file. Object ids travel as comments, so an imported text matches the objects it came from.
- Text and code generation are on by default in Advanced mode; Settings › Advanced turns them off.

**Code generation**

- Generators made of templates over a metamodel; a metamodel can have several. The left bar lists them under **GENERATORS**, and the project dashboard imports and exports them as JSON files. See [Code Generation](../user-guide/code-generation/).
- The Template Editor tab holds the templates of a generator: each has parameters, a type that selects the template by the class of its argument, and a body written as text with `${...}` holes or as a JjEL expression. The **Code generation** button of a model opens the tab beside the model.
- **Preview** shows the generated text, linked to the model and to the template that wrote each span. **Run** executes the generated JavaScript in the browser, in a locked-down worker. **Check** compares a run of the generated code with the Jjodel simulator on a stored scenario.
- Generation is bounded: 2000 ms, 1,000,000 characters and 64 nested template calls per run.

**Editor groups**

- **Split editor right** opens a second editor group beside the first, each with its own tab strip. See [Tabs and Editor Groups](../user-guide/editor-groups/). A model or a metamodel can be open in two tabs at once, each with its own viewpoint, notation and colors.
- The editor bar is shared by the canvas and the text and switches a tab between Diagram and Text. A syntax chip gathers viewpoint, notation, textual syntax and Data Manager; syntax and colors are also in the View menu.
- Two panes share one palette, the active pane's, and the inactive pane runs no command.
- The project dashboard opens full screen over the groups, and the groups are kept per user and project.

**Abstract syntax**

- The metamodel canvas has one abstract syntax notation, with three node styles (**Accent bar**, **Ink**, **Solid**) and three color sets (**Blue**, **Slate**, **High contrast**) in the View menu. A palette of your own becomes a color set derived from one seed color. See [Appearance of the abstract syntax](../user-guide/metamodel-editor/#appearance-of-the-abstract-syntax).
- **View › Show members** shows or hides the members of the classes in a tab.
- **Hide relation** replaces the arrow of a reference with a chip, and **Hide inheritance** in the context menu does the same for a generalization.
- The View panel has a control for each view property that was reachable only from the Source tab, and a rules table on every conditional property.

**Transformations**

- A JjTL run reads several source models of one metamodel. The run dialog lists the included models, and the megamodel view draws one input edge per model. See [Several source models](../languages/jjtl/#several-source-models).
- Called, lazy and delegating rules, an environment of bound values, and `let` that keeps its value. `forall` ranges over several variables. See [Called, lazy and delegating rules](../languages/jjtl/#called-lazy-and-delegating-rules).
- Targets are placed inside their container through the trace, and errors name the rule and the source element.

**JjEL and JjScript**

- `is` follows the class hierarchy, `==` compares model objects by identity, and `and`/`or` short-circuit.
- JjScript links M1 objects across models through `Model::instance` (see [Set operators](../languages/jjscript/#set-operators)), records the target model as a dependency, and sets list values on attributes from array literals. `create attribute` honors its multiplicity clause.

**Dashboard and help**

- Dropping a `.jjodel` file on the dashboard imports it, with a report of what failed.
- Tips and announcements: a tips browser in the Help menu, a tips card beside the Jjodie button, and **Show tips** under Settings › Notifications.
- Large models open without an automatic layout above 500 nodes.

**Fixes**

- **Validate** checks the instances of the model's own metamodel. See [Validation](../user-guide/validation/).
- Arrows keep the geometry you gave them on the metamodel canvas.
- The Extends bar is always shown, and chips of a multi-select stay inside their box.
- The JjEL console of Jjodie reads the active model's metamodel.
- Unchecking composition or aggregation on a reference repaints the edge.

## v3.1, October 2026

Jjodel 3.1 was released on 27 October 2026 and is live at [app.jjodel.io](https://app.jjodel.io). Models can now run: you configure a semantics once on a metamodel and run any model that conforms to it.

Projects: 3.1 saves in format 2.230 and opens projects saved by 3.0. An older save is migrated when you open it. A project saved by 3.1 cannot be opened by an earlier version.

**Simulation**

- Run a model step by step. Bind the concepts of a metamodel to the roles of the engine, with a profile as a starting point: Petri net, flowchart or activity, state machine, extended state machine, DFA, NFA, Moore, Mealy. See [Simulation](../user-guide/simulation/).
- Events are instances in the model, guards and actions are JjEL expressions, and state attributes have a finite domain (boolean, enumeration, integer range). The rules of a step are in [Simulation semantics](../reference/simulation-semantics/).
- Inspecting a run: choose by hand or at random among enabled transitions, step back, move along a timeline, set invariants and breakpoints, save a run as a replayable scenario, and see coverage on the canvas.
- Registers can have a fixed bit width, read per element at Reset, and JjEL has fixed-width bit-vector values.
- I/O board: drive a running model from buttons, switches, sliders, a keypad, LEDs, 7-segment displays and gauges. A Clock device presses an event at a fixed period. The board has a front panel skin with four themes.

**Jjodie and Refactorings**

- Jjodie moved to a panel docked at the right of the editor, resizable from 420 to 760 pixels. The editor shrinks with it instead of sitting under it.
- A generated script arrives as a card with its effects listed. The effects are drawn on the canvas as a ghost preview before anything changes, the script can be edited with the preview following, and **Apply** is one undo step. See [Jjodie](../ai/jjodie/#generating-metamodels-and-models).
- In JjEL mode, the last expression is evaluated again whenever the canvas selection changes, and an evaluation that runs too long stops with a message.
- A script can be saved as a **Refactoring**, a project artifact you edit beside its metamodel or model and run from the Tools menu. See [Refactorings](../ai/jjodie/#refactorings).

**Templates and project structure**

- A Templates page under BROWSE holds starter projects and worked examples you clone into your workspace, with search and filters by concept and level. Seven gallery projects come with it: Library, Families and Persons, StateMachine, Graph, Shapes, Turnstile, Petri producer-consumer.
- **File › New** offers Project, Metamodel, Model, Viewpoint, Transformation and From template. The new model dialog asks which metamodel the model conforms to.

**Interface and performance**

- The top bar, editor toolbar, left palette, rails, status bar and menus were restyled on one set of tokens, with a denser layout.
- Sign in, registration and password reset have a new layout.
- Large models respond faster: References lists are built only when opened, and the canvas recomputes only the vertices that changed.

**Viewpoints and notation**

- Derive viewpoint: generate a viewpoint from a metamodel in Generic, UML statechart, Petri net, flowchart, UML activity or ER (Chen) notation. See [Deriving a viewpoint from a metamodel](../user-guide/viewpoints/#deriving-a-viewpoint-from-a-metamodel).
- Containers: a node can contain other nodes, drawn as frames and partitions, which covers BPMN lanes, composite states and orthogonal regions.
- Auto layout in the toolbar arranges the whole graph, containers and outside labels included.
- Edge ends: seven end glyphs, conditional ends and end roles on edge views.
- A viewpoint option gives each metaclass its own pastel colour, derived from a base colour, with per-class overrides.
- Symbol Editor: conditional borders per side, corner radius set by rules, a cloud shape, and a preview on three instances while you edit.
- Vertex labels can sit outside the symbol. Edge views and row views can be created from the canvas menus.

**Validation**

- A complete redesign of validation. Invariants and constraints are written declaratively on metamodel classes, with the full expressiveness of JjEL, and each rule carries its own message. A model is checked on demand: the results list every violation with its message, and the violating nodes are marked on the canvas. The ECA-based validation of 1.5 has been removed. See [Validation](../user-guide/validation/).

**JjScript and Jjodie**

- JjScript creates an M1 instance inside its container: `create instance of X "n" in Parent.ref`.
- On M1, `=` on a single-valued reference replaces its target and `= null` empties it; `+=` appends while the slot has room; `-=` and `remove y from x.ref` take a value out.
- Jjodie refuses a generated script that uses a reserved word as a name, and says why.

**Data Manager and AI providers**

- A reference section in the detail of a row links, changes and removes references, following the rules of the slot.
- **Test connection** lists the models of Anthropic, OpenAI and Gemini. The picker shows the newest model per family and the older ones on demand.

**Fixes**

- Two metaclasses with the same name in different metamodels are distinct for views.
- Undo after an inline edit on the canvas restores the previous value.
- Canvas export works for PNG, JPEG, SVG and the clipboard.
- A malformed `do` block in JjScript stops with an error instead of freezing the tab.
- Deleting an M1 edge removes the link, not the reference.

## v3.0, September 2026

Jjodel 3.0 was released on 15 September 2026 and is live at [app.jjodel.io](https://app.jjodel.io). It replaces the public beta that ran from July to September.

**Languages**

- JjTL (Jjodel Transformation Language): declarative model-to-model transformations with two-pass execution, automatic trace model, cross-type resolution, interactive `prompt`/`confirm` commands, and a hardened write-back pipeline (inherited attributes, reference-only transformations, arrays, enumeration literals). A rule can create nested objects inside a target feature, reference collections are dereferenced in `forall`, and contained source instances take part in the execution. See the [ER to Relational tutorial](../tutorials/05-er-to-relational/).
- JjEL (Jjodel Expression Language): `forall`/`exists` with set-theoretic semantics, `with...do` context binding, `implies`, null-safe navigation (`?.`, `??`), type checks with `is`, and a built-in library of more than one hundred methods for strings, numbers, collections, and dates.
- JjScript: imperative metamodel editing with structural commands, `validate`, `undo`/`redo`, `forall` bulk edits, and interactive `let` bindings. Name resolution only considers the element kinds a command accepts, prefers an exact-case match, and reports an ambiguous name instead of picking one.

**Modeling environment**

- Complete UI redesign with progressive disclosure (Basic and Advanced modes) and redesigned side panels.
- Megamodel view: a project-level overview of metamodels, models, viewpoints, and transformations with their relations.
- Edge rendering: Manhattan routing, per-edge labels with overlap avoidance, segment dragging, and edge markers.
- Improved tree views and Ecore/XMI round-trip (including EDataType export), and Ecore import from the UI.
- Multi-language Console: a single input with three modes (Jjodie assistant, JjScript, JjEL), a mode chip with picker, keyboard cycling, and `/jjel`, `/js`, `/ask`, `/help` meta-commands.

**Data Manager**

- A third way to work on a model, next to the canvas and the tree view: a table of instances per metaclass, with forms to create, edit and delete them, a containment outline, a one-hop neighborhood diagram on each row, and a delete preview that shows the cascade and the dangling references before anything is removed. See [Data Manager](../user-guide/data-manager/).
- Reachable from the model entry in the project sidebar and from the syntax picker in the toolbar (**Data manager**).
- The Data Manager is the only place where an instance renders as a form. Its configuration is one per project and does not depend on the active viewpoint: select **Data Manager** in the project sidebar and the properties rail offers **Form theme** (Comfortable, Compact, Sectioned, Dense), **Palette** (Slate, Paper, Ink, Mist) and a per-metaclass table of widget overrides.
- Form layout comes from the metamodel: a twelve-column grid where each type has a width, with no per-field settings. See [Configuring the Data Manager](../user-guide/data-manager/#configuring-the-data-manager).

**View Designer**

- Views are authored declaratively from the properties panel: **Applies to**, **Structure**, **Symbol**, **Form** tabs, plus **Source** in Advanced mode. The JSX template path of 1.5 is no longer interpreted. See [View Designer](../user-guide/view-designer/).
- Instance nodes render with a header (underlined instance name, secondary type), a two-column attribute compartment, an optional accent bar, and a footer for empty slots. Structure options depend on the shape: what a symbol cannot host is not offered, and the panel says why.
- A library of value renderers shared by nodes, tables and forms: swatches, chips, reference pills, booleans, numbers with units, dates, progress, code. Collections show four values and a `+k` chip. Singletons without values render as a pill (`Color::Red`).
- A renderer inspector (Alt+click a row) shows the four detection rules, which one won and why, and lets you change the renderer; the change is written to the metamodel as an annotation.
- The **Form** tab of a vertex view overrides the widget of each feature, and the override also decides how the row renders in the node.

**Metamodel**

- Annotations in the `jjodel/` namespace drive rendering: `renderer`, `unit`, `min`, `max`, `multiline`. See [Metamodel Annotations](../reference/metamodel-annotations/).
- Names are unique among siblings in a model (two instances with the same container cannot share a name) and across a metamodel (case-sensitive, with a warning on near-duplicates; datatypes have their own namespace). Auto-generated names never shadow a name you typed, and a duplicate metamodel or model name gets a numeric suffix.
- An `EInt` attribute marked as ID numbers new instances automatically.

**Saving**

- One **Save project** action shared by the toolbar, the Data Manager and Save & Exit. The autosave runs after fifteen seconds of inactivity, at most every two minutes, without notifications; the top bar shows the time of the last save.

**AI assistance**

- Jjodie assistant integrated in the Console: natural-language requests are translated to JjScript and executed, in the scope shown to the model. Configurable providers: OpenAI, Anthropic, DeepSeek, Mistral, Gemini, Groq, Kimi, Ollama, or local.
- The [AI in Jjodel](../ai/overview/) chapter documents Jjodie, mapping suggestions, documentation generation, and provider configuration in one place.

**Known limits**

- `jjodel/*` annotations are not preserved by an Ecore export and re-import.
- An instance created from the Data Manager while the canvas of its model is closed appears on the diagram only once you open the canvas.

## v2.0

**New**
- Property dialog on the model editor supporting default and custom syntax.
- Cross-metamodel references and class extensions displayed directly on classes.
- Background grid with snap-to-grid alignment.
- Zoom in/out controls.

**Improved**
- Palette redesigned with new icons. Icons added to editor tabs.
- Refined default abstract syntax.
- Multiplicity labels visible on edges.
- Console results, state visualization, and node attribute display improved.
- Contextual menu and user profile management refined.

**Fixed**
- General bug fixes and performance improvements.

## v1.50

**Fixed**
- Session management: reloading the page no longer forces re-login.

## v1.41

**New**
- Console Tips: tooltips on console outputs with suggested keys.
- Model dependencies: models can depend on other models (extend-like), supporting chains (A to B to C) and loops.
- Cross-Reference Activation for classes (inheritance) and features (type).
- Context-menu containment expanded.

**Improved**
- Edge behavior updated. Note: older saves may show side effects.

**Fixed**
- Models can now be deleted from the project structure.
- Viewpoints can now be deleted (except the active one).
- Containment references correctly update `.parent` properties.

## v1.4

Redesigned user interface with a cleaner layout, simplified navigation, and modern aesthetic.

- Left-hand menu consolidating all major actions.
- Refined layouts for diagrammatic modeling.
- Improved tree views, property editors, and viewpoint panels.

## v1.3

Viewpoints and views can now be deleted.

## v1.2

Extension mechanism in the metamodel editor.

## v1.1

Bug fixes.

## v0.x

Pre-release for internal use only.
