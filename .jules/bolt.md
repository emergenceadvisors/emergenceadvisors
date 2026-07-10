## 2026-06-17 - [Prevent Layout Thrashing in IntersectionObserver]
**Learning:** Calling `getBoundingClientRect()` inside an IntersectionObserver callback causes synchronous layout thrashing (reflow) on the main thread, negating the performance benefits of using IntersectionObserver instead of scroll events.
**Action:** Always rely on DOM order or `IntersectionObserverEntry.boundingClientRect` rather than manually calling `getBoundingClientRect()` dynamically inside the observer callback.

## 2024-06-28 - [DOM Update Optimization in IntersectionObserver]
**Learning:** High-frequency events like `IntersectionObserver` callbacks can trigger unnecessary DOM thrashing if DOM updates (e.g., modifying classes) are applied unconditionally on every invocation, even when the underlying state hasn't changed.
**Action:** Use a state variable (e.g., `currentActiveId`) to track the current state and only apply DOM mutations when the state actually transitions.

## 2024-07-10 - [O(1) Map Lookups for DOM Nodes]
**Learning:** Initializing an O(1) cache map (like `navMap`) for DOM nodes but failing to use it during high-frequency events (like an IntersectionObserver callback) negates its performance benefit and leads to unnecessary O(n) loops.
**Action:** Always ensure that pre-populated cache structures are actually utilized for lookups to replace O(n) iterations during performance-critical code paths.
