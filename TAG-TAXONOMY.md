# Tag taxonomy

A flat tag system that holds up when you're dictating at 11pm.

The problem with most Obsidian tag systems: they're hierarchical (`#work/meetings/1on1s/priya-2024-q3`) and they demand precision you don't have when you're speaking. You start strong, cave within two weeks, and end up with a mix of nested and flat tags that queries can't reason about.

This taxonomy picks a different trade-off: **flat, short, memorable, and small enough to remember without a cheat sheet.** Fewer tags, used more often, across a longer time window, is more useful than a lot of tags used inconsistently.

---

## The full list

### Status (where is this note in its lifecycle?)

| Tag | When to use |
|---|---|
| `#inbox` | Just captured. Hasn't been reviewed, linked, or tagged with a type yet. |
| `#archive` | Done with it, but don't want to delete. Excluded from most queries. |
| *(no status tag)* | Reviewed, linked, part of the working vault. This is the default. |

Three states. That's it. A note either needs attention (`#inbox`), is dead but preserved (`#archive`), or is alive and useful (no status tag).

### Source (how did this note get here?)

| Tag | When to use |
|---|---|
| `#voice` | The note came from dictation. Keep it — useful for seeing how your spoken thinking differs from typed thinking. |

That's the only source tag. If it's typed, no tag. Resist adding `#typed`, `#imported`, `#web-clipper`, etc. — the source-of-truth is the note itself; overspecifying source tags is noise.

### Type (what kind of note is this?)

One type tag per note. Pick the best fit; don't double-type.

| Tag | What it marks |
|---|---|
| `#voice-memo` | Raw captured thought. The rawest form — hasn't been shaped into anything yet. |
| `#daily` | A daily note. |
| `#meeting` | Notes from a meeting (any context). |
| `#project` | A long-lived project note that grows over time. |
| `#fleeting` | A half-formed thought you want to keep but haven't developed. Zettelkasten term. |
| `#literature` | A note in your own words about something you read/watched. Zettelkasten term. |
| `#decision` | A decision and its context. |
| `#1on1` | 1:1 meeting notes with a specific person. |
| `#retro` | A retrospective — personal or team. |
| `#idea` | An unevaluated idea worth capturing. |
| `#reading` | A "big ideas from this book/article" note. Distinct from `#literature`. |

Eleven type tags, each corresponding to one template in `Templates/`. If you invent a twelfth type, update the template set too — don't let your tag vocabulary drift from your template vocabulary.

### Optional: life area

Some people want `#work` vs. `#personal` as a top-level cut. Two tags, nothing deeper. If you use them, apply them consistently — half-tagged is worse than no tagging.

| Tag | When to use |
|---|---|
| `#work` | Work-related note. |
| `#personal` | Personal note. |

**Recommendation: skip these for the first month.** See if you actually query by life area. Most people don't.

---

## The rules

1. **Tags are flat.** No `#project/active/q2`. The moment you start nesting, the system degrades — you can't remember the nesting, and you end up inventing variants.

2. **One type tag per note.** A `#meeting` can have actions inside it — it doesn't need to also be tagged `#action`. Use checkboxes for actions, not tags.

3. **`#inbox` is non-negotiable.** Every new note gets `#inbox`. You remove it when you've processed the note (linked it, tagged it, confirmed it's useful). This is the feedback loop that keeps the vault from turning into a graveyard.

4. **Tag vocabulary is closed, not open.** Resist inventing new tags mid-flow. If you genuinely need a new type, add it to this file AND create a template for it. If it doesn't warrant a template, it doesn't warrant a tag.

5. **Dictated tags are lowercase, no punctuation.** Voice dictation will break on `#project-management` or `#1-on-1`. That's why `#1on1` and `#voice-memo` (hyphenless versions are dictation-fragile — tested).

---

## Why this taxonomy exists

Voice capture generates a lot of notes fast. The failure mode isn't "I couldn't capture" — it's "I captured a hundred notes this week and I can't find any of them." A flat taxonomy with a small closed vocabulary and a strict `#inbox → reviewed` loop is the difference between a living vault and a transcript graveyard.

If you find yourself wanting to extend this taxonomy in the first month, don't. Use it as-is, hit the pain points, and *then* extend — you'll extend to fit the problem rather than to pre-empt it.
