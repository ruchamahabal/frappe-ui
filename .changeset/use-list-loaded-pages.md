---
'frappe-ui': patch
---

useList: after `next()`, a reload or the fetch after `insert`, `setValue` or `delete` no longer adds the last page to `data` a second time. It loads all loaded pages again in one request. When `filters` or `orderBy` change, the list starts again from its first page, where it mixed rows of the old and the new query before. `previous()` no longer adds a page that `data` already holds.
