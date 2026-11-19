---
title: JjEL Reference
description: Complete reference for the Jjodel Expression Language.
sidebar:
  badge:
    text: "3.0"
    variant: default
    class: version-3-0
  order: 2
---

JjEL (Jjodel Expression Language) is a declarative language for navigating models, querying elements, and computing values. You use it in the Console, in validation rules, in JjTL guards and mappings, and inside JjScript expressions.

Available since Jjodel 3.0.

JjEL is side-effect-free: expressions read data but never modify it. If you need to create or modify model elements, use JjScript.

## Where JjEL is used

| Context | Example |
|---------|---------|
| Console (JjEL mode) | `forall c in classes : c.name` |
| [Validation rules](../../user-guide/validation) | `self.ownedAttributes.any(a => a.isKey)` |
| JjTL guards | `where { not isAbstract and attributes.isNotEmpty }` |
| JjTL mappings | `tableName := name.snakeCase()` |
| JjScript | `eval forall c in classes such that c.isAbstract : c.name` |

## Comments

Line comments start with `--` and run to the end of the line:

```jjel title="JjEL"
-- names of all abstract classes
forall c in classes such that c.isAbstract : c.name
```

`//` is **not** a comment in JjEL: it reads as two division operators, and the expression does not parse. The examples on this page use `--` throughout, so you can paste them as they are.

## Context identifiers

The identifiers available to an expression depend on where it runs. In the Console, the evaluation context binds the active metamodel and its models:

| Identifier | Returns |
|------------|---------|
| `classes` | All classes in the active metamodel |
| `attributes` | All attributes in the active metamodel |
| `references` | All references in the active metamodel |
| `enumerations` | All enumerations in the active metamodel |
| `packages` | All packages in the active metamodel |
| `instances` | All instances in the models of the active metamodel |
| `metamodel`, `project` | The active metamodel and the current project |
| `data`, `node` | The selected element and its layout node |
| `Entity` (any class name) | That class |
| `Person` (any instance name) | That instance, when no other instance has the same name |

When two instances share a name, the bare name is left unbound and the Console suggests the qualified form `Entity.Person`, which picks the instance named `Person` among the instances of `Entity`.

In a validation rule, `self` is the instance being checked. In JjTL rules, the matched source element is the implicit context instead, and its properties are accessed unqualified.

## Navigating a model

The examples in this section use the ER metamodel of [tutorial 1](../../tutorials/01-er-metamodel): an abstract `NamedElement` with a `name`, and its subclasses `Entity` (with the containment reference `ownedAttributes`), `Attribute` (with the boolean `isKey`) and `Relationship` (with the references `left` and `right`).

### Classes

A class, written by its name, exposes its structure:

| Property | Returns |
|----------|---------|
| `name`, `isAbstract`, `isInterface` | Name and flags |
| `attributes`, `references`, `operations` | Its own features |
| `superclass`, `superclasses`, `allSuperclasses` | First direct parent, direct parents, all ancestors |
| `subclass`, `subclasses`, `allSubclasses` | First direct child, direct children, all descendants |
| `instances` | The instances whose class is exactly this one |
| `allInstances` | The instances of this class **and of all its subclasses** |

```jjel title="JjEL"
Entity.superclass.name                      -- "NamedElement"
forall c in NamedElement.subclasses : c.name -- ["Entity", "Attribute", "Relationship"]
Entity.instances.size                       -- number of entities in the model
NamedElement.allInstances.size              -- every entity, attribute and relationship
```

:::caution[`instances` does not include subclasses]
`NamedElement.instances` is always empty, because `NamedElement` is abstract and has no instance of its own. Use `allInstances` whenever the class has subclasses. The inheritance properties are all lowercase after `super` and `sub`: `subClasses` is not a property and returns `null`.
:::

The inheritance properties work only after a dot (`Entity.subclasses`). Inside `with Entity do ...` they are not available as bare names.

### Instances

An instance exposes the features of its class under their own names, plus a few built-in properties:

