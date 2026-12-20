---
id: checkbox
name: Checkbox
version: 0.1.2
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/Core-Components?node-id=33714-56
docs_site:
related_crds:
  dependency: []
  precedent: [tabs]
last_updated: 2026-12-20
---

# CRD: Checkbox

---

# 1 · Requirements

## Purpose

Lets a user turn one option on or off: a choice submitted with a form, such as accepting terms,
or the selection of an item, such as a table row. Used alone or repeated for each option in a list.

## Scope

**In scope:**

* Checked, unchecked and indeterminate values
* Label, description and error text
* Read-only and disabled checkboxes
* A visually hidden label, for row selection in tables

**Out of scope:**

* A setting that applies immediately: Toggle
* A legend over several checkboxes, group help text and group errors: Checkbox group
* An option shown as a selectable card: SelectorCard

## Anatomy

* **Box**: the square that shows the value
* **Check mark**: inside the box when checked
* **Indeterminate mark**: the dash inside the box when indeterminate
* **Focus ring**: the indicator drawn outside the box
* **Label**: names the option, beside the box; can be visually hidden
* **Error text** (optional): below the label, in the error state
* **Description** (optional): supporting text below the label and any error text

## Functional requirements

* F1: A checkbox has exactly one value: unchecked, checked or indeterminate.
* F2: Activating an unchecked checkbox checks it.
* F3: Activating a checked checkbox unchecks it.
* F4: Activating an indeterminate checkbox checks it.
* F5: Only the consumer sets the indeterminate value; user activation never produces it.
* F6: The check mark shows only when the checkbox is checked.
* F7: The indeterminate mark shows only when the checkbox is indeterminate.
* [review] F8: The label is visually hidden only where the surrounding context names the option, such as a table row or its select-all header.
* F9: A checkbox with a visually hidden label keeps its label text, which assistive technology announces as its name.
* [open] F10: The description shows only with a visible label.
* F11: The label and description wrap onto as many lines as they need and never truncate.
* F12: The box aligns with the first line of the label.
* F13: The description can contain links.
* F14: The label contains no links.
* F15: Activating a link in the description follows it without changing the value.
* F16: A checkbox has one size.
* F17: A checkbox shows no required or optional marker.
* F18: A read-only checkbox's value can't be changed by pointer or keyboard.
* F19: A read-only checkbox's value is submitted with the form.
* F20: A disabled checkbox's value can't be changed by pointer or keyboard.
* F21: A disabled checkbox's value is not submitted with the form.
* F22: A checkbox in the error state shows error text, unless a Checkbox group shows the message for it.

## States

* S1: Default
* S2: Hover: the pointer is over the box or the label.
* S3: Focus-visible: the checkbox has keyboard focus.
* S4: Error
* S5: Read-only
* S6: Disabled
* S7: The focus ring shows in the focus-visible state only.
* S8: Focus-visible combines with every value and with error, read-only and disabled.
* S9: Read-only and disabled exclude each other.
* [open] S10: Error doesn't combine with read-only or disabled.
* S11: Hover shows on default and error checkboxes.
* S12: Read-only and disabled checkboxes show no hover.
* [review] S13: The disabled checkbox looks disabled in the same way as a disabled Button.

## Behaviour

* B1: Clicking the box or the label toggles the value.
* B2: Clicking the description or error text doesn't toggle the value.
* B3: The checkbox shows the error state only when the consumer sets it.
* B4: A read-only checkbox is reachable with Tab.
* B5: A disabled checkbox is reachable with Tab.
* B6: Hover and focus-visible changes fade in and out; the marks and the error state change instantly.
* B7: Under reduced motion, hover and focus-visible changes are instant.

## Content

## Accessibility

