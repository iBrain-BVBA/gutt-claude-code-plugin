---
name: conflict-adjudication
description: "Work out what to do when two memories disagree — both stored, one stored and one about to be written, or a decision and the work meant to carry it out. Given one specific pair, gather the evidence — who asserted each, what standing that carries, whether the two even apply to the same thing — then recommend exactly one of supersede, coexist, or escalate, or report that the pair doesn't qualify, with the evidence cited. Read-only: it never rewrites or removes memory. Triggers on: these two memories disagree, which decision wins, conflicting decisions, contradicting lessons, does the old decision still beat the new one, supersede or keep both, which of these two has authority, resolve this conflict, which one holds, the ticket contradicts the decision."
---

# Conflict Adjudication

Two memories say incompatible things. This skill decides what to recommend about
them: retire the older one, let both stand, or put it in front of a human.

A **memory** here is one stored entity — a decision, a lesson, a working
agreement — read through its summary and traced back to the episodes it came
from. The relationships around it are evidence _about_ it, not the thing being
judged.

It runs on **one pair you already hold** — typically because a capture path
searched before writing and turned up something that contradicts what was about
to be stored, or because a reader noticed two stored memories disagree. So the
pair arrives in one of two shapes: **two stored memories**, or **one stored
memory and one candidate** — content not yet written, whether a claim being
made live or a queued draft carrying its own provenance. A candidate is
adjudicated like any other side; only where its evidence comes from differs.
A side can also be **the state of a piece of work** — a ticket's scope, status,
assignment or schedule, read from the tracker or from the item's newest
episode — set against a decision it was meant to carry out, or one it runs
against. That pair reaches this skill when someone asks whether the work
matches the decision, or which of the two holds.

The evidence is the organization itself: who or what asserted each memory, what
standing that carries, and whether the two apply to the same thing. It is
extracted from whatever happened to be ingested, so it is uneven — most of this
skill is about knowing when it is good enough to act on.

## Hard rules (non-negotiable — read first)

1. **A pair comes in — never go hunting for one.** Two specific memories, one
   recommendation. This skill does not sweep the graph looking for
   contradictions; "find all the conflicts" is a different job and not this one.
   With no pair in hand, ask which two memories are in question and stop — and
   when the question is really whether a single memory is still current, with
   no second memory in play, hand it to `graph-traversal`.

2. **Recommend, never act.** Name what should happen and why — the caller
   decides and writes. Never call a delete tool, never write a correcting
   memory, and never describe a memory as "superseded" in the past tense. It
   isn't, until someone acts on the recommendation.

3. **Escalating is the honest default.** `supersede` and `coexist` have to be
   earned from evidence; `escalate` is where you land when they aren't. (A pair
   that fails rule 4 exits before any of this applies.) Plenty of real pairs
   escalate, and that is a correct outcome, not a failure — a well-evidenced "a
   human should look at this, here's why" is the product. Never manufacture
   confidence the evidence doesn't support.

4. **Check both memories are real, settled, and ours.** Before weighing
   anything, read both summaries and trace each back to its source. The question
   is whether the memory records something this organization actually decided.
   Discard the pair if either side fails that:
   - **not real** — the test is whether the _decision_ is invented, not whether
     the _telling_ is polished. A rehearsed demo recounting something that
     genuinely happened is real; an illustration built to make a point is not,
     however earnestly it is told. Invented material arrives in the exact
     vocabulary of a genuine conflict, so surface wording won't tell you. The
     source will;
   - **not ours** — someone else's practice recounted in our records stays
     theirs, however it reached us and whoever repeated it. Where the graph
     holds work done with clients and partners, "ours" has to be named rather
     than assumed: fix which organization each side belongs to, and only
     adjudicate a pair sitting inside the same one;
   - **not settled** — an intention, an option, or a proposal is not a position
     in force. Weigh follow-through over phrasing though: something the team
     visibly acted on is a real position whatever tense it was recorded in.
     Judge by the traces it left, not by how long it lasted — a call meant from
     the outset to cover one task or one sprint was still settled, for exactly
     that reach. A work item that was scheduled, assigned, handed to a team or
     progressed is settled for its own scope, so a decision paired with it
     passes this check. Whether whoever moved it had standing over the
     decision is rung 2's question, not this one.

   For a **candidate** side there is no stored source to trace — judge the same
   three checks on the assertion itself: settled only if a position is being
   stated rather than an option floated, ours if asserted for this
   organization, real unless it is illustration. The stored side still gets the
   full trace.

   Judge by the primary source, not by everything attached. A memory whose
   sources include material that merely _re-cites_ it is still real — the
   re-citation is weak corroboration, not grounds to discard.

   Discarding is an exit from the rubric, not a rung inside it. Report
   `no adjudication`, name which side failed and why, and cite the source that
   shows it. Don't reach for `escalate` instead — there is nothing here for a
   human to decide.

