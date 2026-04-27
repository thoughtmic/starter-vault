---
type: query
---

Orphan notes are notes nothing else links to. In a voice-captured vault this matters more than usual: speaking tends to produce islands — a thought, captured cleanly, that never gets wired into the rest of your thinking. Running this query once a week surfaces those islands so you can either link them in or archive them. Either move is better than letting them rot.

```dataview
TABLE file.ctime AS "Created", length(file.inlinks) AS "Inlinks"
FROM ""
WHERE length(file.inlinks) = 0
  AND !contains(file.folder, "Templates")
  AND !contains(file.folder, "Queries")
SORT file.ctime DESC
```
