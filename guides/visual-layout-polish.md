# Visual layout polish

## When to use

On one working screen, shortly before final review, or when parts of a page feel visually disconnected (things almost line up but not quite).

## Inputs you supply

- One screen with fixed sample data.
- Your design tokens, if any (spacing steps, type sizes, colours); otherwise the values already in your stylesheet.
- The longest label and longest name your site must support.

## Steps

1. Capture the same data at phone width and desktop width. Mark the reading edge and align headings, labels and controls that belong to the same group.
2. Compare spacing, colour relationships and small text against your tokens. Where people copy identifiers by eye (order numbers, codes), make look-alike characters distinct (zero and letter O, one and lowercase L).
3. Try the longest supported button label and the longest name. Also zoom the browser to 150 percent. Use flexible layout or shorter approved wording so the main action stays readable.
4. Tab through the core flow and compare resting, focused, selected and urgent states. The text of an action must not shift when its state changes.
5. Repeat the original captures at the same zoom and width after fixes. Keep both sets.

## The check

Related items share an intentional edge. At both widths every action label is fully visible. Type and shadows stay readable on the real background. Before and after captures use the same viewport, zoom and data.

## What to save

Paired before and after captures, the list of spacing or type values you changed, and the longest-label test result.

## Short example (invented)

*Bakery order-summary card.* Prices sat 6 px left of the heading edge, and "Collect from the Larch Street counter on Saturday" wrapped and clipped its button. Fix: align the price column to the heading edge and let the button grow to two lines. Repeat captures at 375 px and 1280 px, zoom 150 percent: edges line up, the button text is fully visible.
