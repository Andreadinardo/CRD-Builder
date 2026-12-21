---
id: button
name: Button
version: 0.1.5
format: 2
lifecycle: built
tier: core
composition: composite
category: actions
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/Core-Components?node-id=34013-746
docs_site:
related_crds:
  dependency: []
  precedent: [action-button, input-field]
last_updated: 2026-12-21
---

# CRD: Button

---

# 1 · Requirements

## Purpose

Lets someone trigger an action in place: submitting, confirming, cancelling or starting a flow.
The label names the action.

## Scope

**In scope:**

* Seven styles, two shapes and three sizes

**Out of scope:**

* Moving to another location: Link
* An icon-only action on a filled square surface: Action Button
* An icon-only utility action with a circular hover surface: Icon Button
* Switching a setting on or off: Toggle
* Choosing one of several exclusive options: SegmentedControl
* Showing status or a count: Tag
* Laying out several buttons together, and the focus order between them: no component owns this yet

## Anatomy

* **Container**: the surface holding every other part
* **Label**: the text
* **Leading icon** (optional): before the label
* **Trailing icon** (optional): after the label
* **Focus ring**: the indicator drawn outside the container
* **Spinner**: the moving indicator

## Functional requirements

* F1: A button has exactly one style: primary, secondary, tertiary, quaternary, danger, outline or outline-inverted.
* F2: A button has exactly one shape: regular or pill.
* F3: A button has exactly one size: small, medium or large.
* F4: Every button has a label.
* F5: A button has a leading icon OR a trailing icon, never both.
* F6: The label stays on one line and truncates with an ellipsis when the container is narrower than the label needs.
* F7: The container hugs its label and icon unless the consumer constrains its width.

## States

* S1: Default
* S2: Hover
* S3: Focus-visible
* S4: Active (pressed)
* S5: Disabled
* S6: Waiting
* S7: A button is in exactly one state at a time.
* S8: A disabled button does not respond to pointer or keyboard input.
* S9: The focus ring is shown in the focus-visible state only.
* S10: The spinner is shown in the waiting state only.

## Behaviour

* B1: Activating a button triggers its action.
* B2: A button in the waiting state ignores pointer and keyboard activation.
* B3: A button keeps focus when it enters the waiting state.
* B4: The container keeps its width when it enters the waiting state.
* B5: The spinner replaces the label and the icon while the button is waiting.

## Content

## Accessibility

* A1: A button in the waiting state exposes itself as busy.
* A2: A button's accessible name does not change while it is waiting.
* A3: When the label truncates, the accessible name carries the full label.
* A4: The spinner and the focus ring are hidden from assistive technology.
* [open] A5: The leading and trailing icons are decorative and hidden from assistive technology.

## Integration

**Composition rules:**

* I1: The spinner is the design system's spinner component, not a local copy.

**Children:** the spinner; icons from Ohmnicons.

**Used in:** not yet enumerated.

## Ruled out

* A leading and a trailing icon at once: a button carries one icon, by the designer's rule.
* An unvalidated state: MMDS has no agreed meaning for it, so it was dropped rather than defined.
* Waiting as a kind of disabled: focus would be lost from under the user at the moment the action starts.
* Announcing the waiting state through a live region: the button reports itself busy instead, so the user is not interrupted mid-action.
* Wrapping labels: a wrapped label breaks the uniform height of buttons in a row and reads badly in the pill shape.
* Collapsing the shape axis to one shape: the pill carries a distinct job (section 4).

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| The built set permits a leading and a trailing icon at once, which F5 forbids. Update the set. | Designer | Next Figma pass | open |
| Does quaternary earn its place as a seventh style? Nothing written says what it is for. | Designer | Before design specs close | open |
| Should Action Button and Icon Button merge? Their anatomy is identical part for part. | Designer | When the icon buttons get their CRD | deferred: belongs to the icon buttons |
| Which state names does MMDS use system-wide? This CRD uses the names in the button's Figma set; the Input Field CRD uses Rest, Focus and Error for the same ideas. | Designer | Before the next CRD is written | open |
| MMDS has no token for a dark surface, so the inverted outline style has nothing to sit on. Proposed: `alias/color/container/inverse` in MM - Tokens, pointing at the existing dark core grey. | Designer | Before another component needs a dark surface | open |

## Notes

The spinner has no CRD of its own.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| shape | variant | regular | regular, pill | F1 |
| style | variant | primary | primary, secondary, tertiary, quaternary, danger, outline, outline-inverted | F2 |
| state | variant | default | default, hover, active, focus-visible, disabled, waiting | F7–F10 |
| size | variant | small | small, medium, large | F3 |

## Design decisions

* 2026-12-21: The public set exposes shape, style, state and size as four variant properties: 252 combinations follow from 2 shapes × 7 styles × 6 states × 3 sizes.
* 2026-12-17: The contract describes the button as it ships, and the built component is updated wherever it diverges from the contract. The designer chose this over specifying a target button and treating what ships as a gap.
* 2026-12-17: Both shapes are kept and the pill's job is written into section 4, so the choice between them stops being taste.
* 2026-12-17: All seven styles are kept for now; quaternary is queried rather than cut, because cutting a style breaks every consumer using it.
* 2026-12-17: The inverted outline style's white border and label now bind the semantic token the primary style already uses, rather than a raw palette value, so a re-theme moves them together.
* 2026-12-17: Disabled buttons bind the shared disabled background token. They previously carried a pattern fill, which no token can describe and no re-theme can follow.
* 2026-12-17: The focus ring moves to the darker brand blue, because the previous colour fell below the contrast the accessibility rules require of a focus indicator on a light background. The change is a repoint of the shared focus token, so it reaches every focusable component, not only the button.
* 2026-12-17: Every focus ring's corner radius is bound to a token and follows its own shape, rounded on the regular shape and circular on the pill. Before this the regular rings disagreed with each other and the pill rings carried a raw value.
* 2026-12-17: The regular focus ring's radius is the button's own radius plus the ring's offset. Figma cannot bind a sum, so the value is held in a token and has to be changed by hand if either part moves. The designer kept the existing button-scoped token rather than a general one, because no other component's focus is drawn this way.
* 2026-12-17: The inverted styles get a focus colour of their own, the lighter blue the focus ring used before this change. One colour cannot serve both surfaces, because the token collection has a single mode. The designer approved the new token.
* 2026-12-17: The documentation shows the inverted outline style on a dark panel, because it is white on transparent and cannot be seen on the library's own background. The panel is documentation, not part of the component.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* The main action in a page, a dialog or a form
* Confirming, cancelling or submitting
* Starting a flow in place

**When not to use:**

* For navigation. A link styled as a button still has to behave like a link: use Link.
* For an icon-only action. Action Button sits on a filled square; Icon Button is a bare utility icon with a circular hover.

**Patterns:**

* Use the pill shape where breaking from the regular button shape earns the action extra prominence.
* Use the pill shape for several options offered together, such as suggested replies in an AI chat. Pills read lighter, so a row of them sits together more comfortably than a row of regular buttons.
* Use the regular shape everywhere else.

**Content:**

* Start the label with a verb and say what happens.
* Keep the label short enough not to truncate (F6).

## Gotchas

* The label and icon controls sit on a nested instance inside the button, not on its own properties panel.

---
