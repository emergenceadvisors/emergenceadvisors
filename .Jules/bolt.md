## 2026-06-29 - Replace fs.readFileSync with fs.promises.readFile\n**Learning:** Replaced synchronous fs.readFileSync with asynchronous fs.promises.readFile in an async test context to avoid blocking the event loop and improve performance.\n**Action:** Always favor async I/O in async contexts for test code and actual implementations.

## 2026-07-04 - [O(1) Map Lookups in High-Frequency Callbacks]
**Learning:** While caching DOM nodes prevents expensive `querySelector` calls, iterating over a cached NodeList in high-frequency events like `IntersectionObserver` callbacks is still an O(N) operation. For true performance optimization, an ES6 Map should be used to enable direct O(1) access to specific elements, eliminating the loop entirely.
**Action:** When updating a specific element from a list based on an ID or key during a high-frequency event, pre-build a Map of key-to-element pairs to replace O(N) iteration with O(1) lookups.
