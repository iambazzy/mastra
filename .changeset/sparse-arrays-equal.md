---
'@mastra/core': patch
---

Fixed `deepEqual` treating a sparse array as equal to a different dense array. Array elements are now compared by index and a hole no longer matches an explicit `undefined`, so the result no longer depends on which operand is sparse.
