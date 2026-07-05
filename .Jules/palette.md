## 2026-06-17 - Added Global focus-visible indicator
**Learning:** Many custom-styled sites completely lack clear focus rings for keyboard users, relying only on default browser outlines (or worse, removing them entirely).
**Action:** Always add a brand-aligned `:focus-visible` to the global CSS reset so that every interactive element gets accessible keyboard focus outlines out-of-the-box, then adjust specific elements (like inputs) that have their own custom focus states.

## 2026-06-25 - Missing Visual Required Indicators on Custom Forms
**Learning:** Custom forms that use HTML5 `required` attributes often miss visual indicators (like asterisks), which leads to user friction because they cannot distinguish mandatory from optional fields until validation fails.
**Action:** Always verify that input labels visually communicate requirement status when the `required` attribute is present on the input field.

## 2024-07-06 - Custom Smooth Scroll Breaks Native Focus
**Learning:** When using `e.preventDefault()` to implement custom smooth scrolling for fragment links (like skip-to-content), native browser focus routing is broken. Keyboard users end up navigating from the top of the page rather than their intended destination.
**Action:** Always manually manage focus by setting `tabindex="-1"` and calling `el.focus({ preventScroll: true })` on the target element when intercepting fragment link clicks.