5. **Never read a relationship's direction from `get_node_edges`.** It puts the
   node you asked about in the source slot every time, whichever way the
   relationship actually points, so anything pointing inward comes back
   reversed — and the tell is that every result names your own query as the
   source. Confirm with `get_entity_edge` on the edge's id, or an uncentered
   `search_memory_facts`. Direction is the entire content of a reporting line;
   reversed, it inverts the hierarchy you are about to reason from.

6. **Weigh corroboration, not single mentions.** An attribute asserted in one
   source is a passing mention; the same one across several is evidence. Check
   how many sources back each fact and prefer the well-corroborated reading.
   Extraction attaches attributes from mere mention — being described as
   seeking, discussing, or dealing with something can attach it as though held —
   so a lone assertion often reflects the sentence it came from rather than a
   fact about the person. Corroboration is the most reliable signal available
   here, ahead of dates, which are frequently absent. Count independent
   _sources_, not assertions — one event re-cited across document versions,
   re-ingested by a pipeline, or split across duplicate nodes still corroborates
   once, so check whether two supporting facts trace back to the same origin
   before counting them as two. And it counts only _after_ rule 4: retellings of
   one rehearsed source are a single assertion however many sittings they span.

## What to gather

Four things, for each side of the pair. Any of them may be missing — say so and
carry on; partial evidence is normal and is itself an input to the verdict.

| Evidence     | What you're after                 | How                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------ | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scope**    | What each memory applies to       | A scope relationship where one exists — often none does; then triangulate from what the memory was produced by or attached to, and say which route you relied on                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Author**   | Who or what asserted it           | Trace the memory to its source. That may be a person speaking, a person writing directly, a record imported from another system, or an automated pass with nobody behind it. Where the source names no one, attribute it to whoever owned the session or record and say the attribution is circumstantial                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **Standing** | What authority the author carries | Where the author is a person: their role, reporting lines, and which teams they belong to — the last matters on its own, since two people can hold the same role while only one sits inside the group the memory governs. Direction per rule 5, corroboration per rule 6. Filter by relationship type — an unfiltered pull on a well-connected person can exceed the tool's output limit and fail. Where no person is behind it, standing belongs to whoever stands behind the source record; if that can't be traced, standing is **unavailable, not zero**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **Timing**   | When each became true             | Take it from the episodes behind each memory: an episode carries `valid_at` — when the content actually happened — alongside `created_at`, when it was ingested. Both are always present there; prefer `valid_at`, which can precede ingestion by hours or by years. Where the two land within seconds of each other, suspect the source had no date of its own and the field was filled from ingestion — but that costs you _precision_, not _ordering_: two sides from separately-named sources days apart are still ordered, even when neither timestamp is exact. The memory entity carries only `created_at`, its ingestion time — never `valid_at` — so never date it from the entity. Relationships carry validity too, and unlike episodes theirs can end — for _dating_ that end, read `invalid_at`, when the fact stopped being true, rather than `expired_at`, which only records when that was noticed. An end field being set means the relationship has an end, not that it has already passed — compare `invalid_at` to now, since a future `invalid_at` records a scheduled end still in force |

**A candidate side is evidenced from its assertion, not the graph.** Its author
is whoever is asserting it — read from the live session or from the provenance
the draft carries, no graph trace to run. Its timing is when it was asserted,
often simply now; its scope is what the assertion applies it to. Standing for
that author is still gathered from the graph like anyone else's. Say in the
output that one side is a candidate: its evidence is first-hand, but its claim
carries no corroboration yet — under rule 6 it is exactly one source.

**A work-item side is evidenced from the item's record.** Its scope is the
item's description, acceptance criteria and target release. Its timing is the
date of the change that put it at odds with the decision — created, re-scoped,
scheduled, assigned or moved — from the change history, not the item's last
update. Its author is whoever made that change, not the reporter by default.
Standing is that person's, and only over what they changed: assigning, moving
or progressing an item shows authority over the flow of the work, not over the
scope the decision settled, unless the record shows the decision's owner
signing it off. With no change history in reach, the author is unknown and
standing is unavailable.

**Standing is historical — who held it when the memory was asserted, not who
holds it now.** Roles lapse, and a fact search returns only what is valid today,
so left alone you will weigh an old memory against present-day authority. Where
the two are far enough apart for that to matter, ask as of the date in question
(`valid_at_time`), or include superseded relationships (`include_invalidated`).
The same trap sits under rule 5's confirmation step when it runs through a
fact search: a lapsed relationship vanishes from the results, which reads as
"no such relationship" rather than "not anymore" — while `get_entity_edge` by
id returns it regardless, end dates visible.

