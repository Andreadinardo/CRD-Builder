---
id: input-field
name: Input Field
version: 0.5.1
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
figma: https://www.figma.com/design/K3IE5pDCRkasZLKVXMhSp8/Inputs-re-vamp?node-id=34324-2792
docs_site:
related_crds:
  dependency: []
  precedent: [amount-picker, button]
last_updated: 2026-12-17
---

# CRD: Input Field

---

# 1 · Requirements

## Purpose

Lets a user type a value: one line of text, multi-line text, a password or a number. One
component covers all four types, with the same label, help text and error text.

## Scope

**In scope:**

- Types: text (single-line, including email, URL and phone), multi-line (fixed or auto-growing), password, number
- Label, help text, error text, character counter, prefix and suffix text, leading icon,
  trailing action, read-only icon
- Read-only and disabled fields

**Out of scope:**

- Searching content: Search
- Picking from a known list: Select or Combobox
- Entering a date: Date picker
- Error summaries, submit-time validation and spacing between fields: Form

## Anatomy

- **Label**: names the value. Always visible, above the container
- **Optional marker**: follows the label on optional fields
- **Container**: the bordered box the user types into; its border also shows hover and focus
- **Leading icon** (optional): icon at the start of the container
- **Prefix text** (optional): fixed text before the value, such as a currency symbol
- **Value**: the text the user typed
- **Placeholder** (optional): example text shown while the value is empty
- **Suffix text** (optional): fixed text after the value, such as a unit
- **Trailing action** (optional): clear button or password show/hide toggle, at the end of the
  container
- **Resize handle** (fixed multi-line only): lets the user change the container's height
- **Help text** (optional): persistent hint below the container
- **Error text** (optional): message below the container, shown in the error state
- **Character counter** (optional): count of characters against a limit, below the container
- **Read-only icon** (read-only only): lock icon at the start of the container, in place of the leading icon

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
* F11: The fixed multi-line type shows a fixed number of rows and a resize handle.
* F12: The resize handle resizes the fixed multi-line container both vertically and horizontally.
* F13: Size has two options, md and sm.
* F14: Width has two options: fluid fills its container; fixed sets a width that hints at the expected length.
* F15: A read-only field's value can be selected and copied but not edited.
* F16: A read-only field's value is submitted with the form.
* F17: Read-only and disabled fields show no trailing action, placeholder or character counter.
* F18: A disabled field's value is not submitted with the form.
* F19: Long values scroll inside the container on single-line types and never spill out of it.
* F20: Read-only and disabled fields never show the error or success state.
* F21: Read-only and disabled fields may show help text.
* F22: A read-only field always shows the read-only icon, at the start of the container; a disabled field never does.
* F23: On a read-only field the read-only icon replaces the leading icon.
* F24: The auto-growing multi-line type starts at 2 rows and grows one line at a time as the value gets longer, up to 8 rows.
* F25: Past 8 rows, the value scrolls inside the container.
* F26: The auto-growing multi-line type shrinks as the value gets shorter, never below 2 rows.
* F27: The auto-growing multi-line type has no resize handle, and its height changes instantly, without animation.

## States

* S1: Rest: empty, not focused.
* S2: Hover: the pointer is over the container. The border turns to the hover colour, still 1px.
* S3: Focus: the field has keyboard or pointer focus. The border turns to the focus colour and 2px wide, whether or not the pointer is still over the field. No focus ring.
* S4: Filled: the value is not empty.
* S5: Error: the error text is shown above the help text; the help text stays visible.
* S6: Focus + error: the border stays in the error colour and becomes 2px wide.
* S7: Success: shown only when a field that was in error loses focus with a valid value, or when a value passes a check the consumer runs, such as a coupon code.
* S8: Read-only: the value is visible but can't be edited.
* S9: Read-only + focus: the border stays in the read-only colour and becomes 2px wide.
* S10: Disabled: the field can't be focused or edited.
* S11: Read-only and disabled exclude each other.
* S12: Read-only and disabled fields show no hover feedback.
* S13: Error and success fields show no hover feedback; their border colour stays the same under the pointer.
* S14: Focus + success: the border stays in the success colour and becomes 2px wide.
* S15: Hover and focus changes fade over 120ms with an ease-out curve, in and out. Validation colour changes are instant. With reduced motion requested, changes are instant.

