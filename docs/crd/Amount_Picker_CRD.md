---
id: amount-picker
name: Amount Picker
version: 0.1.4
format: 2
lifecycle: active
tier: core
composition: composite
category: forms
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/YLlx175NNUUH1fOS4XrcBi/Amount-Picker?node-id=34672-2056
docs_site:
related_crds:
  dependency: []
  precedent: [input-field]
last_updated: 2026-12-17
---

# CRD: Amount Picker

---

# 1 · Requirements

## Purpose

Lets a user set a whole-number quantity, such as how many of a product to order, by stepping it
up or down or by typing it. Keeps the value inside the limits the consumer sets.

## Scope

**In scope:**

- Whole-number quantities between a min and a max, changed by a step; the consumer sets all three
- Typing a value, with out-of-range values clamped when the value loses focus
- Optional label, help text, error text and remove mode
- Three sizes, two button styles
- Read-only and disabled pickers

**Out of scope:**

- Free or large numbers, such as prices or postcodes: Input Field, number type
- Decimals and weights: Input Field, number type
- Picking from a few fixed amounts, such as 6, 12 or 24: Select
- Saving the quantity, and showing progress or failure while it saves: the consumer, such as the
  cart row
- Removing the item and moving focus afterwards: the consumer

## Anatomy

- **Label** (optional): names the quantity, above the container. Shown by default
- **Container**: the bordered box holding the decrement button, value and increment button; its
  border shows hover and error
- **Decrement button**: an Action Button with the Minus icon, at the start of the container
- **Value**: the current quantity, centred between the buttons; the user can type into it
- **Increment button**: an Action Button with the Plus icon, at the end of the container
- **Step buttons**: the decrement button and increment button together
- **Remove button** (remove mode only): takes the decrement button's place at the min; an Action
  Button with the Trash icon
- **Help text** (optional): persistent hint below the container
- **Clamp message**: says why the value changed after clamping or rounding; shown in the help
  text's place
- **Error text** (optional): message from the consumer, below the container, above the help text

## Functional requirements

* F1: The value is always a whole number.
* F2: The consumer sets the min and the max. By default the min is 1 and there is no max.
* F3: The increment button raises the value by the step; the decrement button lowers it by the
  step.
* F4: The user can type a value. Only digits enter it; other characters are ignored as typed.
* F5: A typed value below the min or above the max is clamped when the value loses focus: it
  changes to the nearest limit.
* F6: Clamping shows the clamp message.
* F7: The clamp message clears at the next change to the value.
* F8: A value left empty when it loses focus returns to the last valid value.
* F9: The value has no placeholder.
* F10: At the min, the decrement button is disabled; at the max, the increment button is disabled.
* F11: Remove mode is optional and off by default.
* F12: With remove mode on, the remove button replaces the decrement button while the value is at
  the min.
* F13: Pressing the remove button tells the consumer to remove the item; the picker doesn't change
  the value.
* F14: The label can be hidden. With the label hidden, the picker needs the item name from the
  consumer for its accessible names.
* F15: Size has three options, small, medium and large, matching the Action Button sizes.
* F16: Button style has two options at every size: tinted and bare.
* F17: Width is fluid: the picker fills its container, down to a minimum width that fits the
  longest value the max allows.
* F18: The picker enters the error state only when the consumer gives it error text; out-of-range
  and empty values never cause it.
* F19: The value changes immediately on every press; the picker has no loading state.
* F20: A read-only picker shows the value without the decrement button and increment button.
* F21: The consumer sets the step, such as 6 for a pack of 6. By default the step is 1.
* F22: A typed value that isn't a multiple of the step is rounded to the nearest multiple when
  the value loses focus, and the clamp message shows.
* F23: When the max isn't a multiple of the step, the highest multiple below it acts as the max.
* F24: When the min isn't a multiple of the step, the lowest multiple above it acts as the min.
* F25: A paste keeps only its digits.

## States

* S1: Rest: not focused, no error.
* S2: Hover: the container border changes as in Input Field (S2), with the same fade (S15).
* S3: Focus on the value: a ring on the value's segment, like the step buttons' rings (S4); the
  container border stays as it is. No focus ring outside the container.
* S4: Focus on a step button: a ring on that button's segment, drawn by the picker, fully visible
  inside the container.
* S5: Error: the error text shows above the help text; the container border takes the error
  colour. With focus, the border stays in the error colour and the value's ring shows (S3).
* S6: Step button at its limit: the decrement button or increment button looks disabled and stays
  focusable. Tinted pickers use the Action Button disabled style; bare pickers grey the icon only.
