# Accessibility

ASPA Explorer is built to be usable by everyone, including people who use a keyboard, a screen reader, magnification or high-contrast settings. The target is conformance with the [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/) at level AA.

**Status.** The pages have been checked with the axe-core automated testing tool in both the light and the dark theme (rules for WCAG 2.0, 2.1 and 2.2 level A and AA, plus best practices), with no issues reported. They have not been audited by an independent body or tested with screen-reader users, so there may be gaps that an automated tool cannot find.

## What is in place

- **Keyboard.** Every control can be reached and used with <kbd>Tab</kbd>, <kbd>Shift</kbd>+<kbd>Tab</kbd>, <kbd>Enter</kbd> and <kbd>Space</kbd>. The focused element has a visible outline. A *Skip to main content* link appears first when you press <kbd>Tab</kbd>.
- **Structure.** Pages use landmarks (header, main, footer) and a single heading hierarchy. Tables have a caption and column headers, those that can be wide are keyboard-focusable regions with a label, and every form field has a label (the notification form has a hidden field that only bots fill, which is not in the tab order and is hidden from assistive technology).
- **Tabs.** The tools and the data sections of the home page are tabs that follow the ARIA tabs pattern: one tab is in the tab order, the arrow keys, <kbd>Home</kbd> and <kbd>End</kbd> move between them, the selected one is announced, and the panels are labelled by their tab.
- **Status dot.** The dot next to *Status* in the menu is not the only way the state is given: it has a text for screen readers and a tooltip, and the status page says the same in words.
- **Charts.** Each bar or column, and the chart of ASPAs over time, can take keyboard focus, carries its label and value as text, and shows its tooltip on focus as well as on hover. The exact numbers are also in the table and in the lookup results, so no information depends on seeing the chart.
- **Colour.** Text and controls meet the WCAG AA contrast ratio in the light and the dark theme, which follow the system setting. Colour is never the only way something is shown.
- **Screen readers.** Lookup and path-check results are announced when they appear. Decorative images are hidden from assistive technology and meaningful ones have a text alternative.
- **Zoom and small screens.** The layout reflows without horizontal scrolling down to a width of 320 pixels, which is what a desktop window shows at 400% zoom.
- **Motion.** If the system asks for reduced motion, the page does not animate scrolling.

## Known limitations

- Tables and chips can be long: a large provider set or the long table are tiring to read with a screen reader. Use the lookup or the AS filter to narrow them down.
- The results of the routes box (paths, neighbours, valleys) can be long. The hop-by-hop detail of a path opens under its row; the routes table can be narrowed by asking for a single prefix.
- The outside links (bgpthingy, RIPEstat) and the validator's raw JSON are not under this project's control.

## Found a barrier?

Please tell us: open an issue in the project repository, or write to antonio.prado@dei.unipd.it saying which page, what you were trying to do, and which browser and assistive technology you use. Reports are read and answered.

## For contributors

Keep these properties when changing the page: every new control needs a visible label and focus style; new colours must pass the contrast check in both themes; chart items must stay focusable with a text label; anything that moves must respect `prefers-reduced-motion`. Run axe-core on the page in both themes (set `data-theme="dark"` on `<html>` for the dark one) before releasing.
