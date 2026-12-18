---
id: checkbox
name: Checkbox
version: 0.1.0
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
figma: https://www.figma.com/design/fJvhHr0roY3WWjJkcSTWgh/Checkbox-CRD?node-id=33714-22783
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-18
---

# CRD: Checkbox

---

# 1 · Requirements

## Purpose

Lets a user turn one option on or off, for a choice that takes effect when they submit. Used
alone, such as accepting terms, or repeated for each option in a list or each row of a table.

## Scope

**In scope:**

* Checked, unchecked and indeterminate values
* Label, description and error text
* Read-only and disabled checkboxes
* A visually hidden label, for row selection in tables

**Out of scope:**

* A setting that applies immediately: Toggle
* A legend over several checkboxes, group help text and group errors: Checkbox group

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
* F2: Activating an unchecked checkbox checks it; activating a checked checkbox unchecks it.
* F3: Activating an indeterminate checkbox checks it.
* F4: Only the consumer sets the indeterminate value; user activation never produces it.
* F5: The check mark shows only when checked, and the indeterminate mark only when indeterminate.
* F6: Every checkbox has an accessible name.
* [review] F7: The label is visually hidden only where the surrounding context names the option, such as a table row or its select-all header; the consumer then supplies the accessible name.
* [open] F8: The description shows only with a visible label.
* F9: The label and description wrap onto as many lines as they need and never truncate.
* F10: The box aligns with the first line of the label.
* F11: The description can contain links; the label cannot.
* F12: Activating a link in the description follows it without changing the value.
* F13: A checkbox has one size.
* F14: A checkbox shows no required or optional marker.
* F15: A read-only checkbox's value can't be changed by pointer or keyboard.
* F16: A read-only checkbox's value is submitted with the form.
* F17: A disabled checkbox's value can't be changed by pointer or keyboard.
* F18: A disabled checkbox's value is not submitted with the form.
* F19: Error text is optional: in the error state without it, only the box shows the error.

## States

* S1: Default
* S2: Hover: the pointer is over the box or the label.
* S3: Focus-visible: the checkbox has keyboard focus.
* S4: Error
* S5: Read-only
* S6: Disabled
* S7: The focus ring shows in the focus-visible state only, never on pointer focus.
* S8: Focus-visible combines with every value and with error, read-only and disabled.
* S9: Read-only and disabled exclude each other.
* [open] S10: Error doesn't combine with read-only or disabled.
* S11: Hover shows on default and error checkboxes; read-only and disabled checkboxes show no hover.
* [review] S12: The disabled checkbox looks disabled in the same way as a disabled Button.

## Behaviour

* B1: Clicking the box or the label toggles the value; clicking the description or error text doesn't.
* B2: The error state appears only after a submit attempt.
* B3: The error state clears as soon as the value changes.
* B4: A read-only checkbox is reachable with Tab.
* B5: A disabled checkbox is reachable with Tab.
* B6: Hover and focus-visible changes fade in and out; the marks and the error state change instantly.
* B7: Under reduced motion, hover and focus-visible changes are instant.

## Content

## Accessibility

* A1: The indeterminate value is exposed as mixed.
* A2: The description is not part of the accessible name; it is linked as the checkbox's description.
* A3: Error text is linked as the checkbox's description and is announced before the description.
* A4: A read-only checkbox is exposed as read-only, not as disabled.
* A5: A disabled checkbox is exposed as disabled while staying focusable, so its label and description are announced.
* A6: The check mark, the indeterminate mark and the focus ring are hidden from assistive technology.

## Integration

**Composition rules:**

