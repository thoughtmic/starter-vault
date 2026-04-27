---
type: query
---

Open loops are cognitive debt. If something is in your vault it should be doable, archived, or deleted — anything else is just noise that taxes you every time you open Obsidian. This view has two parts: unchecked tasks anywhere in the vault, and notes still tagged `#inbox` (meaning you captured them but haven't processed them yet). Work through both lists until they're short. A vault with zero open loops feels very different to live in.

## Unchecked tasks

```dataview
TASK
FROM ""
WHERE !completed
  AND !contains(file.folder, "Templates")
  AND !contains(file.folder, "Queries")
GROUP BY file.link
```

## Unprocessed inbox notes

```dataview
TABLE file.ctime AS "Captured"
FROM #inbox
WHERE !contains(file.folder, "Templates")
  AND !contains(file.folder, "Queries")
SORT file.ctime ASC
```
