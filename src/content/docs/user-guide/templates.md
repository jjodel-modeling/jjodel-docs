---
title: Templates
description: Start a project from a starter or a worked example, cloned into your workspace.
sidebar:
  order: 1.5
  badge:
    text: "3.1"
    variant: default
    class: version-3-1
  label: Templates
---

The **Templates** page, under **BROWSE** in the Dashboard's left bar, holds projects you can start from. Cloning a template copies it into your workspace as a new project: the clone is yours to change, and the original never changes.

Available since Jjodel 3.1.

![The Templates page with its filters and the starter projects](./images/templates-page.png)

## Finding a template

Each template is a card with a preview of its metamodel, a level (**Beginner**, **Intermediate**, **Advanced**), the number of metamodels, models and viewpoints it contains, a short description and the concepts it shows. The page has:

- a **search box**, matching names and concepts
- **CONCEPT** filters: Containment, Inheritance, References, Enumerations, Validation, Multiple metamodels, Simulation, Code generation
- **LEVEL** filters, with the number of templates at each level
- a suggested path, **New to Jjodel? Start here**: Library, Shapes, StateMachine, Families and Persons, Turnstile

Templates come in two groups. **Starters** are a metamodel and a sample model to build on, with nothing else attached. **Worked examples** are complete projects, with code generation templates ready to run.

| Template | Level | What it shows |
|---|---|---|
| Library | Beginner | Libraries, books, writers and members: containment, inheritance and cross references |
| Graph | Beginner | A graph whose edges are objects, each drawn as an arc from its source to its target |
| Shapes | Beginner | An abstract `Shape` and its concrete subclasses, instantiated by type |
| Families and Persons | Intermediate | Source and target of the classic Families2Persons transformation, with a model of each; the transformation is yours to write |
| StateMachine | Intermediate | The Heater state machine: an enumeration, nested states and one validation error left on purpose for you to find and fix |
| Turnstile | Intermediate | A turnstile state machine with its code generation templates, ready to generate and check against the simulator |
| Producer-consumer | Advanced | A Petri net of a producer and a consumer, two models of one metamodel, with its code generation templates |

## Cloning a template

Click **Clone** on a card. A dialog asks for the project name, filled in with the template's name; **Clone & open** creates the project and opens its dashboard.

In **Advanced** mode each card also shows a gallery id such as `turnstile@1`: the template's name and its version. Cite it when you refer to a template in teaching material or a paper, so readers find the same starting point.