**A memory can hold more than one story.** A long-lived one accumulates strands
— a proposal that was rejected, a practice that took hold later, an unrelated
aside. Rule 4 removes the strands that aren't ours; it doesn't choose among the
ones that are. Take the memory's current summary as what it now claims, since
that is what a reader is shown — but read its other fields too, because the
operative claim sometimes sits in a rationale or similar attribute while the
summary has drifted onto something else. Then say which other strands you found
and why they don't change the call. A scope fanning out across many unrelated
targets is the signature to watch for.

**Match on a relationship's shape, not just its name.** The extractor may name a
relationship anything, but entity types are a fixed set — so search wider than
the exact name, then keep what has the right kind of thing at each end. An
invented synonym still carries real evidence; a relationship whose endpoints are
the wrong shape isn't the one it claims to be, whatever it's called.

**Before comparing two people, make sure each is _one_ person.** The same
colleague often exists as several nodes holding different facts, and the
well-connected people most likely to be either side of a conflict are worst
affected. A shared _real_ email settles it, and a differing real one separates
two people a name collision has merged. Where two real-looking addresses
disagree — an old domain and a new one, internal and customer-facing — settle it
by corroboration rather than concluding they're different people. With nothing
real to compare, say the identity is unresolved rather than guessing.

**A required field gets filled whether or not the answer is known.** Email is
one instance: because the field is mandatory, absent ones arrive as obvious
markers, as markers grafted onto a name, or as stand-ins that look entirely
valid — so two matching fillers are not a match, and any address that doesn't
identify a specific person is no email at all. The same caution covers every
attribute the schema demands. A tag recording whether a memory came from a
person or an agent is the extractor's guess, not captured provenance, and loses
to the source whenever the two disagree. The _optional_ fields are the honest
ones: absent when unknown rather than invented.

Two failures mislead: a node lookup by raw id can report as forbidden when the
record is fine — retry with the readable id before concluding anything — and bulk
fetches of a memory's sources can exceed output limits, and not only on heavily
connected items — quite ordinary ones do it — so reach them through a
specific fact instead.

## Reaching a verdict

An order of consideration, not a formula — every rung needs judgment, and the
evidence differs every time.

1. **Scope first — do these even collide?** Different targets, different
   subjects, or different altitude (a general practice and one local variation
   of it), and there is nothing to resolve: **coexist**. Watch the first of
   those — two sides can contradict each other flatly on the same subject and
   still not collide, because each governs something different and neither
   reaches the other's ground. This is the cheapest question and its evidence
   is the most reliable, so ask it first. Scope targets vary in kind and in
   granularity, so normalize before concluding two differ.

   **A memory's phrasing is not evidence of its scope.** Guidance gets written
   as a universal law however narrowly it was actually captured — "always do X"
   may have been decided about one handler on one ticket. Normalize using what
   the memory was produced by, never the grammatical reach of its wording.
   Scope also drifts: a memory born narrow can be stretched wider by later
   sources, so check when the breadth arrived, not just that it's there.

   Two checks keep this honest. Ask _why_ there is no collision: a conflict that
   never existed and one already settled elsewhere both end in `coexist`, but
   the human reading it needs to know which. And when the narrower memory looks
   like a local variation, ask whether it reads as a **deliberate exception** or
   as someone **correcting a general misunderstanding** — the first genuinely
   coexists, the second is a supersede wearing a narrow scope. Where a
   correcting source names outright what it overrides, that naming outranks a
   narrower reading you reconstruct yourself.

   A decision that requires something and work that leaves it out collide on
   the same scope, and so do a decision that excludes something and work that
   schedules or progresses it — unless the record puts the work outside the
   decision's reach (a spike the decision allowed, a different product or
   release). Work that does what the decision says doesn't collide with it.

2. **Then weigh standing and timing together.** Hold both: who had the standing
   to make this call, and which came later.
   - **Pointing the same way** — the later memory also carries at least equal
     standing: **supersede**. This is the clean case.
   - **Pointing opposite ways** — the later memory comes from someone with less
     standing than the earlier one: **escalate**. Do not let recency quietly
     override authority; a newer memory from a more junior source is exactly the
     case a human should see. Say plainly which way each signal pointed.
   - **Equal standing on both sides** — the same author reversing themselves, or
     two peers — leaves timing to decide it alone: **supersede**, saying that
     standing was neutral rather than absent.
   - **One signal missing entirely, the other clear and well-corroborated** — it
     may carry the verdict alone. Say which one you leaned on, and that the
     other was unavailable rather than weighed. Not when the missing signal is
     the later side's standing against a decision: later work whose author's
     standing over the decision can't be shown is the opposite-ways case —
     **escalate** — and so is the reverse, an earlier decision being read as
     settling work whose later author may have had the standing to change it.

