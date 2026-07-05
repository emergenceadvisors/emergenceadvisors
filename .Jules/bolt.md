## 2026-06-29 - Replace fs.readFileSync with fs.promises.readFile\n**Learning:** Replaced synchronous fs.readFileSync with asynchronous fs.promises.readFile in an async test context to avoid blocking the event loop and improve performance.\n**Action:** Always favor async I/O in async contexts for test code and actual implementations.
## 2026-07-06 - [O(1) Map Lookup for Navigation State]
**Learning:** The application cached navigation DOM nodes in a Map to avoid querySelectors, but still iterated over the entire NodeList (O(n)) to update classes during scroll events, negating the performance benefit.
**Action:** Always fully utilize cached data structures (like Maps) for direct O(1) DOM node access rather than falling back to iteration when updating state.
