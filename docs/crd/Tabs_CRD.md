---
id: tabs
name: Tabs
version: 0.1.1
format: 2
lifecycle: active
tier: core
composition: composite
category: navigation
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/qVJqgeYBPUG9eGDASGeV7D/branch/YyYOiY2o4JiTJmifiJVvib/Core-Components?node-id=34929-1250
docs_site:
related_crds:
  dependency: []
  precedent: [button, checkbox]
last_updated: 2026-12-28
---

# CRD: Tabs

---

# 1 · Requirements

## Purpose

Lets a user move between related sections of one page, or between sibling pages of one area,
from a row of labelled tabs that stays in place.

## Scope

**In scope:**

* Panel mode and link mode (F1)
* Two densities, and tabs that fill the bar or size to their content
* An optional icon, and one optional badge, dot or status count per tab
* Disabled tabs

**Out of scope:**

* The panels that show each tab's content: the consumer (I4)
* Choosing a value or view mode for content that stays put: SegmentedControl
* Steps a user goes through in order: Stepper (not built yet)
* A site's main navigation: Header

## Anatomy

* **Bar**: the row holding every tab
* **Tab**: one selectable item in the bar
* **Label**: the tab's text
* **Icon** (optional): before the label
* **Badge** (optional): a count of items after the label
* **Dot** (optional): a small marker after the label
* **Status count** (optional): a highlighted count after the label of items needing the user's attention, such as missing documents
* **Divider**: the line between two neighbouring tabs
* **Selection line**: the line under the selected tab
* **Focus ring**: the indicator shown with keyboard focus
* **Panel**: the content a tab shows in panel mode; the consumer's, not part of Tabs

## Functional requirements

* F1: Tabs has two modes, set by the consumer: panel mode, where each tab shows a panel on the same page, and link mode, where each tab is a link to another page.
* F2: The bar holds 2 to 8 tabs.
* F3: Exactly one tab is selected at a time.
* F4: In link mode, the selected tab is the one for the current page.
* F5: A disabled tab can't be selected.
* F6: A tab has at most one of badge, dot or status count.
* F7: A tab's parts run in this order: icon, label, then the badge, dot or status count.
* F8: A divider sits between each pair of neighbouring tabs, and none after the last tab.
* F9: The bar and all its tabs share one density: default or condensed.
* F10: With fill on, the tabs share the bar's width equally; with fill off, each tab is as wide as its content.
* F11: Fill is available only on a bar of 2 to 4 tabs.
* F12: When the tabs at equal widths can't fit their labels, a filled bar sizes each tab to its content instead.
* F13: Labels never truncate or wrap.
* F14: When the tabs are wider than the bar, the bar scrolls sideways.
* F15: A selected tab can't be disabled.
* F16: In link mode, on a page no tab points to, the selected tab is the one whose section holds the page, as set by the consumer.

## States

* S1: A tab is selected or unselected, and every state below applies to both, except disabled (F15).
* S2: Default: at rest.
* S3: [review] Hover: the pointer is over the tab. A selected tab's hover looks different from an unselected tab's.
* S4: Active: the pointer is down on the tab.
* S5: Disabled: the tab can't be selected.
* S6: Focus-visible: keyboard focus shows the focus ring. It combines with selected and with every state above.
* S7: The focus ring is drawn inside the tab's edges, so the bar's scrolling can't clip it.

## Behaviour

* B1: In panel mode, the consumer sets how a tab is selected: automatic, where focusing a tab selects it, or manual, where Enter or Space selects it. Automatic is the default.
* B2: In link mode, each tab is its own stop in the Tab order, and the arrow keys don't move between tabs.
* B3: A tab that is selected or receives focus scrolls fully into view within the bar.
* B4: When the selection changes, the selection line slides from the old tab to the new one.
* B5: Under reduced motion, the selection line appears under the new tab without sliding.
* B6: With automatic selection, focus moving onto a disabled tab leaves the selection where it was.

## Content

## Accessibility

* A1: In panel mode, the bar is a tab list, and the selected tab has `aria-selected="true"` while every other tab has `aria-selected="false"`.
* A2: In panel mode, each tab's `aria-controls` points to its panel.
* A3: In link mode, the bar is a navigation landmark, and only the selected tab has `aria-current="page"`.
* A4: The bar takes an accessible name from the consumer, in both modes.
* A5: A tab with a badge, dot or status count takes a short text for it from the consumer, announced after the label as part of the tab's name.
* A6: The badge, dot and status count are hidden from the accessibility tree; the text in A5 carries their meaning.
* A7: A change to a badge, dot or status count is not announced; the new text is read when the tab is next reached.
* A8: A disabled tab stays focusable and has `aria-disabled="true"`.
* A9: Nothing is announced when the panel changes; the selected tab's name carries the change (A1).

## Integration

**Composition rules:**

* I1: The badge is the MMDS Badge component in its Small size, not a local copy.
* I2: The dot is the dot type of the MMDS Indicator component, not a local copy.
* I3: The status count is the indicator type of the MMDS Indicator component, not a local copy.
* I4: Tabs renders no panels. In panel mode, the consumer provides one panel per tab and links it to its tab (A2).

**Children:** Badge; Indicator (dot type, and the indicator type as the status count); the icon from Ohmnicons.

**Used in:** not yet enumerated.

## Ruled out