| Property | Returns |
|----------|---------|
| `name` | The instance name |
| `instanceOf` | Its class (`p.instanceOf.name` is the class name) |
| `parent` | The object that contains it, or `null` at the top level |
| `<attribute>` | The attribute value. An enumeration value reads as the literal's name, a string |
| `<reference>` | The target instance, or `null` when a single-valued reference is not set. A multi-valued reference is always a list, `[]` when empty |

```jjel title="JjEL"
-- p is an Entity
p.name                          -- "Person"
p.instanceOf.name               -- "Entity"
p.ownedAttributes.size          -- 2
p.ownedAttributes.first.name    -- "id"
p.ownedAttributes.first.parent  -- p itself: the attribute is contained by p
```

A user-defined feature named like a built-in (`name`, `parent`) takes priority over it. `className` applies to classes only: on an instance it raises an error that suggests `instanceOf.name`.

An empty single-valued attribute reads as its declared default value. Without a default it reads as `false`, `0`, `""` or the first literal when the attribute is mandatory (lower bound 1 or more), and as `null` otherwise.

### Identity and type tests

`==` on two model elements compares identity: they are equal when they are the same element, whatever path reached them. Two different instances with the same values are not equal.

```jjel title="JjEL"
r.left == r.right                              -- true only if both ends are the same entity
p.ownedAttributes.first.parent == p            -- true
p.instanceOf == Entity                         -- true
```

`is` checks the class including inheritance: an `Entity` instance `is Entity` and `is NamedElement`, but not `is Attribute`.

## Property access

Use dot notation to access properties of a single element:

```jjel title="JjEL"
-- p is an instance of a Person class
p.name               -- "Alice"
p.age                -- 25
p.sex                -- "Male" (enumeration value, as a string)
p.instanceOf.name    -- "Person"
```

Metamodel elements are navigated the same way:

```jjel title="JjEL Console"
> State.name
"State"

> State.isAbstract
false

> forall a in State.attributes : a.name
["name", "isInitial", "isFinal"]
```

Accessing a property on a **collection** is an error. Use `forall` instead:

```
> classes.name
Cannot access property 'name' on a collection. Use 'forall x in collection : x.name' to project it over each element.
```

## Iteration: forall

`forall` is the fundamental construct of JjEL. It has set-theoretic semantics: it selects and optionally transforms elements from a collection, and it **returns a collection**.

**Syntax:**
```
forall <variable> in <collection> [such that <filter>] [: <projection>]
```

The two separators have distinct roles: `such that` (or its shorthand `|`) introduces a boolean filter, `:` introduces a value projection. They are not synonyms.

| Form | Returns |
|------|---------|
| `forall x in S such that P` | The elements where P is true |
| `forall x in S : expr` | Each element transformed by expr |
| `forall x in S such that P : expr` | Filter, then transform |

The result keeps the order of `S` and its repetitions. Add `.distinct()` when you want each value once.

**Examples:**

```jjel title="JjEL"
-- project: all class names
forall c in classes : c.name

-- filter + project: names of abstract classes
forall c in classes such that c.isAbstract : c.name

-- filter only: abstract classes (returns the elements themselves)
forall c in classes such that c.isAbstract

-- nested: all attribute names across all classes
forall c in classes : forall a in c.attributes : a.name

-- chain collection methods on the result
(forall c in classes : c.attributes.size).sum()
```