**Children:** the check mark and indeterminate mark, from Ohmnicons.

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
* Showing the error when focus leaves the checkbox: tabbing past an unchecked box isn't a mistake.
* Truncating the label or description: it could hide what the user is agreeing to.
* Links in the label: a click would be ambiguous between toggling and following.
* The description and error text as part of the click target: selecting text or following a link would toggle the value.
* A required or optional marker: almost every checkbox is optional, and a required one says so in its label.
* Native disabled, skipped by Tab: keyboard and screen reader users couldn't find out why an option is off.
* An animated check mark: value changes should feel immediate.
* Error text replacing the description: the user loses the context that may explain the fix.
* Hover on read-only: hover suggests the value can be changed.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Inside a Checkbox group, does a checkbox show its own error text, or only the box's error state while the group shows the message? | Checkbox group CRD | Before Checkbox group is designed | open |
| The focus ring in Figma is 1px and its width is unbound; Button draws its ring at the active border width. | Designer | Design pass | open |
| The disabled variants have no focus ring, but disabled checkboxes are focusable (B5, S8). | Designer | Design pass | open |
| The Button CRD says disabled buttons dropped their pattern fill, but disabled buttons in Core Components still have it. Which is right? S12 follows the answer. | Button CRD | Before Checkbox design specs close | open |
| The unchecked disabled box binds a primitive, `core/color/gray/tint95`, instead of a semantic token. | Designer | Design pass | open |
| The error colour on the box outline may fall below non-text contrast. | Designer | When the error token is updated | deferred: no other semantic red exists yet; the token will be updated later |

## Notes

Used in both the customer-facing marketplace and back-office and enterprise tools.

Button is the closest precedent: read it before changing states, focus or disabled behaviour.

Native HTML has no read-only checkbox, so F15 is code-only; Figma shows read-only as a state.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-17: Checkbox is one option; Checkbox group owns the legend, group help text and group errors, so each component does one job.
* 2026-12-17: Checkbox for choices that take effect on submit, Toggle for settings that apply immediately: the rule every benchmarked system uses.
* 2026-12-17: Figma's Title and Content become the label and the description (F6, A2), matching Polaris, Gestalt, Primer, Paste and GOV.UK.
* 2026-12-17: One component whose label can be visually hidden (F7), so table row selection doesn't need a second component.
* 2026-12-17: Focus is a keyboard-only ring outside the box (S7), like Button's: a border change on a box this small isn't visible enough.
* 2026-12-17: Checkbox owns error text (F19), because a lone required checkbox has nowhere else to say what's wrong and colour alone isn't enough.
* 2026-12-17: Error text sits above the description, which stays visible, so hints stay readable while the user fixes the error.
* 2026-12-17: Indeterminate is set by the consumer and activates to checked (F3, F4): native behaviour and the WAI-ARIA Authoring Practices.
* 2026-12-17: "Indeterminate" replaces Figma's "Intermediate": it's the term HTML and ARIA use.
* 2026-12-17: Read-only stays focusable and its value is submitted (F16, B4, A4), so a value the user can't change can still be reached and read.
* 2026-12-17: Disabled checkboxes stay focusable (B5, A5), for long back-office lists where users need to learn why an option is off.
* 2026-12-17: Error checkboxes show hover (S11), because they can still be clicked.
* 2026-12-17: Hover and focus-visible fade, but the marks change instantly (B6), so value changes feel immediate.
* 2026-12-18: The disabled look follows Button's (S12), so it is decided once for both.
* 2026-12-18: State names follow Button's (default, hover, focus-visible, error, read-only, disabled); Figma's hasError, isDisabled and hasFocus are renamed to match.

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
* For several related options under one question: use Checkbox group.

**Patterns:**

* Use read-only for a value the user should see but can't change, such as on a review or summary screen.
* Use disabled only when the option can become available on the same screen, and say why in the description. It stays focusable, so everyone can read the reason (B5).
* Hide the label only for row selection in data tables, and pass an accessible name (F7).
* Use indeterminate only on a parent checkbox whose children are partly checked.

**Content:**

* The label names the option in a few words.
* The description adds to the label in one short line and never repeats it.
* A required checkbox says so in its label, such as "I accept the terms".
* Error text says how to fix the problem.
* Put links in the description, never the label (F11).

## Gotchas

* The focus ring draws outside the box, so a container that clips its content, such as a table cell, hides it. Leave room around the box (S7).
* A disabled checkbox's value isn't submitted, even though it can be focused (F18, B5).

---
