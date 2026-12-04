---
name: describe-code
description: Write or repair the descriptions that reference documentation is generated from - docstrings, parameter and field descriptions, route summaries, tool descriptions and TSDoc comments. Use when adding or changing a public function, class, data model, route, tool or component, and when a lint or reference check reports a missing or wrong description.
argument-hint: [the files or symbols to describe, or leave empty to use the current diff]
---

Describe this code so its reference documentation can be generated from it: $ARGUMENTS

Follow these steps in order. Change descriptions and type annotations only. Do not change behaviour.

## 1. Read the project profile and the standards

Open the project's `CLAUDE.md` and find the **Reference** line in the **Project profile** section. You need the standards page, the lint command and the type-check command. Read the standards page. Where it differs from this skill, the standards page wins.

If the Reference line is missing, say so and stop.

## 2. Find the public surface that changed

List every changed thing that reference documentation is generated from. With no arguments, use the uncommitted changes and the commits on this branch that are not on the default branch.

In Python:

- public modules, classes, functions and methods: no leading underscore, in the packages the standards name
- data models, and every field on them
- routes: the route function, its parameters, its request and response models
- tools exposed to other programs or agents, and their parameters
- settings fields

In TypeScript:

- every exported function, class, type, interface, enum and constant
- every exported component, and every property on its props type
- every exported hook, its parameters and its return value

## 3. Describe each one

Where each description goes, so the generators find it:

| Thing | Python | TypeScript |
| --- | --- | --- |
| Function or method | Docstring in the style the standards name: a one-line summary, then arguments, return value and raised errors | TSDoc comment: summary, `@param`, `@returns`, `@throws` |
| Class or type | Docstring on the class | TSDoc comment on the declaration |
| Field or property | A description on the field itself, in the form the standards name | TSDoc comment on the property |
| Route | A summary, a description, tags, a declared response model, and a description on every parameter | Not applicable |
| Tool | The first docstring line is the tool's description. Every parameter is described | Not applicable |
| Component | Not applicable | TSDoc on the component and on each property of its props type |

## 4. Write descriptions that carry information

- Say what the thing is for and what a caller must know. Never restate the name or the type.
- First line: one sentence, at most about 80 characters, readable on its own.
- State units, ranges, defaults, side effects and what happens when a value is missing.
- Name each error a caller can receive, and when.
- Add an example where the input or output shape is not obvious.
- Write for someone who cannot see the implementation.

## 5. Put rules in types before words

A rule the code can enforce belongs in the type, not only in the description: a bounded number, a pattern, a fixed set of values, a required field. Enforced rules appear in the generated schema; rules written only in prose do not.

If a description states a rule that the code does not enforce, do not add the enforcement here. List it in your report as a behaviour change for the user to decide.

## 6. Check

Run the lint command and the type-check command from the profile. If the profile's Docs line gives a generate command, run it and read the generated reference for the things you described. Fix every failure your descriptions cause.

## 7. Report

- What you described, by file
- Rules stated in descriptions that the code does not enforce
- Anything public that you could not describe because its behaviour is unclear, with the question that would settle it

## Done when

- Every changed public thing carries a description in the place its generator reads
- No description only restates a name or a type
- The lint and type-check commands pass
- No behaviour was changed
