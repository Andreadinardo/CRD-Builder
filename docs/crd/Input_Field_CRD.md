---
id: input-field
name: Input Field
version: 0.1.1
format: 2
lifecycle: requested
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-09
---

# CRD: Input Field

---

# 1 · Requirements

## Purpose

Lets a user type a value: one line of text, multi-line text, a password or a number. One
component covers all four types, with the same label, help text and error text.

## Scope

**In scope:**

- Types: text (single-line, including email, URL and phone), multi-line, password, number
- Label, help text, error text, character counter, prefix and suffix text, leading icon,
  trailing action
- Read-only and disabled fields

**Out of scope:**

- Searching content: Search
- Picking from a known list: Select or Combobox
- Entering a date: Date picker
- Error summaries, submit-time validation and spacing between fields: Form

## Anatomy

- **Label**: names the value. Always visible, above the container
- **Optional marker**: follows the label on optional fields
- **Container**: the bordered box the user types into
- **Leading icon** (optional): icon at the start of the container
- **Prefix text** (optional): fixed text before the value, such as a currency symbol
- **Value**: the text the user typed
- **Placeholder** (optional): example text shown while the value is empty
- **Suffix text** (optional): fixed text after the value, such as a unit
- **Trailing action** (optional): clear button or password show/hide toggle, at the end of the
  container
- **Resize handle** (multi-line only): lets the user change the container's height
- **Help text** (optional): persistent hint below the container
- **Error text** (optional): message below the container, shown in the error state
- **Character counter** (optional): count of characters against a limit, below the container
- **Focus ring**: outline around the container while the field has focus

## Functional requirements

* F1: The label is always visible; the placeholder never replaces it.
* F2: The optional marker appears on optional fields only; required fields carry no marker.
* F3: Prefix text and suffix text are not part of the value: they are not submitted or copied with it.
* F4: The placeholder is hidden whenever the value is not empty.
* F5: The trailing action on a text or multi-line field is a clear button, shown only while the value is not empty.
* F6: The trailing action on a password field is a show/hide toggle that switches the value between masked and plain text.
* F7: The number type has no steppers; it brings up a numeric keyboard.
* F8: A field has one trailing action at most.
* F9: With a character limit set, the user can type and paste past the limit; the value is never truncated.
* F10: A value over the character limit puts the field in the error state.
* F11: The multi-line type shows a fixed number of rows and a resize handle.
* F12: The resize handle resizes the multi-line container both vertically and horizontally.
* F13: Size has two options, md and sm.
* F14: Width has two options: fluid fills its container; fixed sets a width that hints at the expected length.
* F15: A read-only field's value can be selected and copied but not edited.
* F16: A read-only field's value is submitted with the form.
* F17: Read-only and disabled fields show no trailing action, placeholder or character counter.
* F18: A disabled field's value is not submitted with the form.
* F19: Long values scroll inside the container on single-line types and never spill out of it.
* F20: Read-only and disabled fields never show the error or success state.
* F21: Read-only and disabled fields may show help text.

## States

* S1: Rest: empty, not focused.
* S2: Hover: the pointer is over the container.
* S3: Focus: the field has keyboard or pointer focus.
* S4: Filled: the value is not empty.
* S5: Error: the error text is shown above the help text; the help text stays visible.
* S6: Focus + error: the error styling stays visible while the field has focus.
* S7: Success: shown only when a field leaves the error state, or when a value passes a check the consumer runs, such as a coupon code.
* S8: Read-only: the value is visible but can't be edited.
* S9: Read-only + focus: a read-only field with focus.
* S10: Disabled: the field can't be focused or edited.
* S11: Read-only and disabled exclude each other.
* S12: Read-only and disabled fields show no hover feedback.

## Behaviour

* B1: The error state appears when the field loses focus with an invalid value.
* B2: The error state clears as soon as the value becomes valid while the user types, without waiting for the field to lose focus.
* B3: Activating the clear button empties the value and returns focus to the field.
* B4: A read-only field is reachable with Tab.
* B5: A disabled field is skipped by Tab.

## Content

* C1: The optional marker reads "optional".
* C2: The clear button's accessible name is "Clear".
* C3: The show/hide toggle's accessible name is "Show password" while the value is masked and "Hide password" while it is plain.
* C4: The character counter shows the current count and the limit, such as "12/100".
* C5: The character counter's announcement reads "{n} of {limit} characters" under the limit and "{n} characters too many" over it.

## Accessibility

* A1: The leading icon is decorative and hidden from assistive technology.
* A2: Prefix text and suffix text are linked to the field as its description, so they are announced with the label.
* A3: The character counter is linked to the field as its description, so it is read on focus.
* A4: The character counter's announcement is polite and made only after typing pauses.
* A5: The character counter announces only once the count reaches 85% of the limit or more.

## Integration

**Composition rules:**

**Children:**

**Used in:** Form, data table filters (sm size).

## Ruled out

- Floating label: shrinks the label, needs motion handling and blocks placeholders before focus.
- Bare input with a separate Field wrapper: two components to maintain, and consumers can forget the label.
- Visual style axis (outlined or filled): one style keeps forms consistent; no evidenced need for a second.
- Auto-growing multi-line field: replaced by a resize handle so the user controls the height.
- Read-only as a variant: it's an application state like disabled; splitting them across two axes would confuse Figma and code.
- Marking required fields: most fields are required, so marking the optional ones is less noise and needs no legend.
- Success on every valid field: it adds noise to long forms and can read as "submitted".
- Validating on every keystroke: it shows errors while the user is still typing.
- Hard limit on characters: pasted text would be cut off without warning.
- Announcing the character counter on every change: it interrupts typing.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Does the current Icon button fit the trailing action, or does the trailing action stay bespoke? | Designer | Before design of the trailing action starts | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-09: One component covers text, multi-line, password and number types: fewer things to maintain.
* 2026-12-09: Label above the container; Input field owns the label, help text and error text, so the links between them are built in.
* 2026-12-09: The multi-line type has fixed rows and a resize handle (F11): user control over height.
* 2026-12-09: sm size exists for dense views such as data table filters (F13).
* 2026-12-09: Disabled stays in the contract with native behaviour (S10, B5), discouraged in section 4: without it, teams build their own disabled states.
* 2026-12-09: F7 closed: the number type has no steppers.
* 2026-12-09: F12 closed: the resize handle works in both directions.
* 2026-12-09: A5 closed: the counter starts announcing at 85% of the limit.
* 2026-12-09: Error text sits above the help text instead of replacing it (S5): format hints stay visible while the user fixes the value.
* 2026-12-09: Read-only and disabled are states, not variants: both are application states, and they exclude each other (S11).

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** whenever the user types a value: a single line, a longer free-text answer, a
password, or a number with no fixed set of options.

**When not to use:**

- The value can't be changed: show it read-only, not disabled.
- The field doesn't apply yet: hide it until it does, rather than disabling it. Use disabled only
  when the field will become available on the same screen.

**Patterns:**

- Use the sm size only in data table filters and other dense views; md everywhere else.
- Use read-only for a value the user may need to see or copy, such as an order number or a
  verified email. Use help text to say how to change it, if they can.
- A disabled field can't be focused, so its help text is the only place to explain why it's
  unavailable.

**Content:**

- The label names the value in a few words, with no colon.
- Help text explains format or purpose before the user types.
- Error text says what's wrong and how to fix it, such as "Enter a postcode like 10115", never just
  "Invalid".
- The placeholder only gives an example. Never put instructions there that the user must
  remember.

## Gotchas

---