## Behaviour

* B1: The error state appears when the field loses focus with an invalid value.
* B2: The error state clears as soon as the value becomes valid while the user types, without waiting for the field to lose focus.
* B3: Activating the clear button empties the value and returns focus to the field.
* B4: A read-only field is reachable with Tab.
* B5: A disabled field is skipped by Tab.
* B6: The success state clears as soon as the value changes.
* B7: Over a read-only value the pointer shows the text cursor, because the value can be selected; no blinking caret appears.
* B8: Tapping a read-only field on a touch device doesn't open the on-screen keyboard.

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
* A6: The read-only icon is decorative and hidden from assistive technology; the field's read-only status and its help text carry the meaning.
* A7: A read-only field is announced as read-only, not as disabled or unavailable.
* A8: Every focus border has at least 3:1 contrast against the field's fill and the surface around it.
* A9: Focus stays visible in forced-colours (high-contrast) mode.

## Integration

**Composition rules:**

**Children:**

**Used in:** Form, data table filters (sm size).

## Ruled out

- Floating label: shrinks the label, needs motion handling and blocks placeholders before focus.
- Bare input with a separate Field wrapper: two components to maintain, and consumers can forget the label.
- Visual style axis (outlined or filled): one style keeps forms consistent; no evidenced need for a second.
- Read-only as a variant: it's an application state like disabled; splitting them across two axes would confuse Figma and code.
- Marking required fields: most fields are required, so marking the optional ones is less noise and needs no legend.
- Success on every valid field: it adds noise to long forms and can read as "submitted".
- Validating on every keystroke: it shows errors while the user is still typing.
- Hard limit on characters: pasted text would be cut off without warning.
- Announcing the character counter on every change: it interrupts typing.
- Focus ring outside the container (the first design): it can be clipped in table cells and scrolling panels and overlaps neighbouring fields.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Does the current Icon button fit the trailing action, or does the trailing action stay bespoke? | Designer | Before design of the trailing action starts | Open |
| What error text does a field over its character limit show? The counter already says how many characters are too many. | Designer | Before implementation | Open |
| The error border (notification/invalid/base) and read-only border (disabled border) are about 2.6:1, below A8. Darker tokens for their focus borders, or for the borders in general? | Designer | Before implementation | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| type | variant | text | text, multiline, password, number, multiline-auto | Input type (Purpose, F6, F7, F11, F24) |
| size | variant | md | md, sm | md is 40px high, sm 32px, matching Button (F13) |
| state | variant | default | default, hover, focus, filled, error, error-focus, valid, valid-focus, readonly, readonly-focus, disabled | S1–S10, S14 |
| label | text | Label | | Label text (F1) |
| placeholder | text | Placeholder | | Example text while empty (F4) |
| value | text | Value | | Value text; password and number values are edited on the layer |
| infoMessage | text | Help text | | Help text |
| errorMessage | text | Error text | | Error text, error states only (S5) |
| prefix | text | € | | Prefix text (F3) |
| suffix | text | kg | | Suffix text (F3) |
| counter | text | 0/100 | | Character counter (C4) |
| hasOptionalMarker | boolean | false | | Shows "(optional)" (F2, C1) |
| hasMessage | boolean | true | | Shows the message row outside error states; the counter needs it on |
| hasCounter | boolean | false | | Shows the character counter |
| hasLeadingIcon | boolean | false | | Shows the leading icon (A1) |
| leadingIcon | instance swap | Email | Ohmnicons, 24px | Leading icon, md size |
| leadingIconSmall | instance swap | Email | Ohmnicons, 16px | Leading icon, sm size |
| hasPrefix | boolean | false | | Shows prefix text |
| hasSuffix | boolean | false | | Shows suffix text |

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
* 2026-12-09: No hover feedback on error and success (S13): the coloured border already stands out, and the hover border would hide it.
* 2026-12-09: Success stays through focus but clears when the value changes (S14, B6): a success mark never stays on a value that hasn't been checked again.
* 2026-12-09: The read-only icon is optional, not part of the read-only state (F22): a lock reads as "not allowed", which fits permission-locked values but not every read-only value. Grey, not the action colour, so it doesn't look clickable.
* 2026-12-10: Success after a fix appears on blur, not while typing (S7): read with B2 and B6 literally, it would flash on with the fix and off with the next keystroke. Found while prototyping.
* 2026-12-10: Icons are Ohmnicons: Email as the default leading icon, Close for the clear button, Show and Hide for the password toggle, Lock for the read-only icon; base (24px) on md, small (16px) on sm.
* 2026-12-10: The read-only icon is always shown, at the start of the container, replacing the leading icon (F22, F23); supersedes the optional lock of 2026-12-09. It makes read-only and disabled easy to tell apart at a glance.
* 2026-12-10: Read-only keeps the text cursor and hides the caret (B7): the value can be selected and copied, but nothing suggests typing; not-allowed stays reserved for disabled.
* 2026-12-10: Hover and focus are shown by the border, with no focus ring (S2, S3); replaces the focus-ring design after comparing both in the playground: cleaner, nothing draws outside the field, and one layer fewer in Figma and code. Hover is 1px interaction/primary/hover, focus 2px interaction/primary/active.
* 2026-12-10: The leading icon uses text/tertiary, like the prefix, suffix and read-only icon; disabled/stack on disabled fields. Blue stays reserved for things the user can act on, such as the clear button and password toggle.
* 2026-12-10: Auto-growing multi-line added next to the fixed one (F24–F27), reversing its earlier ruling out: some fields need to fit short and long answers without a handle. 2 rows minimum so it doesn't read as a single-line field; 8 rows maximum so a long paste can't push the form off screen. Height changes aren't animated because animating while typing makes the text jump.
* 2026-12-10: Border weights use tokens: border/interaction/base (1px) for every state without focus, border/interaction/active (2px) for every focus state (S3, S6, S9, S14).
* 2026-12-10: Error, success and read-only show focus as a 2px border in their own colour (S6, S9, S14): the state colour stays visible while the user fixes or reads the value.
* 2026-12-10: Hover and focus fade over 120ms ease-out (S15): smooths the jump from 1px to 2px without slowing keyboard users down. Validation colours stay instant so error and success don't lag behind the message. MDS has no motion tokens yet, so the values are fixed; Figma shows the fade with Smart animate interactions on the variants.
* 2026-12-17: Focus border uses alias/color/focus instead of interaction/primary/active (S3): it's the system's semantic focus token.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

- The 2px focus border must not move the content: draw the extra pixel with an inset shadow, or reduce the padding by 1px on focus.
- Forced-colours mode overrides border colours and removes shadows; add a transparent outline on focus so a visible outline appears there (A9).
- F24–F26: use `field-sizing: content` where supported, with a fallback that sets the height from the textarea's scroll height after each change; min-height and max-height come from 2 and 8 rows plus padding.
- S15: transition border-color and box-shadow only, never on validation colour changes, and set `transition: none` under `prefers-reduced-motion: reduce`. Replace the fixed 120ms and ease-out with motion tokens once MDS has them.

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
- When a value is locked by permissions or by the record's status, such as a price set by an
  account manager, add help text that says why and how to change it.

**Content:**

- The label names the value in a few words, with no colon.
- Help text explains format or purpose before the user types.
- Error text says what's wrong and how to fix it, such as "Enter a postcode like 10115", never just
  "Invalid".
- The placeholder only gives an example. Never put instructions there that the user must
  remember.

## Gotchas

---