`forall ... : P` with a boolean `P` gives a list of booleans, one per element, not a single `true` or `false`. To ask whether every element satisfies `P`, use `S.all(x => P)` (see [Boolean quantifiers](#boolean-quantifiers)).

### Several variables

A `forall` can bind several variables at once. The result ranges over their combinations, the first variable outermost:

| Form | Means |
|------|-------|
| `forall x, y in S ...` | `x` and `y` both range over `S` (every ordered pair, `(a, a)` included) |
| `forall x in A, y in B ...` | `x` ranges over `A`, `y` over `B` |
| `forall c in classes, a in c.attributes ...` | a later collection may use an earlier variable |

```jjel title="JjEL"
-- every class with each of its attributes
forall c in classes, a in c.attributes : c.name + "." + a.name

-- pairs of distinct classes with the same name
forall x, y in classes such that x != y and x.name == y.name : x.name
```

Without a projection, the result is a list of records, read as `p.x`, `p.y`.

The `forall x in S do ...` form belongs to JjScript, where it runs a command for each element. JjEL does not accept it.

## Existence: exists

`exists` checks whether at least one element in a collection satisfies a condition. It returns a boolean.

**Syntax:**
```
exists <variable> in <collection> such that <predicate>
exists <variable> in <collection> | <predicate>
```

`|` is a shorthand for `such that`. The `:` separator is not accepted for `exists`; it is reserved for `forall` projections, which keeps nested expressions unambiguous:

```jjel title="JjEL"
-- does any class have attributes?
exists c in classes | c.attributes.size > 0

-- is there a class named "Person"?
exists c in classes such that c.name == "Person"

-- nested inside a forall
forall c in classes | (exists a in c.attributes | a.isDerived) : c.name

-- several variables: two distinct entities with the same name?
exists x, y in Entity.instances such that x != y and x.name == y.name
```

`exists x in S | P` is equivalent to `(forall x in S such that P).isNotEmpty`.

## Boolean quantifiers

The collection methods `all`, `any` and `none` take a lambda and return a boolean:

| Method | True when |
|--------|-----------|
| `S.all(x => P)` | every element satisfies P (also true on an empty collection) |
| `S.any(x => P)` | at least one element satisfies P |
| `S.none(x => P)` | no element satisfies P |
| `S.count(x => P)` | (a number) how many elements satisfy P |

```jjel title="JjEL"
p.ownedAttributes.any(a => a.isKey)
p.ownedAttributes.count(a => a.isKey) == 1
Entity.instances.all(e => e == p or e.name != p.name)
```

JjEL has no `forAll` method: written with a capital A it reads as the `forall` keyword and does not parse after a dot. Use `all`.

## Context binding: with...do

`with...do` establishes a context object whose properties are directly accessible in the body. It is the standard way to give a Console expression an explicit subject:

```jjel title="JjEL"
-- with a class selected in the editor
with data do name.pascalCase()

with data do forall a in attributes : a.name

-- nested
with data do
  with attributes.first do name + ": " + type
```

Property lookup in the body checks the `with` context first, then the enclosing scope.

## Conditional expressions

```
if <condition> then <value1> [else <value2>]
```

If `else` is omitted, the expression returns `null` when the condition is false.

```jjel title="JjEL"
if c.isAbstract then "abstract" else "concrete"
(if c.attributes.size > 5 then "tbl_" else "") + c.name.snakeCase()
```

## Lambdas

Anonymous functions, used with collection methods that take a function argument (`all`, `any`, `sortBy`, `groupBy`, `filter`, ...):

```jjel title="JjEL"
classes.filter(c => c.isAbstract)
classes.sortBy(c => c.name)
(forall a in attributes : a.type).groupBy(t => t)
```

The lambda body extends to the end of the expression:
```
a => a.name == "test" and a.isKey
-- parses as: a => (a.name == "test" and a.isKey)
```

The colon form `a: expr` is not a lambda: `coll.all(a: a.isKey)` does not parse. Write `a => expr`.

For plain filtering and mapping, `forall` usually reads better than `filter`/`map`; the methods remain available for chaining.

## Operators

### Comparison

| Operator | Meaning |
|----------|---------|
| `==` | Equal: by value for numbers, strings and booleans, element by element for lists, by identity for model elements |
| `!=` | Not equal |
| `<`, `>` | Less than, greater than |
| `<=`, `>=` | Less or equal, greater or equal |
| `is` | Type check, including inheritance |

### Logical

| Operator | Meaning |
|----------|---------|
| `and` | Logical AND (short-circuit) |
| `or` | Logical OR (short-circuit) |
| `not` | Logical NOT |
| `implies` | Logical implication (`P implies Q` = `not P or Q`) |

`implies` reads like natural language and is the idiomatic form for constraints. Because it short-circuits, it also guards a navigation that would fail on `null`:

```jjel title="JjEL"
c.isAbstract implies c.subclasses.isNotEmpty
r.right != null implies r.left != r.right
```

### Arithmetic

| Operator | Meaning |
|----------|---------|
| `+` | Addition, string concatenation, or list concatenation |
| `-` | Subtraction |
| `*` | Multiplication, or string repetition (`"ab" * 3` is `"ababab"`) |
| `/` | Division (`null` on division by zero) |
| `%` | Modulo |

### Null-safe navigation

| Operator | Behavior |
|----------|----------|
| `?.` | Returns `null` if the left side is null, instead of raising an error |
| `??` | Returns the right side if the left side is null |

```jjel title="JjEL"
r.right?.name                    -- null if right is not set
r.right?.name ?? "unset"
a.parent?.parent?.name ?? "top level"
```

### Type checking

```jjel title="JjEL"
p is Entity
p is NamedElement                -- true: Entity inherits from NamedElement
value is String
```

`is` checks type membership including supertypes. Primitive aliases are accepted (`EString`/`String`, `EInt`/`Integer`, `EDouble`/`Double`/`Number`, `EBoolean`/`Boolean`, `Array`/`List`/`Collection`). `x is Null` does not parse: write `x == null`.

### Index access

```jjel title="JjEL"
attributes[0]                    -- first attribute
attributes[attributes.size - 1]  -- last attribute
```

Equivalent to `.at(index)`.

## Evaluation rules

**Truthiness.** `null`, `false`, `0`, `""`, and `[]` are falsy; everything else is truthy. Where a boolean is required, as in a validation rule, nothing is converted: write the comparison explicitly.

**Identifier resolution order:** built-in functions, then `with` context properties, then the implicit source (in JjTL), then scope variables. An undefined identifier evaluates to `null`.

**Parentheses.** On a string, `length`, `size`, `isEmpty`, `isNotEmpty`, `toUpper`, `toLower`, `trim`, `trimStart` and `trimEnd` also work without parentheses. Every other method needs them: `name.isNotBlank()` returns a boolean, while `name.isNotBlank` reads as a missing property and returns `null`. When in doubt, write the parentheses.

**Error handling:**

| Situation | Behavior |
|-----------|----------|
| Undefined variable | `null`, with a warning |
| Property not found | `null`, with a warning and typo suggestions |
| Method not found | Error with suggestions |
| `.property` on `null` | Error (use `?.` or guard with `implies`) |
| `?.property` on `null` | `null` (silent) |
| Division by zero, type mismatch | `null` (silent) |

## Built-in method library

JjEL ships with more than one hundred built-in methods, organized in four groups. Autocompletion in the Console and in the editors shows signatures inline.

### Collection methods

| Group | Methods |
|-------|---------|
| Aggregation | `sum()`, `avg()`, `min()`, `max()`, `count()`, `count(fn)` |
| Access | `first`, `last`, `at(i)`, `indexOf(item)` |
| Info | `size`, `length`, `isEmpty`, `isNotEmpty`, `contains(item)` |
| Structure | `distinct()`, `distinctBy(fn)`, `sortBy(fn)`, `sortByDescending(fn)`, `reverse()`, `flatten()`, `flatMap(fn)`, `groupBy(fn)` |
| Slicing | `take(n)`, `skip(n)`, `takeWhile(fn)`, `skipWhile(fn)` |
| Boolean | `all(fn)`, `any(fn)`, `none(fn)` |
| Other | `join(separator)`, `filter(fn)`, `map(fn)` |

`contains`, `indexOf`, `distinct` and `groupBy` compare with `==`, so a model element is found and counted by identity.

```jjel title="JjEL"
(forall c in classes : c.name).distinct().size == classes.size
(forall c in classes : c.attributes.size).avg()
classes.sortBy(c => c.name).take(5)
```

The global function `range(n)` returns the list `[0, 1, ..., n-1]`, and `range(a, b)` the list `[a, ..., b-1]`.

### String methods

| Group | Methods |
|-------|---------|
| Case | `toUpper()`, `toLower()`, `capitalize()`, `uncapitalize()` |
| Naming | `camelCase()`, `pascalCase()`, `snakeCase()`, `kebabCase()` |
| Whitespace | `trim()`, `trimStart()`, `trimEnd()`, `padStart(n, ch)`, `padEnd(n, ch)` |
| Search | `contains(s)`, `startsWith(s)`, `endsWith(s)`, `indexOf(s)`, `lastIndexOf(s)`, `matches(regex)` |
| Transform | `replace(a, b)`, `replaceAll(a, b)`, `substring(i, j?)`, `slice(i, j?)`, `split(sep)`, `repeat(n)`, `reverse()` |
| Info | `length`, `isEmpty`, `isNotEmpty`, `isBlank()`, `isNotBlank()`, `charAt(i)` |
| Conversion | `toNumber()`, `toInt()`, `quote()`, `format(pattern)` |

```jjel title="JjEL"
p.name.isNotBlank()
p.name.matches("^[A-Z][a-zA-Z0-9]*$")   -- starts with a capital letter
```

### Number methods

| Group | Methods |
|-------|---------|
| Math | `abs()`, `round()`, `floor()`, `ceil()`, `trunc()`, `sign()`, `sqrt()`, `pow(e)`, `exp()`, `log()`, `log10()`, `log2()` |
| Trigonometry | `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()` |
| Format | `toFixed(d)`, `toPrecision(d)`, `toExponential(d)`, `toString()`, `toHex()`, `toBinary()`, `toOctal()` |
| Check | `isInteger()`, `isFinite()`, `isNaN()`, `isPositive()`, `isNegative()`, `isZero()` |
| Range | `clamp(min, max)`, `between(min, max)`, `mod(d)`, `div(d)` |

### Date methods

Dates are ISO 8601 strings. Constructors: `now()`, `today()`, `date(y, m, d)`, `datetime(y, m, d, h, min, s)`, `parseDate(str)`.

| Group | Methods |
|-------|---------|
| Accessors | `year()`, `month()`, `day()`, `hour()`, `minute()`, `second()`, `millisecond()`, `dayOfWeek()`, `dayOfYear()`, `weekOfYear()`, `quarter()` |
| Predicates | `isLeapYear()`, `daysInMonth()`, `isBefore(d)`, `isAfter(d)`, `isSameDay(d)` |
| Arithmetic | `addDays(n)`, `addMonths(n)`, `addYears(n)`, `addHours(n)`, `addMinutes(n)`, `addSeconds(n)` |
| Boundaries | `startOfDay()`, `endOfDay()`, `startOfMonth()`, `endOfMonth()`, `startOfYear()`, `endOfYear()` |
| Differences | `diffDays(d)`, `diffMonths(d)`, `diffYears(d)` |
| Format | `timestamp()`, `toISOString()`, `toDateString()`, `toTimeString()`, `format(pattern)` |

## Object and array literals

JjEL supports inline object construction for projections:

```
forall c in classes : {name: c.name, attrCount: c.attributes.size}
```

Array literals are also supported:

```
[1, 2, 3]
["a", "b", "c"]
```

## Literals

| Type | Syntax | Example |
|------|--------|---------|
| String | Double quotes | `"hello"` |
| Integer | Digits | `42` |
| Decimal | Digits with dot | `3.14` |
| Boolean | Keywords | `true`, `false` |
| Null | Keyword | `null` |

## JjEL in validation rules

A [validation rule](../../user-guide/validation) is a JjEL expression evaluated once for each instance of a class, with `self` bound to that instance. Everything on this page applies, with one extra requirement: the expression must return `true` or `false`. In practice that means:

- quantify with `all`, `any`, `none` or `exists`, not with `forall`, which returns a list;
- write `()` after methods such as `isNotBlank()`;
- guard references that may be unset with `implies` or `?.`.

The [Validation](../../user-guide/validation) page has a catalogue of rule patterns and explains how to read a rule that is not evaluable.

## Console usage

The Console's JjEL mode is the primary place to write and test expressions interactively (see [Console](../../user-guide/console) for modes and switching). The evaluation context follows the active artifact:

```jjel title="JjEL Console"
-- with the state machine metamodel active
> forall c in classes : c.name
-- State, NamedElement, Transition, Event

-- with the ER metamodel active
> forall c in classes : c.name
-- NamedElement, Entity, Attribute, Relationship
```

:::tip[Testing expressions]
Use the Console to prototype JjEL expressions before using them in validation rules, JjTL guards or JjScript. To try the body of a rule, replace `self` with the name of an instance: `Person.ownedAttributes.any(a => a.isKey)` shows what the rule on `Entity` answers for `Person`.
:::
