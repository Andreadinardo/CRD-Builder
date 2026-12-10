---
id: chip
name: Chip
version: 0.1.3
format: 2
lifecycle: active
tier: core
composition: basic
category: actions
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/UYWkUISXBtXGrDt8KT5HBK/Test-CRD-builder--Chips-?node-id=34434-1299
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
* **Swatch** (optional): a colour dot, for colour values
* **Count** (optional): how many more values are selected, such as "+1"
* **Trailing icon** (optional): a dropdown icon on an unselected filter chip, a clear icon on a selected one
* **Remove icon** (optional): removes an input chip

## Functional requirements

* F1: A chip has exactly one type: assist, filter, input or suggestion.
* F2: A chip has exactly one style: flat or elevated.
* F3: A chip has exactly one size: small or medium.
* F4: Every chip has a label.
* F5: A chip shows a leading icon OR a leading image, never both.
* F6: Only input chips can have a leading image.
* F7: Only filter chips can have a count.
* F8: Only filter chips can have a trailing icon.
* F9: The trailing icon is a dropdown icon while the filter chip is unselected, and a clear icon while it is selected.
* F10: Only input chips can have a remove icon.
* F11: Every icon in the chip renders at the icon system's small size, at both chip sizes.
* F12: The label stays on one line and truncates with an ellipsis at the container's maximum width.

## States

* S1: Default
* S2: Hover
* S3: Focus-visible
* S4: Active (pressed)
* S5: Disabled
* S6: Selected, on filter chips only
* S7: Selected combines with hover, focus-visible, active and disabled.
* S8: A disabled chip, including its remove icon, does not respond to pointer or keyboard input.
* S9: On input chips, hover, focus-visible and active apply to the remove icon only; the container has no hover.

## Behaviour

* B1: Activating a filter chip without a trailing icon toggles selected.
* B2: Activating an unselected filter chip with a trailing icon opens its menu and does not toggle selected.
* [open] B3: Activating the clear icon on a selected filter chip deselects it.
* B4: Activating an assist or suggestion chip triggers its action. Neither type has a selected state.
* B5: Activating the remove icon, or pressing Backspace or Delete while it has focus, triggers the chip's remove action.

## Content

* C1: The remove icon's accessible name defaults to a translatable string that combines "Remove" with the label.
* C2: The consumer can override the remove icon's accessible name.

## Accessibility

* A1: Assist and suggestion chips expose `role="button"`.
* A2: A filter chip without a trailing icon exposes `aria-pressed`, set to its selected state.
* A3: A filter chip with a trailing icon sets `aria-haspopup` and `aria-expanded`, and no `aria-pressed`.
* A4: On an input chip, the container is not focusable. The remove icon is the chip's only focus stop and exposes `role="button"`.
* A5: The leading icon, leading image, swatch and dropdown icon are hidden from assistive technology.
* A6: When the label truncates, the accessible name still carries the full label.
* [open] A7: The count is part of the chip's accessible name.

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
* A check mark as the selected cue: the heavier outline, bold label and clear icon already mark selection.
* Container hover on input chips: it suggests the chip itself is clickable (A4).

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| Focus after an input chip is removed: next chip, else previous chip, else the associated input field. Write this into the Chip group CRD. | Chip group CRD | Before Chip group is designed | deferred: belongs to Chip group |
| Is the clear icon on a selected filter chip its own focus stop, or does activating the chip clear it? A chip that is a button can't contain another button (B3, A2, A3). | Designer | Before dev | open |

## Notes

Tokens, text styles and icons come from the MDS and Ohmnicons libraries used by Core Components, not the starter-kit tokens.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| type | Variant | filter | filter, assist, suggestion, input | |
| style | Variant | flat | flat, elevated | |
| size | Variant | small | small, medium | |
| state | Variant | default | default, hover, active, focus-visible, disabled | On input chips, describes the remove icon (S9) |
| selected | Variant | false | false, true | Filter chips only |
| label | Text | Label | | |
| hasLeadingIcon | Boolean | true | | |
| leadingIcon | Instance swap | DeliveryTruck | Ohmnicons | |
| hasLeadingImage | Boolean | false | | Input chips only. The fill is a placeholder for the image |
| hasSwatch | Boolean | false | | Swatch colour comes from the swatch's own variant |
| hasCount | Boolean | false | | Filter chips only |
| count | Text | +1 | | |
| hasTrailingIcon | Boolean | true | | Filter chips only. Off means the chip toggles instead of opening a menu (B1) |

## Design decisions

* 2026-12-10: All four Material 3 types in one component, because they share one anatomy. The designer chose this over a filter-only first scope.
* 2026-12-10: Style and size axes, because chips sit on busy surfaces (elevated) and in dense layouts (small). The designer chose this over a single style and size.
* 2026-12-10: Active state (S4) kept: it's the only feedback for a tap on touch screens, where there's no hover.
* 2026-12-10: State names follow the library's Button: active for pressed, focus-visible for focus.
* 2026-12-10: A selected filter chip shows a heavier outline, a bold label and a clear icon, following the designer's concept. The selected icon and its motion are cut.
* 2026-12-10: Swatch and count added as optional parts, from the concept: for colour filters and multi-value filters.
* 2026-12-10: The elevated style keeps the border and adds a shadow. The designer chose this over a borderless elevated chip.
* 2026-12-10: No new tokens: existing library tokens cover every part and state.
* 2026-12-10: Chip heights match Button's small and medium sizes, and spacing uses the library's interaction tokens, so chips align with buttons and inputs.
* 2026-12-10: Small chip text binds font variables directly, as Button small does, with no text style. The designer chose this over a new text style: no new styles without a wider type review.
* 2026-12-10: Medium chips keep the small chip's horizontal padding rather than Button's: chips stay compact and don't read as buttons.
* 2026-12-10: The active state (S4) keeps a white background; the border and label colour mark the press. The designer found a filled active background too heavy.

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