* A1: The indeterminate value is exposed as mixed.
* A2: The description is not part of the accessible name.
* A3: Error text is linked as the checkbox's description and is announced before the description.
* A4: A read-only checkbox is exposed as read-only, not as disabled.
* A5: A disabled checkbox is exposed as disabled while staying focusable, so its label and description are announced.
* A6: The check mark, the indeterminate mark and the focus ring are hidden from assistive technology.
* A7: The checkbox doesn't announce error text when it appears; the consumer's form owns that announcement.

## Integration

**Composition rules:**

**Children:** the check mark (`icon / Check`) and indeterminate mark (`icon / Minus`), from
Ohmnicons.

**Used in:** Checkbox group (planned), data table row selection and select-all, forms, filters
with an apply action.

## Ruled out

* A pressed state: the value changes on click, so the change is the feedback.
* An optional bold title above the label: no benchmarked system has one, and it blurred what is announced as the name.
* A description on every checkbox: forces filler text on simple options such as "Remember me".
* Separate components with and without a label: two to maintain, and they drift apart.
* Reaching indeterminate by clicking: "mixed" means nothing on a single item.
* Indeterminate going to unchecked when activated: contradicts native behaviour and the WAI-ARIA Authoring Practices.
* A second size: no evidenced need; the label already widens the target.
* Truncating the label or description: it could hide what the user is agreeing to.
* Links in the label: a click would be ambiguous between toggling and following.
* The description and error text as part of the click target: selecting text or following a link would toggle the value.
* A required or optional marker: almost every checkbox is optional, and a required one says so in its label.
* Native disabled, skipped by Tab: keyboard and screen reader users couldn't find out why an option is off.
* An animated check mark: value changes should feel immediate.
* A waiting state: the value changes on the page straight away, so there is nothing to wait for.
* Error text replacing the description: the user loses the context that may explain the fix.
* Hover on read-only: hover suggests the value can be changed.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Does Checkbox group show the message for its checkboxes' errors (F22), or does each checkbox show its own error text? | Checkbox group CRD | Before Checkbox group is designed | open |
| When is the ERP Components checkbox deprecated in favour of this one? | ERP Components library owner | When Checkbox ships | open |

## Notes

Used in both the customer-facing marketplace and back-office and enterprise tools.

Button is the closest precedent: read it before changing states, focus or disabled behaviour.

Native HTML has no read-only checkbox, so F18 is code-only; Figma can only show read-only as a
state.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | unchecked | unchecked, checked, indeterminate | The value (F1) |
| state | Variant | default | default, hover, error, error-hover, read-only, disabled | Error-hover is hover on an error checkbox (S11) |
| focus-visible | Variant | false | false, true | Shows the focus ring (S7) |
| label | Text | Checkbox label | — | The label |
| description | Text | Supporting description | — | The description |
| errorText | Text | Error message | — | The error text, in error and error-hover only |
| hasLabel | Boolean | true | — | Off hides the label visually (F8), and the description and error text with it (F10) |
| hasDescription | Boolean | false | — | Shows the description |
| hasErrorText | Boolean | true | — | Turn off when a Checkbox group shows the message (F22) |

## Design decisions