3. **Escalate on unreliable evidence — not merely thin evidence.** Absent
   evidence can be worked around, as rung 2's last case shows; evidence that is
   present but untrustworthy can't. Escalate when a signal misleads: standing
   resting on a single uncorroborated mention, contradictory reporting lines, or
   an author you can name but can't pin to one identity — that last is neither
   absent nor false but unattributable, and counts as unreliable. Escalate too
   when too little remains to stand on: no recoverable author on either side, or
   no usable date — where neither side's episodes carry a `valid_at` you trust,
   ingestion times are all that's left, and one ingestion pass lands them
   microseconds apart, saying nothing about which came first. Name the specific
   gap, so the human knows what to supply.

Retiring a memory is not a delete — no tool removes one. But nothing marks it
retired either: only relationships carry an end date, and a memory that absorbs
a correction has its summary rewritten in place rather than kept beside the new
one. What survives is the dated episode history behind it. Say so whenever you
recommend `supersede`, so nobody expects a tombstone that won't be there.

Because that history is all that survives, it is worth making the correction
part of it explicitly: the approved write should name the superseded side's
episodes as its `previous_episodes` (`memory-capture` rule 7). It is the nearest
thing to a link between the two that the graph will hold — a correction episode
that names what it corrects, rather than a fresh claim that happens to arrive
later. That is why the handback carries episode ids and not only node ids.

## What to hand back

One verdict, and the evidence behind it. The consumer renders this for a human,
so the evidence has to stand on its own:

- **verdict** — exactly one of `supersede`, `coexist`, `escalate`,
  `no adjudication`. The first three are the rubric's; `no adjudication` is the
  reality gate's exit and never comes from the rubric at all
- **pair** — both sides, each with a one-line statement of what it claims: a
  stored memory by readable node id; a not-yet-written side as
  `candidate (unwritten)`; a work item read from the tracker by its key or
  link, plus its node id when the graph holds one
- **for `supersede`** — which one is superseded and which replaces it, plus the
  superseded side's **episode** ids when memory holds it, so the approved
  correction can chain to them without re-running your search. When the
  superseded side is a work item, also name the change the item needs: that
  correction is made in the tracker, whether or not memory holds a copy of the
  item. Where the losing memory bundles several claims and only one is
  contested, say so: name the claim that falls, and state that the rest stand
  unadjudicated so nobody retires the whole memory over one line of it
- **for `coexist`** — why there is no collision: a conflict that never existed,
  or one already settled elsewhere; and where the narrower side is a local
  variation, that it was judged a deliberate exception rather than a correction
- **for `no adjudication`** — which side failed, or both when they fail together
  off shared sources; which of rule 4's three checks it failed; and the source
  that shows it. This stands in for **reasoning**, since no rung ran
- **reasoning** — which rung decided it, and which signals pointed where
- **evidence** — every fact leaned on, cited: nodes by readable id, tracker
  items by key, edges and sources by their own ids, with dates on anything
  time-sensitive
- **gaps** — what was missing, unverifiable, or contradictory. Required on
  `escalate`, and worth stating on the rest
- **decider** — required on `escalate`: who should settle it, being the person
  or role with standing over the contested scope (usually the earlier
  decision's owner), traced from the records, with the trace called
  circumstantial where it is; and what to put in front of them

Never present a verdict without its evidence — an unsupported recommendation is
worse than an escalation.

When the caller is answering a person's question — "which one holds?" — an
`escalate` is rendered as both sides, the statement that neither is final yet,
and the decider. It never opens with one side as the answer, however the
evidence leans; the leaning goes in the reasoning, labelled as such.

## Degradation

Needs the memory read tools; the navigation ones are separately gated and may be
absent. Probe with ToolSearch rather than assume, and call every tool by its
bare name — the `mcp__…__` prefix varies per install.

Without navigation you keep search but lose reliable relationship walking: scope
and authorship usually survive, standing rarely does. Gather what you can, then
apply rule 3 as written and note that the org evidence was unavailable — never
downgrade to guessing at authority. Never stall.

## References

- Finding the entry memories: `memory-search`. Walking their relationships,
  including the stale-edge and hub-node hazards: `graph-traversal`.
- Writing a correction once a human has approved one: `memory-capture`.
- Tool parameters, return shapes, and gating — the memory tool reference in
  `memory-search` (`references/tools.md`). Single source; not restated here.
