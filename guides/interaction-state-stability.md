# Interaction state stability

## When to use

On any screen with selectable controls, menus, tabs or toggles, before hand-off. It catches content that jumps, lost focus and pages that scroll sideways on a phone.

## Inputs you supply

- The screen and a fixed set of sample data.
- The narrowest width you support.
- A real phone if you have one.

## Steps

1. Capture the resting state and the selected state with the same data. Compare label positions. If you add a highlight or border for "selected", reserve room for it so nothing moves.
2. Tab and Shift+Tab through the whole flow. Check every focus indicator is visible. Wherever colour signals a state or urgency, add words too.
3. At the narrowest width, look for unintended page-wide sideways scrolling. On a phone, expand and retract the browser's address bar and try the main action each time. For screens sized to fill the viewport, test content taller than the screen as well.
4. Try any motion on a real device and with the system's reduced-motion setting turned on. If two layers overlap during a fade, check a mid-point frame for flicker.

## The check

Keyboard focus is always visible. Selecting an item never moves its label. The page fits the tested width and the core action still works when the browser bars change.

## What to save

Resting and selected captures side by side, a note of the devices and widths tried, and any sideways-scroll findings with the element responsible.

## Short example (invented)

*Bakery size picker (Small / Large).* Choosing "Large" added a 3 px border that pushed the label down. Fix: reserve a transparent 3 px border on both. Tab order was right but the focus ring was cut off by its container; add padding. At 360 px the page scrolled sideways by 12 px because of a fixed-width price table; let it wrap.