* 2026-12-17: Checkbox is one option; Checkbox group owns the legend, group help text and group errors, so each component does one job.
* 2026-12-17: Checkbox for choices that take effect on submit, Toggle for settings that apply immediately: the rule every benchmarked system uses.
* 2026-12-17: The text parts are the label, which is the accessible name, and an optional description (A2), matching Polaris, Gestalt, Primer, Paste and GOV.UK.
* 2026-12-17: Focus is a keyboard-only ring outside the box (S7), like Button's: a border change on a box this small isn't visible enough.
* 2026-12-17: Checkbox owns error text (F22), because a lone required checkbox has nowhere else to say what's wrong.
* 2026-12-17: Error text sits above the description, which stays visible, so hints stay readable while the user fixes the error.
* 2026-12-17: Indeterminate is set by the consumer and activates to checked (F4, F5): native behaviour and the WAI-ARIA Authoring Practices.
* 2026-12-17: "Indeterminate" replaces Figma's "Intermediate": it's the term HTML and ARIA use.
* 2026-12-17: Read-only stays focusable and its value is submitted (F19, B4, A4), so a value the user can't change can still be reached and read.
* 2026-12-17: Disabled checkboxes stay focusable (B5, A5), for long back-office lists where users need to learn why an option is off.
* 2026-12-17: Error checkboxes show hover (S11), because they can still be clicked.
* 2026-12-18: The disabled look follows Button's (S13), so it is decided once for both.
* 2026-12-18: State names follow Button's (default, hover, focus-visible, error, read-only, disabled), so the two components share one vocabulary.
* 2026-12-18: The consumer decides when to show the error (B3), because a checkbox can't tell when its form is submitted.
* 2026-12-18: This Checkbox replaces the ERP Components checkbox, so the marketplace and back office use one component.
* 2026-12-18: Variants are value × state × focus-visible; focus-visible is its own axis because it combines with every value and state (S8).
* 2026-12-18: Error-hover is a state of its own, because error checkboxes show hover (S11) and need their own look for it.
* 2026-12-18: The label uses the regular weight, so a list of options doesn't read as a list of headings.
* 2026-12-18: Hover, error-hover and read-only reuse existing interaction colours, so Checkbox adds no tokens.
* 2026-12-18: Error-hover darkens instead of lightening like other hovers, because the lighter danger hover fails non-text contrast.
* 2026-12-18: The unchecked read-only box uses the darker muted grey, not the disabled border, because read-only is still operable and must stay visible.
* 2026-12-18: The focus ring matches Button's width and follows the box's corners at its offset.
* 2026-12-18: Disabled checkboxes show the focus ring, because they are focusable (B5, S8).
* 2026-12-18: The description is off by default, so simple options carry no filler text.
* 2026-12-18: The error outline meets non-text contrast with the current error colour, so that question is closed.
* 2026-12-18: The disabled box drops the striped fill for Button's new flat disabled fill (S13), which also removes its primitive binding.
* 2026-12-18: The disabled box keeps its border, unlike disabled Button, because the flat fill alone barely shows against the page.
* 2026-12-18: On/off properties use the has… form, matching MMDS naming; the focus-visible axis keeps Button's spelling.
* 2026-12-18: The focus ring keeps Button's width rather than the thinner semantic focus border, because a thin ring around a small box is hard to see.
* 2026-12-18: The box's corner radius has its own token, grouped with the box's border-width tokens, so the box's border settings sit together.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Choosing any number of options from a list, including none
* A single yes-or-no choice that takes effect on submit, such as accepting terms or "Remember me"
* Selecting rows in a data table

**When not to use:**

* For a setting that applies as soon as it changes: use Toggle.
* For an option that needs a card with more content: use SelectorCard.

**Patterns:**

* Wrap a list of options under one question in Checkbox group.
* Show the error after a submit attempt, not when focus leaves the checkbox: tabbing past an unchecked box isn't a mistake. Clear it as soon as the value changes (B3).
* Use read-only for a value the user should see but can't change, such as on a review or summary screen.
* Use disabled for an option the user can't choose right now, such as a feature not in their plan, and say why in the description. It stays focusable, so everyone can read the reason (B5).
* Hide the label only for row selection in data tables, and keep its text, such as "Select all orders" (F8, F9).
* Use indeterminate only on a parent checkbox whose children are partly checked.

**Content:**

* The label names the option in a few words.
* The description adds to the label in one short line and never repeats it.
* A required checkbox says so in its label, such as "I accept the terms".
* Error text says how to fix the problem.
* Put links in the description, never the label (F13, F14).

## Gotchas

* The focus ring draws outside the box, so a container that clips its content, such as a table cell, hides it. Leave room around the box (S7).
* A disabled checkbox's value isn't submitted, even though it can be focused (F21, B5).

---