* A panel drawn or owned by Tabs: the built component is the bar alone.
* Filtered views of one list: SegmentedControl handles content that stays put.
* More than one of badge, dot and status count on a tab: they compete for attention and widen the tab.
* A divider after the last tab: it reads as an empty tab.
* A third density: no evidenced need.
* Fill on more than 4 tabs: equal widths squeeze the labels.
* A bar of one tab: there is nothing to switch to.
* More than 8 tabs: users stop scanning, and the content needs different navigation.
* Vertical tabs: no evidenced need.
* Scroll arrows or a "More" menu for overflow: sideways scrolling works on touch and adds no controls.
* Truncating labels: it hides what the tab holds, and the bar scrolls instead.
* Wrapping labels: it breaks the bar's single height.
* "Active" as the name for selected: active is the pointer-down state (S4).
* Focus shown as an underline: it is confused with the selection line, and a selected tab would need a third look.
* Arrow keys between tabs in link mode: unexpected on links.
* Announcing badge, dot or status count changes: busy counts would interrupt users.
* No selected tab on a page no tab points to: the bar would lose its marker.
* Disabled tabs skipped by the keyboard: screen reader users would never learn the tab exists.
* Tabs with an icon and no label: no evidenced need.
* Blue labels on unselected tabs at rest: too many colours on the bar.
* A blue line on unselected tabs on hover: the tab looks almost selected.
* Rounded ends on the selection line and dividers: at their thickness the rounding barely shows, and the selection line would need its own layer.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| When is the ERP Components Tab deprecated in favour of this one? | ERP Components library owner | When Tabs ships | open |
| The new sets on the Tabs page follow this contract; the existing TabHeader and _TabItem stay until they are replaced. When are they replaced? | Designer | Before the library is published | open |

## Notes

F12, F14 and B3 are code-only: Figma shows a filled bar at equal widths, and a bar wide enough for all its tabs.

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| Tab: `selected` | Variant | false | true, false | |
| Tab: `state` | Variant | default | default, hover, active, disabled | Disabled has no selected variant (F15) |
| Tab: `focus-visible` | Variant | false | false, true | |
| Tab: `density` | Variant | default | default, condensed | Set the same on the bar and every tab (F9) |
| Tab: `label` | Text | Label | | |
| Tab: `hasIcon` | Boolean | false | | |
| Tab: `icon` | Instance swap | Icon placeholder | Ohmnicons | |
| Tab: `hasIndicator` | Boolean | false | | |
| Tab: `indicator` | Instance swap | Dot | Badge, Dot, Indicator | One at a time (F6) |
| Tab: `hasDivider` | Boolean | true | | Off on the last tab (F8) |
| Bar: `tabs` | Variant | 2 | 2 to 8 | |
| Bar: `density` | Variant | default | default, condensed | |
| Bar: `fill` | Variant | false | true, false | Only on 2 to 4 tabs (F11) |

## Design decisions

* 2026-12-20: One component covers panel mode and link mode (F1), rather than two, so both look identical, there is one component to maintain, and products already built either way are supported.
* 2026-12-20: The selected state is its own axis and the states use Button's names (S1), so Tabs, Button and Checkbox share one vocabulary.
* 2026-12-20: Focus is a keyboard-only ring on its own axis (S6), following Button and Checkbox.
* 2026-12-20: Tabs has an active state (S4), unlike Checkbox, so the tab responds the moment it's touched, before its content changes.
* 2026-12-20: Disabled tabs stay focusable (A8), following Checkbox.
* 2026-12-20: Automatic selection is the default in panel mode (B1), as the WAI-ARIA Authoring Practices recommend; manual is for panels that load slowly.
* 2026-12-20: The height property is Density, default or condensed, on both the bar and the tab (F9), because an axis can take a third value later without a rename.
* 2026-12-22: Unselected tabs at rest draw the same line as the bar, at the same width, so the bar shows one continuous line instead of a thicker one under the tabs.
* 2026-12-22: The bar line is thinner than the selection line, so the selected tab stands out by weight as well as colour.
* 2026-12-22: Tab backgrounds and the unselected label's hover and active colours follow Button's tertiary style, so tabs share Button's interaction colours and hover and active look different.
* 2026-12-22: Every label is dark at rest, so the selection line is the only accent on the bar.
* 2026-12-22: The selection line at rest takes the resting colour, not the active one, so rest and active look different.
* 2026-12-23: On hover and while pressed, an unselected tab's line turns heavier and darker grey, so it shows where the selection would land without looking selected, and doesn't jump when pressed.
* 2026-12-23: This Tabs replaces the ERP Components Tab and Three Tab component, so the marketplace and ERP use one component.
* 2026-12-28: Disabled tabs have no background, only a grey label, unlike Button's tertiary disabled state, because a grey background made a disabled tab the heaviest thing in the bar.
* 2026-12-28: The status count is kept beside the badge (I3): the badge counts items, the status count flags items needing the user's attention.
* 2026-12-28: Badges use the Small size (I1), so a tab with a badge is as tall as the others and the bar's line stays straight.
* 2026-12-28: The sets are named 💻 📱 Tabs and _Tab, matching the file's other components rather than the kit's naming convention.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:**

* Switching between related sections of one page that users don't need side by side (panel mode)
* Moving between sibling pages of one area while the bar stays in place (link mode)

**When not to use:**

* Choosing a value or view mode for content that stays put: use SegmentedControl.
* Steps a user goes through in order: use Stepper (not built yet).
* A site's main navigation: use Header.
* Content users need to compare at the same time: show it together on the page.
* More than 8 destinations: use a list of links.

**Patterns:**

* Condensed density for dense screens, such as cards, side panels and back-office tables (F9).

**Content:**

* Labels of one or two words, each distinct, with no two tabs that could hold the same thing.
* Every tab shows the same kind of content.
* Give each badge, dot or status count a short text, such as "3 new" or "8 missing" (A5).
* Content that applies to every tab sits above the bar, not repeated in each panel.

## Gotchas

---
