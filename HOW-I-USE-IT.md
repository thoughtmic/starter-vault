# How to use this vault

A 10-minute read. After this, you'll know the whole system.

This isn't a methodology. It's the handful of habits that make a voice-capture vault feel like an ally instead of a transcript dump. Adapt it to your life; don't adopt it verbatim.

---

## The one-minute version

1. Capture everything into `Inbox/` using a type template (Voice Memo, Fleeting, Idea — whichever fits).
2. Everything new gets `#inbox`.
3. Friday for 7 minutes: review the week's inbox. For each note, either link it, move it to `Notes/`, archive it, or delete it. Remove the `#inbox` tag when done.
4. Use `Queries/open-loops.md` to see what's still pending. Use `Queries/decisions-this-month.md` to remember what you chose. Use `Queries/orphan-notes.md` to find islands.

That's the whole system. The rest of this doc explains why each part matters.

---

## Folder structure

```
Inbox/     ← new captures land here
Daily/     ← daily notes, one per day
Notes/     ← reviewed, linked, alive
Archive/   ← kept for reference, not active
Templates/ ← insert via Obsidian's Template plugin
Queries/   ← copy these into your daily note or a dashboard
```

Four content folders. Not forty. Not PARA. The minimum that lets you tell "I haven't looked at this yet" from "I've looked at it and it matters" from "I'm keeping it for reference."

**Why not more folders?** Because folders and tags are two axes of the same problem. If you use tags well, you don't need deep folder hierarchies. If you use folders well, you don't need many tags. Pick one. This vault picks tags — folders exist only to separate lifecycle state, not topic.

---

## The capture loop

**Step 1 — Capture.** Hit your dictation shortcut (⌥ Space if you're using ThoughtMic). Insert a template:

- **`Voice Memo`** — raw thought. No structure needed. Default for most captures.
- **`Fleeting Note`** — half-formed thought that deserves to exist but isn't ready for Notes/.
- **`Idea`** — an idea you want to evaluate later.
- **`Meeting` / `1-on-1` / `Decision` / `Retro`** — when you know the shape going in.
- **`Literature Note` / `Reading Note`** — when you're capturing something you read.
- **`Project`** — when you're starting a new project note that'll grow over time.
- **`Daily Note`** — one per day, holds the day's captures and actions.

Every template sets `#inbox` in its frontmatter automatically. Don't remove it at capture time — you haven't processed anything yet.

**Step 2 — Name it.** Give the note a title that'll be findable in 6 months, not one that makes sense only today. "Checkout redesign — move coupon field" beats "Tuesday thoughts."

**Step 3 — Drop it in `Inbox/`.** Or let Obsidian auto-place new notes there. The point: new captures have one destination.

---

## The Friday review (7 minutes)

This is the only ritual in the system and the one that makes everything else work.

Set a timer. Open `Inbox/`. For each note, do **one of four things:**

- **Promote to `Notes/`.** The note is useful. Remove `#inbox`, add at least one `[[wiki-link]]` to connect it to another note, move it out of Inbox.
- **Archive.** You don't want to throw it away, but it won't earn its keep in `Notes/`. Remove `#inbox`, add `#archive`, move to `Archive/`.
- **Delete.** Not every capture deserves to survive. Delete aggressively. Voice capture is cheap; that's the feature.
- **Leave it.** Still want to sit with it. Leave `#inbox` on it. Review again next Friday.

If you can't decide in 30 seconds, delete. You can always re-capture.

**Why Friday?** End-of-week has the right emotional frame — you can tell what mattered this week because the week is over. Sunday or Monday reviews get you thinking ahead instead of reviewing what was.

**7 minutes, not 70.** The moment the review becomes a bigger task than the capturing, the capturing stops. Keep it tight.

---

## Linking

The difference between a vault and a collection of notes is the linking. Two habits:

1. **Link during Friday review, not during capture.** During capture, you're thinking about the content. During review, you're thinking about the structure. Different cognitive modes.
2. **Link at least once when promoting out of Inbox.** A note with zero inbound links is an island. The orphan-notes query will surface these, but it's easier to link them in the moment than to excavate later.

Don't agonize. A weak link is better than no link. You can strengthen it next Friday.

---

## The three queries

Put these in your `Daily Note.md` template, a dashboard page, or anywhere you'll see them regularly.

**`Queries/open-loops.md`** — what's pending. Combines `#inbox` notes with unchecked `- [ ]` checkboxes anywhere in the vault. This is your "am I behind?" view.

**`Queries/decisions-this-month.md`** — what you chose this month. Monthly review fodder. Also catches "wait, did I already decide this?" moments.

**`Queries/orphan-notes.md`** — what's disconnected. Notes with zero inbound links that probably got dropped into `Notes/` without being linked. Run this once a month.

---

## When it breaks

**You've got 200 notes in `Inbox/` and haven't reviewed in weeks.** Bankrupt: move everything older than 2 weeks to `Archive/`, reset. Then do next Friday's review.

**You can't remember which tag to use.** Re-read `TAG-TAXONOMY.md`. If you genuinely need a new tag, add it to the taxonomy file AND create a template. Don't invent tags mid-flow.

**Your captures feel like a transcript, not notes.** Three knobs:
- Capture shorter. 30 seconds of speech, not 5 minutes.
- Shape at capture time. Speak in the template's sections ("context is X... decisions were Y... open questions are Z").
- Or: capture long, but trim during Friday review.

**You stop doing the Friday review.** The vault will degrade within a month. Either fix the review (move it to a time that sticks) or accept that you're building a transcript archive, not a second brain — and stop pretending.

---

## What this vault assumes

- You have Obsidian installed.
- You have the Templates core plugin enabled (Settings → Core plugins → Templates → ON).
- You have the Templates folder location set to `Templates/` (Settings → Core plugins → Templates → Template folder location).
- You have Dataview installed (Settings → Community plugins → Browse → Dataview → Install → Enable). The queries won't render without it.
- You're dictating. If you're not, most of this still works — just ignore the `#voice` tag.

That's it. 10 minutes. Go capture.