* S7: Read-only: the value is visible but can't be changed.
* S8: Disabled: the whole picker can't be focused or changed.
* S9: Read-only and disabled exclude each other.

## Behaviour

* B1: With focus on the value, Up raises the value by the step and Down lowers it by the step.
* B2: With focus on the value, Home sets the value to the min and End sets it to the max.
* B3: Pressing a step button keeps focus on that button.
* B4: A disabled picker is skipped by Tab.
* B5: Pressing a step button at its limit does nothing.
* B6: Holding a step button repeats the step after a short delay, until it's released or the value
  reaches a limit.
* B7: The mouse wheel never changes the value; it scrolls the page, even while the value has focus.

## Content

* C1: The decrement button's accessible name is "Decrease quantity".
* C2: The increment button's accessible name is "Increase quantity".
* C3: The remove button's accessible name is "Remove {item}", with the item name from the consumer.
* C4: The clamp message reads "Minimum {min}" after clamping to the min and "Maximum {max}" after
  clamping to the max.
* C5: The clamp message reads "Sold in packs of {step}" after rounding to the step.

## Accessibility

* A1: The value has the spinbutton role and exposes the current value, the min and the max.
* A2: Focus order inside the picker: decrement button, value, increment button.
* A3: A step button at its limit is marked unavailable (aria-disabled) rather than natively
  disabled, so focus stays on it.
* A4: After a press on a step button, the new value is announced politely; focus doesn't move.
  While a step button is held, only the final value is announced, on release.
* A5: The clamp message is announced politely when it appears.
* A6: The Minus, Plus and Trash icons are decorative; the buttons' accessible names carry the
  meaning.
* A7: With the label hidden, the value's accessible name comes from the consumer and includes the
  item name.

## Integration

**Composition rules:**

* I1: The decrement button, increment button and remove button are Action Button instances, at
  the Action Button size that matches the picker's size.
* I2: Tinted pickers use Action Button style secondary; bare pickers use style tertiary.
* I3: The remove button uses the same Action Button style as the decrement button it replaces.
* I4: The picker draws the step buttons' focus ring itself, not Action Button's own focus state.

**Children:** Action Button (no CRD yet); icons Minus, Plus and Trash.

**Used in:** cart rows, product detail page, product tiles and listings, forms. The consumer owns
saving, removal and focus after removal.

## Ruled out

- Stepper option on Input Field's number type: it would overrule Input Field F7 and put quantity
  rules on every number field.
- Buttons around a count that can't be typed: large B2B quantities would take too many presses.
- Names "Quantity Picker" and "Quantity Stepper": the existing Figma name stays, and Stepper already
  names a navigation component.
- Decimals: no current need; weights and measures use Input Field.
- Steps as a later amendment: teams with pack sizes would work around the picker meanwhile.
- Min 0 by default: a second way to remove, which conflicts with remove mode.
- Counting packs and leaving the consumer to show units: users may not realise they're ordering packs.
- Error state for out-of-range typed values: an invalid quantity could sit in a cart.
- Clamping silently: users may miss that 500 became 99.
- Blocking keys past the limits: makes it impossible to type 15 when the min is 2.
- Error state or the min for an empty value: an accidental clear should be undone, not punished.
- Step buttons that look active at their limits: a button that does nothing looks broken.
- Danger style for the remove button: a red button in every cart row is loud.
- Removing on a press of the unchanged decrement button: removal would come with no warning.
- Success state: a quantity has no clear "valid" moment, and it adds noise in carts.
- Loading state in the picker: it blocks fast tapping; saving belongs to the cart row.
- Container-wide focus on the value, as in Input Field: it covers the step buttons, which have their own focus.
- Focus ring outside the container: ruled out in Input Field, since it gets clipped in table cells
  and overlaps neighbours.
