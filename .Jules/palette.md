## 2026-06-17 - Added Global focus-visible indicator
**Learning:** Many custom-styled sites completely lack clear focus rings for keyboard users, relying only on default browser outlines (or worse, removing them entirely).
**Action:** Always add a brand-aligned `:focus-visible` to the global CSS reset so that every interactive element gets accessible keyboard focus outlines out-of-the-box, then adjust specific elements (like inputs) that have their own custom focus states.

## 2026-06-25 - Missing Visual Required Indicators on Custom Forms
**Learning:** Custom forms that use HTML5 `required` attributes often miss visual indicators (like asterisks), which leads to user friction because they cannot distinguish mandatory from optional fields until validation fails.
**Action:** Always verify that input labels visually communicate requirement status when the `required` attribute is present on the input field.


## 2026-07-03 - Custom Smooth Scrolling Breaks Native Focus Routing
**Learning:** When custom smooth scrolling is implemented using `e.preventDefault()`, it prevents the browser from updating the `document.activeElement` to the target fragment (e.g. `#services`), breaking keyboard navigation for screen reader and keyboard-only users.
**Action:** When overriding native anchor link behavior for smooth scrolling, explicitly manage focus by adding `tabindex="-1"` to the target element and programmatically calling `.focus({ preventScroll: true })`.
