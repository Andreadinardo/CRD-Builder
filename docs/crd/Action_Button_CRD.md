---
id: action-button
name: Action Button
version: 0.1.6
format: 2
lifecycle: active
tier: core
composition: composite
category: actions
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/branch/TvF6Lsf3yQodO5Kulvmrbv/Core-Components?node-id=35056-5673
docs_site:
related_crds:
  dependency: []
  precedent: [button]
last_updated: 2026-12-23
---

# CRD: Action Button

---

# 1 · Requirements

## Purpose

Lets someone trigger an action with an icon alone, where a label would be redundant or there is
no room for one.

## Scope

**In scope:**

* Two shapes, seven styles and four sizes

**Out of scope:**

* An action that needs explaining in words: Button
* Moving to another location: Link
* Switching a setting on or off: Toggle
* Showing status or a count: Tag
* Laying out several action buttons together, and the focus order between them: no component owns this yet

## Anatomy

* **Container**: the surface holding the icon
* **Icon**: the glyph naming the action
* **Focus ring**: the indicator drawn outside the container
* **Spinner**: the moving indicator

## Functional requirements

* F1: An action button has exactly one shape: regular or pill.
* F2: An action button has exactly one style: primary, secondary, tertiary, danger, danger-subtle, outline or outline-inverted.
* F3: An action button has exactly one size: small, medium, large or extra-large.
* F4: Every action button has an icon.
* F5: An action button has no label.
* F6: The container is square.
* F7: The container keeps its size when the icon is swapped.
* F8: The consumer can hide the focus ring when a parent provides a replacement focus indicator.
* F9: Every style is available in both shapes, at every size and in every state.
* F10: Shape changes the corners of the container and the focus ring, and nothing else.

## States

* S1: Default
* S2: Hover
* S3: Focus-visible
* S4: Active (pressed)
* S5: Disabled
* S6: Waiting
* S7: An action button is in exactly one state at a time.
* S8: A disabled action button does not respond to pointer or keyboard input.
* S9: The focus ring is shown in the focus-visible state only.
* S10: The spinner is shown in the waiting state only.
* S11: Whether the container is filled at rest, or only from hover onwards, follows the style and not the shape.

## Behaviour

* B1: Activating an action button triggers its action.
* B2: An action button in the waiting state ignores pointer and keyboard activation.
* B3: An action button keeps focus when it enters the waiting state.
* B4: The container keeps its size when it enters the waiting state.
* B5: The spinner replaces the icon while the action button is waiting.

## Content

## Accessibility

* A1: The consumer sets an action button's accessible name. The component provides no default.
* A2: An action button in the waiting state exposes itself as busy.
* A3: An action button's accessible name does not change while it is waiting.
* A4: The icon is decorative and hidden from assistive technology, because the accessible name carries the meaning (A1).
* A5: The spinner and the focus ring are hidden from assistive technology.

## Integration

**Composition rules:**

* I1: The spinner is the design system's spinner component, not a local copy.

**Children:** the spinner; icons from Ohmnicons.

**Used in:** Amount Picker, as its decrement, increment and remove buttons.

## Ruled out

* A separate component or Figma set per shape or style: shape changes only the corners (F10), and split sets let their styles and sizes drift apart.
* A surface axis separating a filled treatment from a bare one: the styles already carry that difference, so an axis would duplicate them.
* A quiet counterpart for every style: the list would double, and every component after this one would inherit a vocabulary where half the entries are variations of the other half.
* A label: an action button with a label is a Button.
* An unvalidated state: MMDS has no agreed meaning for it, so it was dropped rather than defined. Carried from the Button CRD.
* Leaving focus to the consumer: a standalone action button would then have no focus indicator at all.
* Deriving the accessible name from the icon: icon names describe shapes, not actions, so a screen reader would announce the glyph instead of what happens.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| icon | instance swap | Plus | Ohmnicons components | F4, F7 |
| loadingIcon | instance swap | Spinner | Spinner component | B5 |
| Show focus ring | boolean | true | | F8 |
| shape | variant | regular | regular, pill | F1, F10 |
| style | variant | primary | primary, secondary, tertiary, danger, danger-subtle, outline, outline-inverted | F2 |
| size | variant | extra-large | extra-large, large, medium, small | F3 |
| state | variant | default | default, hover, focus-visible, active, disabled, waiting | S1–S6, S9, S10 |

## Design decisions

* 2026-12-23: One Figma set holds every shape, style, state and size (F9). This reverses the split into nine sets, which rested on a variant cap that does not apply: Button already holds 252 variants in one set.
* 2026-12-23: Where the two source sets disagreed, both shapes follow Button's treatment of that style (F10), so tertiary and outline-inverted read the same across the two components.
* 2026-12-23: Both shapes use the regular shape's icon sizes (F10). The pill's larger icons at two sizes were dropped.
* 2026-12-23: Danger-subtle keeps its resting surface while waiting, as every other style does. Its source set showed a faded fill instead.
* 2026-12-23: Disabled action buttons bind the shared disabled background token, as Button does. They previously carried a pattern fill, which no token can describe.
* 2026-12-21: The merged set uses Icon Button's four-step size ladder and defaults to its largest size (F3), preserving both source sets' default dimensions and avoiding different dimensions sharing a name.
* 2026-12-21: Both destructive treatments remain available (F2), preserving the filled and quiet use cases in the source sets.
* 2026-12-21: Both source sets include the waiting state (S6), so the merged component keeps it.
* 2026-12-21: The regular focus ring binds `alias/radius/button/focus-ring`, the token the regular Button's ring uses, so the two rings change together; the pill ring binds `core/border/radius/circle`, as the pill Button's does.
* 2026-12-21: The parent can provide a replacement focus indicator (F8): Amount Picker clips a ring drawn outside the focused segment.
* 2026-12-17: The two sets become one component whose shapes differ only in corner radius, as the regular and pill shapes of the button already do. The designer gave this as the reason for merging them.
* 2026-12-17: Mapping has visual consequences the design has to absorb: the quiet leading style's hover becomes a pale wash instead of a solid fill, and the quiet inverted style gains its outline at rest.
* 2026-12-17: The merged component has no axis for a filled or bare treatment. Both sets already vary that by style: the one with no fill at rest and a fill from hover onwards exists in each of them under a different style name.
* 2026-12-17: The merged component keeps the name Action Button, so the statements in the Amount Picker CRD that name it stay correct.
* 2026-12-17: A focus-visible state is added (S3, S9). Neither set had one, and the only consumer worked around it by drawing its own ring.
* 2026-12-17: The loading part is called the spinner across the button family, matching the component it instances and the Button CRD.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* An action whose icon is unmistakable and whose space is tight: a toolbar, a table row, a stepper
* The same action repeated beside every item in a list

**When not to use:**

* The action needs explaining. Use Button, which has a label.
* The control moves someone to another location. Use Link.

**Patterns:**

* Use the regular shape alongside other square-cornered controls, and the pill shape where the action sits on its own or among rounded content.
* Pick the style, not the shape, to decide how much the action should stand out.

**Content:**

* Name the action, not the glyph: "Add item", not "Plus".
* Keep the name consistent wherever the same icon does the same job.

## Gotchas

* The container is square and does not grow with its icon (F7), so a glyph wider than the icon size will not fit.
* There is no label to fall back on. A button without an accessible name is silent to a screen reader (A1).