- Accelerating repeat on hold: easy to overshoot.
- One step per press only: slow for large quantities.
- Mouse wheel changing the value: users scrolling a cart change quantities without noticing.
- Fixing non-digits on blur: the value would show something invalid until the user leaves it.
- Rejecting a paste that contains non-digits: pasting "12 pcs" would silently do nothing.
- One tab stop (spinbutton only): some screen reader users find buttons easier than arrow keys.
- Natively disabled step buttons: focus would drop to the page when a limit is reached.
- Width that hugs the value: the picker would change width between 9 and 10.
- Clamp message as error text: the value is already valid, so red text would mislead.
- Size and button style tied together: current usage needs both styles at every size.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Which minimum width token sets the picker's minimum (F17)? Variants are a fixed 200 until one exists. | Designer | Before design specs complete | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| size | variant | medium | medium, small, large | F15 |
| style | variant | tinted | tinted, bare | I2 |
| state | variant | default | default, hover, focus, error, error-focus, readonly, disabled | S1–S8 |
| limit | variant | none | none, min, max, min-remove | Figma-only — don't build: code derives it from the value, the limits and remove mode (F10, F12, S6). State default only: read-only and disabled use none, and value focus or error at a limit aren't shown |
| label | text | Label | | F14 |
| value | text | 1 | | |
| helpText | text | Help text | | Also carries the clamp message (C4, C5) |
| errorText | text | Error text | | Error states only (F18) |
| hasLabel | boolean | true | | F14 |
| hasHelpText | boolean | false | | Shows help text or the clamp message |
| hasDecrementFocus | boolean | false | | Figma-only — don't build: shows focus on the decrement or remove button (S4) |
| hasIncrementFocus | boolean | false | | Figma-only — don't build: shows focus on the increment button (S4) |

## Design decisions

* 2026-12-17: Its own component, reusing Input Field's container look and states (S2, S5): quantity rules stay out of every number field.
* 2026-12-17: Name kept from the existing Figma set: it matches current usage.
* 2026-12-17: Defaults of min 1, no max and step 1 (F2, F21): a cart can't order zero, and removal belongs to remove mode.
* 2026-12-17: Consumer-set step with rounding on blur (F3, F21, F22): B2B products sell in packs, and building it once stops teams inventing their own.
* 2026-12-17: Clamp on blur with a clamp message (F5, F6): the value is always valid, and the user sees the correction.
* 2026-12-17: Empty returns to the last valid value (F8): undoes an accidental clear; removal has its own action.
* 2026-12-17: Step buttons disabled at their limits but focusable (F10, A3): shows the limit without losing keyboard focus.
* 2026-12-17: Optional remove mode with the Trash icon in the same style (F11–F13, I3): quick removal in carts.
* 2026-12-17: Large size added (F15): current usage needs it.
* 2026-12-17: Both button styles at every size (F16): current usage needs them. Secondary and tertiary (I2): secondary is already in the picker, and both stay quieter than the page's primary action.
* 2026-12-17: Optional label, shown by default (F14): forms need it; in tiles and cart rows it repeats the product.
* 2026-12-17: No success or loading state (F18, F19): saving and server feedback belong to the consumer.
* 2026-12-17: Step buttons stay Action Buttons (I1): square, icon-only buttons already exist there.
* 2026-12-17: Holding a step button repeats (B6): fast for large quantities; announcing only on release (A4) avoids a flood of announcements.
* 2026-12-17: Hover as in Input Field (S2): pickers and fields match in forms.
* 2026-12-17: Focus marks only the focused part: the value, decrement or increment segment (S3, S4): with three tab stops, a container-wide ring would also cover buttons that don't take the value's keys.
* 2026-12-17: Three tab stops plus spinbutton keys (A1, A2, B1, B2): serves both button users and arrow-key users.
* 2026-12-17: No placeholder (F9): the value is never empty after it loses focus.
* 2026-12-17: Fluid width with a minimum (F17): fits grids and cart columns without shifting as digits are added.
* 2026-12-17: The picker draws the step buttons' focus ring, not Action Button (S4, I4): Action Button's own focus will be an outside ring, like Button's, which the container would clip.
* 2026-12-17: Step buttons keep the container's outer corners and square their inner corners, with the focus ring above the border (S4): a fully rounded ring under the border doubled the edge and left a notch.
* 2026-12-17: Focus rings use alias/color/interaction/primary/active/base, Input Field's focus border colour, at the width of alias/border/interaction/active (S3, S4): focus looks the same in fields and pickers.
* 2026-12-17: At a limit, tinted pickers use the Action Button disabled style and bare pickers grey only the icon (S6): designer's call, to keep the bare limit subtle.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** choosing a whole-number quantity where stepping by one or by a pack is common: cart rows,
product pages, product tiles, and form fields such as number of seats.

**When not to use:**

- Prices, postcodes, decimals: Input Field, number type.
- Fixed amounts: Select.

**Patterns:**

- Cart rows: remove mode on, label hidden.
- Product tiles: small size, label hidden.
- With the label hidden, pass the item name, or screen readers hear the same name on every row (F14).
- Show saving progress and failures in the cart row, not in the picker.
- In full-width forms, don't stretch the picker.

**Content:**

- Use help text to state limits up front, such as "Minimum: 9".

## Gotchas

- Focus on a step button has no variant: turn on hasDecrementFocus or hasIncrementFocus (S4). The
  focus state is for the value only (S3). Show one focus ring at a time.

---
