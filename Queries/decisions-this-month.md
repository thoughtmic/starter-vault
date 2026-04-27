---
type: query
---

This query lists every note tagged `#decision` created in the current month, newest first. Reading a month of decisions in one sitting is how you catch patterns you'd otherwise miss — the same justification recurring, the same option always losing, the same review date slipping. Individually each decision felt sound; together they tell a different story. Run this on the first of the month.

```dataview
TABLE file.ctime AS "Decided on"
FROM #decision
WHERE date(file.ctime).month = date(today).month
  AND date(file.ctime).year = date(today).year
SORT file.ctime DESC
```
