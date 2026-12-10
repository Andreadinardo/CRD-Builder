---
id: chip
name: Chip
version: 0.1.0
format: 2
lifecycle: requested
tier: core
composition: basic
category: actions
status:
  requirements: complete
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-10
---

# CRD: Chip

---

# 1 · Requirements

## Purpose

A compact, single-line control that lets people trigger a contextual action, filter content, show values they've entered, or pick a suggested input.

## Scope

**In scope:**

* Four types: assist, filter, input, suggestion
* Two styles: flat and elevated
* Two sizes: small and medium

**Out of scope:**

* Laying out several chips, single or multi-select across them, and focus after one is removed: Chip group (planned)
* The menu a dropdown filter chip opens: Menu

## Anatomy

* **Container**: the box that holds every other part, with an outline (flat) or a shadow (elevated)
* **Label**: the text
* **Leading icon** (optional)
* **Leading image** (optional): a plain image, such as a person's photo
* **Selected icon** (optional): a check mark shown when a filter chip is selected
* **Remove icon** (optional): removes an input chip
* **Trailing dropdown icon** (optional): shows that a filter chip opens a menu

## Functional requirements

* F1: A chip has exactly one type: assist, filter, input or suggestion.
* F2: A chip has exactly one style: flat or elevated.
* F3: A chip has exactly one size: small or medium.
* F4: Every chip has a label.
* F5: A chip shows a leading icon OR a leading image, never both.
* F6: Only input chips can have a leading image.
* F7: Only filter chips can have a selected icon, and only while selected.
* F8: On a selected filter chip, the selected icon replaces the leading icon.
* F9: Only input chips can have a remove icon.
* F10: Only filter chips can have a trailing dropdown icon.
* F11: Every icon in the chip renders at the icon system's small size, at both chip sizes.
* F12: The label stays on one line and truncates with an ellipsis at the container's maximum width.

## States

* S1: Default
* S2: Hover
* S3: Focus
* S4: Pressed
* S5: Disabled
* S6: Selected, on filter chips only
* S7: Selected combines with hover, focus, pressed and disabled.
* S8: A disabled chip, including its remove icon, does not respond to pointer or keyboard input.

## Behaviour

* B1: Activating a filter chip without a trailing dropdown icon toggles selected.
* B2: Activating a filter chip with a trailing dropdown icon opens its menu and does not toggle selected.
* B3: Activating an assist or suggestion chip triggers its action. Neither type has a selected state.
* B4: Activating the remove icon, or pressing Backspace or Delete while it has focus, triggers the chip's remove action.
* B5: On selection, the selected icon grows in and the container widens smoothly.
* B6: On deselection, the selected icon shrinks out and the container narrows smoothly.
* B7: Under reduced motion, selection and deselection jump straight to the end state.

## Content

* C1: The remove icon's accessible name defaults to a translatable string that combines "Remove" with the label.
* C2: The consumer can override the remove icon's accessible name.

## Accessibility

* A1: Assist and suggestion chips expose `role="button"`.
* A2: A filter chip without a trailing dropdown icon exposes `aria-pressed`, set to its selected state.
* A3: A filter chip with a trailing dropdown icon sets `aria-haspopup` and `aria-expanded`, and no `aria-pressed`.
* A4: On an input chip, the container is not focusable. The remove icon is the chip's only focus stop and exposes `role="button"`.
* A5: The leading icon, leading image, selected icon and trailing dropdown icon are hidden from assistive technology.
* A6: When the label truncates, the accessible name still carries the full label.

## Integration

**Composition rules:** none. The chip renders no other design system components.

**Children:** none.

**Used in:** Chip group (planned).

## Ruled out

* Separate components per chip type: the four types share one anatomy, and separate sets would duplicate tokens.
* Dragged state: no evidenced need to reorder chips.
* An off-scale icon size to match Material 3: the icon system's sizes are enough.
* The large icon size on medium chips: it leaves too little vertical padding.
* Wrapping labels: wrapping breaks the uniform chip height in a row.
* `role="checkbox"` on filter chips: a toggle button matches the chip's pressable shape.
* Leading image as a design system Avatar: it would make the chip composite for one type.
* Focus after removal owned by the chip: it depends on sibling chips, which an atom can't see.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Focus after an input chip is removed: next chip, else previous chip, else the associated input field. Write this into the Chip group CRD. | Chip group CRD | Before Chip group is designed | deferred: belongs to Chip group |
| Which tier the chip's new tokens go in: a `chip` Component set or Semantic | Designer | Before the chip is designed in Figma | open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-10: All four Material 3 types in one component, because they share one anatomy. The designer chose this over a filter-only first scope.
* 2026-12-10: Style and size axes, because chips sit on busy surfaces (elevated) and in dense layouts (small). The designer chose this over a single style and size.
* 2026-12-10: Pressed state (S4) kept: it's the only feedback for a tap on touch screens, where there's no hover.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Assist: a secondary action tied to nearby content
* Filter: narrowing a set of results by one or more attributes
* Input: showing separate values someone entered or picked, such as recipients or tags
* Suggestion: offering likely next inputs, such as suggested replies

**When not to use:**

* The main action on a page: use Button
* Moving to another page: use Link
* A single on/off setting: use Switch
* Read-only status or a count: use Badge
* Choosing one of several exclusive options in a form: use Radio

**Patterns:**

* Use the elevated style only on images or busy surfaces.
* Use the small size in dense layouts, such as tables and toolbars.

**Content:**

* Keep labels short: a noun or a short phrase, with no ending punctuation.
* Use the same verb form across chips in one set.

## Gotchas

---
