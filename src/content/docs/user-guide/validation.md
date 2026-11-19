---
title: Validation
description: Write invariants on metamodel classes as JjEL rules, with your own messages, and check a model against them.
sidebar:
  order: 8
  badge:
    text: "3.1"
    variant: default
    class: version-3-1
  label: Validation
---

A metamodel says which elements exist and how they connect. It cannot say that a relationship joins two different entities, that every entity has a key, or that a state machine has exactly one initial state. Validation rules say it. A rule is an invariant attached to a class: a JjEL expression that must be true for every instance of that class, and a message that tells the modeler what is wrong when it is not.

Available since Jjodel 3.1.

## Rules are declarative

A rule states a condition; it does not describe how to check it. You write what must hold, in JjEL, and Jjodel evaluates it on each instance of the class. There is no event to hook, no state to write, and no error to clear by hand: when the model satisfies the condition again, the violation goes away at the next validation.

The body of a rule has the full expressiveness of [JjEL](../../languages/jjel): navigation along references, the collection library, quantifiers, `implies`, null-safe access, type checks.

This replaces the validation of Jjodel 1.5, where a validation viewpoint held ECA rules that wrote error keys into `node.state` from an `onDataUpdate` handler. That mechanism has been removed.

## Writing a rule

Rules belong to the metamodel, because they predicate on its classes.

1. Open the metamodel and switch to **Advanced** mode.
2. Click the **Validation rules of this metamodel** button in the toolbar (the list-check icon). The **Validation rules** dialog opens.
3. Select a class in the **Classes** column. The middle column lists **Rules of** that class; a number next to a class name counts its rules.
4. Click **New rule**. The rule gets a generated name and opens on the right.

The rule editor has four parts:

- **Name**: an identifier for the rule, shown in the results next to each violation.
- **Active**: a switch. An inactive rule is kept but not evaluated, and the rule list marks it **off**.
- The **body**, under a line that reads `self: <class>`: the JjEL condition.
- **Message**: the text shown to the modeler when the rule is violated. Write it for the person fixing the model, not for the author of the rule.

Changes are saved when a field loses focus. The trash icon deletes the rule after a confirmation.

Rules apply along the class hierarchy. A rule on `NamedElement` checks every `Entity`, `Attribute` and `Relationship`, and a rule on a subclass adds to the inherited ones instead of replacing them. When you select a subclass, its inherited rules appear below its own under **Inherited**, read-only, with the class they come from.

## What a rule can see

A rule is evaluated once for each instance of its class, and of the class's subclasses. During that evaluation:

| Name | Is |
|------|----|
| `self` | The instance being checked |
| `self.<feature>` | The value of an attribute, or the target of a reference, of that instance |
| `<feature>` | The same value without `self.` (`left` is `self.left`). Writing `self.` is clearer, and it is required when a feature has the same name as a class or another identifier |
| `self.parent` | The object that contains the instance, or `null` if it sits at the top of the model |
| `self.instanceOf` | The class of the instance |
| `Entity` (any class name) | That class: `Entity.instances`, `Entity.allInstances` |

What a feature holds depends on its multiplicity:

- A **single-valued reference** holds the target instance, or `null` when it is not set.
- A **multi-valued reference** or attribute is always a list, `[]` when empty, never `null`.
- An **attribute** holds its value. An enumeration value reads as the name of the literal, a string: `self.kind == "weak"`. An empty attribute reads as its default value.

`Entity.instances` and `Entity.allInstances` range over the instances of **the model being validated**, not over the whole project, so a rule that counts states in one state machine is not confused by another model of the same language. `instances` holds only the direct instances of the class; `allInstances` adds the instances of its subclasses. On an abstract class, `instances` is always empty: use `allInstances`.

`==` between two model elements compares identity. `self.left == self.right` is true only when both ends are the same entity, not when two entities happen to have the same name.

## The body must return a boolean

A rule gives a verdict only when its body evaluates to `true` or `false`. Nothing is converted: a list, a number, a string or `null` is not a verdict, and the evaluation counts as **not evaluable**.

Three common ways to get a non-boolean by accident:

- **`forall` returns a list.** `forall a in self.ownedAttributes : a.isKey` returns one boolean per attribute, `[true, false]`, not a verdict. Quantify with the collection methods `all`, `any` and `none`, or with `exists`. The dialog repeats this under the editor.
- **Missing parentheses.** `self.name.isNotBlank` returns `null`, because only a few string properties work without parentheses (`length`, `size`, `isEmpty`, `isNotEmpty`, `toUpper`, `toLower`, `trim`). Write `self.name.isNotBlank()`.
- **A number or a list on its own.** `self.ownedAttributes.size` is a number: compare it, `self.ownedAttributes.size > 0`, or write `self.ownedAttributes.isNotEmpty`.

## Examples

On the ER metamodel of [tutorial 1](../../tutorials/01-er-metamodel):

| Class | Body | Message |
|-------|------|---------|
| `Relationship` | `self.left != self.right` | A relationship must connect two different entities. |
| `Entity` | `self.ownedAttributes.any(a => a.isKey)` | Every entity needs at least one key attribute. |
| `NamedElement` | `self.name.isNotBlank()` | Every element needs a name. |

The third rule sits on the abstract superclass and checks entities, attributes and relationships alike.

## Rule patterns

Most rules are a variation of one of these. Each line has been evaluated against an ER model; adapt the class and feature names to your metamodel.

