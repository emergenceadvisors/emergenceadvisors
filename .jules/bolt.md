## 2026-06-17 - [Prevent Layout Thrashing in IntersectionObserver]
**Learning:** Calling `getBoundingClientRect()` inside an IntersectionObserver callback causes synchronous layout thrashing (reflow) on the main thread, negating the performance benefits of using IntersectionObserver instead of scroll events.
**Action:** Always rely on DOM order or `IntersectionObserverEntry.boundingClientRect` rather than manually calling `getBoundingClientRect()` dynamically inside the observer callback.

## 2024-06-28 - [DOM Update Optimization in IntersectionObserver]
**Learning:** High-frequency events like `IntersectionObserver` callbacks can trigger unnecessary DOM thrashing if DOM updates (e.g., modifying classes) are applied unconditionally on every invocation, even when the underlying state hasn't changed.
**Action:** Use a state variable (e.g., `currentActiveId`) to track the current state and only apply DOM mutations when the state actually transitions.

## 2026-06-18 - [Incomplete Data Structure Optimizations]
**Learning:** Instantiating a performance-optimized data structure (like an O(1) Map) does not yield benefits if the hot-path execution continues to use O(N) DOM iterations (like `NodeList.forEach`). This pattern was found in the `IntersectionObserver` callback for active navigation state.
**Action:** Always verify that optimized data structures are actually used in the intended execution path to ensure the theoretical performance gain is realized in practice.