| What must hold | Class | Body |
|----------------|-------|------|
| A reference is set | `Relationship` | `self.left != null and self.right != null` |
| A list is not empty | `Entity` | `self.ownedAttributes.isNotEmpty` |
| At least one element satisfies P | `Entity` | `self.ownedAttributes.any(a => a.isKey)` |
| Exactly one element satisfies P | `Entity` | `self.ownedAttributes.count(a => a.isKey) == 1` |
| Every element satisfies P | `Entity` | `self.ownedAttributes.all(a => a.name.isNotBlank())` |
| No element satisfies P | `Entity` | `self.ownedAttributes.none(a => a.name.isBlank())` |
| A text is filled in | `NamedElement` | `self.name.isNotBlank()` |
| A naming convention | `Entity` | `self.name.matches("^[A-Z][a-zA-Z0-9]*$")` |
| A condition applies only in some cases | `Attribute` | `self.isKey implies self.name.isNotBlank()` |
| An optional reference, checked only when set | `Relationship` | `self.right != null implies self.left != self.right` |
| Names unique within the owner | `Entity` | `(forall a in self.ownedAttributes : a.name).distinct().size == self.ownedAttributes.size` |
| Names unique in the model | `Entity` | `Entity.allInstances.all(e => e == self or e.name != self.name)` |
| The element is used somewhere | `Entity` | `Relationship.allInstances.any(r => r.left == self or r.right == self)` |
| The element sits in the right container | `Attribute` | `self.parent is Entity` |
| A count over the whole model | `State` | `State.allInstances.count(s => s.isInitial) == 1` |

Two notes on these patterns:

- `implies` is the idiomatic way to write a conditional rule. It also protects a navigation: in `self.right != null implies self.right.name != ""` the right side is not evaluated when `right` is not set, so the rule does not fail on an incomplete model.
- A rule that counts over the whole model, like the last one, is still evaluated once per instance of its class. When the model has two initial states, every state reports the violation. Put such a rule on the class whose instances should carry the message, typically the root container of the model.

## Validating a model

Open a model and click **Validate the open model against the active rules** in the toolbar (the shield icon). Jjodel evaluates every active rule on every instance of its class and its subclasses, then opens the **Validation** dialog for that model.

The dialog always shows three numbers, even when they are zero:

- **violations**: instances for which a rule returned `false`
- **rules inactive**: rules switched off, so you know what was not checked
- **not evaluable**: evaluations that produced no verdict (see below)

Below the numbers, a line reports how many rules ran over how many instances and how long it took. Each violation lists the element, your message and the rule name; click it to select the element in the editor. Notes at the bottom report the rules that do not compile and did not run, and the rules that found no instance to apply to because their class has no instances in this model. Without those notes, a rule that never ran would look exactly like a rule that passed.

## When a rule is not evaluable

"Not evaluable" means the rule could not decide, on that instance, whether the model is right or wrong. It is never counted as a violation, and never as a pass. There are three causes:

| Cause | Example | Fix |
|-------|---------|-----|
| The evaluation failed | `self.right.name != ""` on a relationship whose `right` is not set: `.name` on `null` is an error | Guard the navigation: `self.right != null implies self.right.name != ""`, or use `self.right?.name` |
| A name does not exist | `self.lft != null`: the class has no feature `lft` | Fix the spelling. A name the class does not declare makes the evaluation not evaluable even behind `?.`, because a verdict computed on a missing name would be meaningless |
| The body did not return a boolean | `forall a in self.ownedAttributes : a.isKey`, `self.name.isNotBlank` | See [The body must return a boolean](#the-body-must-return-a-boolean) |

A few instances not evaluable usually means the model is incomplete: an unset reference on an element still being built. **Every** instance not evaluable for the same rule almost always means the rule itself is wrong: a misspelt feature, a missing `()`, or a `forall` where `all` was meant.

A body that does not parse at all, for example `self.name = "x"` instead of `==`, is reported apart: the rule does not compile and does not run on any instance.

To find the cause, try the body in the [Console](../console) in JjEL mode with `self` replaced by the name of an instance: `Person.ownedAttributes.any(a => a.isKey)` shows what the rule on `Entity` answers for the entity `Person`, and a failing navigation shows its error.

## Feedback in the editor

Violations also appear on the model. The nodes of violating instances carry a red marker, and the violations enter the problems of the model next to its conformance checks.

Next to the **Validate** button, one indicator says how current that feedback is:

- **Not validated**: no validation has run on this model in this session. No markers means nothing was checked, not that the model is valid.
- **No violations** or **N violations**: the result of the last run.
- **Changed since validation**: the model or the rules changed after the last run. The markers are withdrawn rather than left on screen, because they may no longer be true. Validate again.

Validation runs when you ask for it. It does not re-run on every edit.

## Where rules live

Rules are stored in a validation viewpoint of the project, which is created when you write the first rule and saved with the project. In the tree view, **Viewpoints** lists three concerns, **Syntax**, **Data Manager** and **Validation**; the **Validation** branch shows the validation viewpoint with its rules and their context class, and says so when the project has none.

Validation is separate from conformance. Conformance checks what the metamodel itself states (types, multiplicities, containment, names) and needs no rules. Validation checks what you add on top of it.

## Known limits

- A project has one validation viewpoint. Grouping rules into several viewpoints and switching them on and off as a set is planned; today each rule is activated on its own.
- Every violation is reported as an error. Severities are not available yet.
- A message is fixed text. It cannot yet include values from the violating instance.
- Validation checks the open model. Validating every model of a project in one run is not available yet.
- Deleting a class does not yet ask what to do with the rules written on it.
- The dialog counts the evaluations that are not evaluable but does not list their cause; use the Console as described above.
