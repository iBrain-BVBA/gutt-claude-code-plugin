---
name: memory-search
description: "Search organizational memory efficiently before any non-trivial task — an adaptive, relevance-gated first pass over the gutt knowledge graph, deepening only when needed. Use to recall prior decisions, lessons learned, past work, patterns, owners, or why something was done. Triggers on: previous, before, last time, decision, why did we, what do we know about, prior art, past work, lessons learned, have we done, did we already, history of, who worked on."
---

# Memory Search

How every agent should read the gutt knowledge graph: one strong first pass,
judged for relevance, deepened only when it falls short. This is the most-used
memory operation and the foundation skill — other memory skills
cross-reference it rather than restate it. Its job is to surface the answer as
fast as possible **when it exists**, and to say so plainly when it doesn't.

## Hard rules (non-negotiable — read first)

1. **One adaptive pass first.** Open with a single pass — `search_memory_nodes`
   and `search_memory_facts` in parallel, on your best phrasing. Never open with
   traversal, schema calls, or `fetch_lessons_learned`.
2. **Relevance gate.** Answer only from results that genuinely fit the question.
   If nothing on-topic comes back, say **"no relevant memory found"** — never
   assemble an answer out of loosely-matching distractors.
3. **Reformulate, don't paginate.** If the first pass is weak, **rephrase** the
   query and re-run nodes+facts (up to 2 more times, accumulating). Stop early
   if a rephrase returns essentially the same weak results. Never fetch page 2
   just because `has_more` is true — a different phrasing beats pagination.
   The identifier pair (rule 7) inverts this: a rephrase leaves the exact route
   and cannot stand in for a pair that came back empty — report that as its own
   finding, never with the near-miss keys a phrasing returned — and a pair with
   `has_more` is paged, because the route matches a term rather than ranking by
   meaning. A set question (rung 2, "Sets") is paged too, while pages stay on
   target.
4. **Summaries to find, sources to answer.** Node summaries, fact text and
   titles are compressed, merged across sources and sometimes stale: use them
   to locate the answer and to answer orientation questions ("what do we know
   about X", "who owns Y"). When the answer is a specific detail from a
   document, ticket or meeting — a version, date, status, reason, condition,
   list, setting or exact wording — open the source episode behind the best
   two or three matching facts (`get_episode` on ids from the fact's
   `episodes`) and answer from its text. Extraction drops detail, especially
   table cells and notes; the episode is the record.
5. **Count caps, not truncation.** No `summary_only` / `max_chars` parameter
   exists — bound context with `max_nodes` / `max_facts` / `last_n` and by
   choosing summary-shaped tools. Never invent a truncation flag.
6. **Bare tool names.** Call `search_memory_nodes` etc. by bare name; the
   `mcp__…__` prefix varies per install — use whatever your tool list surfaces.
7. **Identifier lane.** When the question carries an identifier — a prefix of
   up to ten characters, a hyphen and digits, whether the user typed it or you
   lifted it from the ticket, report or result in hand — call **both**
   `search_memory_nodes` and `search_memory_facts` with that identifier as the
   **entire** query and no `agent_id`, `center_node_id` or `center_on_user`. Any
   extra word, and any of those three, drops the call off the exact route and
   onto look-alike keys. One pair per identifier, first, and in addition to the
   phrasings — never instead of them. A list of items is not one question: a
   skill working through a slice says which of its keys get a pair, and when.
8. **Every part, current source.** Split a question into its asks and stop
   only when each is answered or shown absent; one answered part is not a
   finished search. When an ask is about the current state of one item — its
   status, version or a setting — and versions of the same page or ticket
   disagree, the newest version wins: compare `valid_at` / `reference_time`
   and the episode's own date, and treat the older fact or a node summary as
   superseded. An ask about an earlier date takes the version valid then.
   When different sources disagree on a decision or guidance, recency alone
   does not settle it: name both and hand the pair to `conflict-adjudication`,
   which weighs standing as well as timing. One item can have two nodes (a
   bare key and a titled one); the identifier pair returns both.
   When an ask names a kind of source — what the documentation says, what a
   ticket concluded, what a meeting decided — answer it from an episode of
   that kind; each episode's `source_description` says what it came from
   (a document, an issue, a meeting). Ticket discussions often paraphrase the
   documentation, so a ticket is not a substitute for it. If no episode in
   hand is of the named kind: search again in that source's own vocabulary
   (its likely title, the screen, feature or setting names) and open the
   episodes behind those facts; then try `get_episodes_for_entity` on the most
   specific node the ask is about (`last_n` 5) and keep the episodes of that
   kind. Still none → say that source was not reached, and only then answer
   from another kind, labelled as such.
9. **Decisions against the work: compare, then escalate.** When a question
   sets a recorded decision beside the work meant to carry it out — does the
   work match what was decided, which one holds, why doesn't X do Y, is X
   planned — finding both is not the answer; comparing them is. Check each
   decision term by term against the current scope of the item that carries
   it, read from the source, and report every term that is missing or
   contradicted. When the question starts from the work, the work's scope is
   only half the answer: search for decisions about that capability before
   answering, and compare the same way. Where a decision and later work
   disagree, report both sides and name who decides; never declare a winner
   on recency, or on the decision's say-so. The procedure is in "Decisions
   against the work".

## When to use

- Before any non-trivial task, to surface prior decisions, lessons, and context.
- To answer "have we done this / why did we / what do we know about X / who owns Y".

For **writing** memory see `memory-capture`; for **multi-hop traversal** see
`graph-traversal` (rung 3).

## The search ladder

### Rung 1 — the adaptive first pass (the workhorse)

**Identifier first (rule 7).** If the question carries one, run step 1's two calls
with the bare identifier as the whole query of both, before the phrasings — and
keep the phrasings: nodes return the item and the entities whose summaries name
it, facts return what it relates to, and only a phrasing reaches what was said
around it. An empty pair, or one with `has_more`, is rule 3's case, not a
reason to rephrase. Which shapes fire the exact route, and which spellings of a
key match, are in the tool reference.

1. Run **`search_memory_nodes(query, group_ids, max_nodes≈10)`** and
   **`search_memory_facts(query, group_ids, max_facts≈10)`** together on your best
   phrasing.
   Nodes give entity summaries ("what/who is X"); facts give the relationships
   and specific claims ("why / who decided / what's linked"). Most real
   questions need **both** — facts frequently carry the actual answer and rank
   it higher than the entity summary does.
2. **Judge the results against the question.** If the top few clearly answer
   every part (rule 8) → answer. For a detail answer, first read the source
   episode behind the facts you will rely on (rule 4) — usually one or two
   `get_episode` calls. This is the common, cheap case.
3. **If weak, or a part is still open** → **reformulate** — different wording,
   synonyms, a more specific angle, one query per open part — and re-run
   nodes+facts. Identifiers the first pass surfaced (ticket keys, version
   numbers, component or object codes) get their own pair (rule 7): they reach
   what a phrasing cannot. Repeat at most twice; stop as soon as a rephrase
   adds nothing new. Accumulate across phrasings; the best phrasing is often
   not the first.
4. **Relevance gate before answering:** cite only genuinely on-topic results.
   If after reformulating nothing fits, report "no relevant memory found"
   rather than stretching a distractor into an answer.

Skip `fetch_lessons_learned` in rung 1 — Lesson entities are also nodes, so
`search_memory_nodes` already surfaces them. Reach for it only when the task is
explicitly about lessons/pitfalls, where its `guidance` / `outcome` structure
is worth a dedicated call.

### Rung 2 — narrow with filters (only if rung 1 left a gap)

Introspect types with `get_available_schemas` / `get_schema` (v2.0 — skip if
hidden), then refine:

- Entities: `search_memory_nodes(entity="<Label>", center_node_id=<id>)`.
- Relationships: `search_memory_facts(edge_type="<TYPE>", center_node_id=<id>)`.
- Time-bound: `search_memory_facts(created_after=…, created_before=…)` —
  current-valid is the default; `include_invalidated=true` only for history.
- To scope facts to a person/agent, pivot via `center_node_id` from an
  already-scoped node (`search_memory_facts` has no `agent_id`).
- **Sets** ("which / all / how many X in a component, release, status or
  period"): semantic search ranks look-alikes, so anchor instead. Find the node
  that defines the set (the component, release or status), then run
  `search_memory_facts(edge_type=<TYPE>, center_node_id=<anchor>, max_facts≈20)`
  — `get_schema` names the types, e.g. a component via `AFFECTS`, a release via
  `PART_OF`, a status via `HAS_STATUS` — and page with `offset` while results
  stay on target. Check each candidate with its identifier pair. There is no
  field filter, so say when the set may be incomplete.

### Rung 3 — deep traversal (hand off)

Multi-hop paths and full neighborhoods — `find_path`, `get_node_edges`,
walking edges — belong to the **`graph-traversal` skill**. Cross-reference it;
do not inline traversal here. Those nav tools
are **unbounded** (no pagination, no validity filter) — one more reason to let
that skill own them.

## Decisions against the work

A decision says what should happen; a ticket, release plan or page says what is
being done. Questions that set the two side by side fail in two ways: the answer
pairs them by topic and never compares their terms, or it finds a disagreement
and picks a side. Rule 9 guards against both.

**Check scope, term by term.** For each decision in play:

1. **Split it into terms** — each capability it requires or excludes, the
   release or date, the licence or packaging, the platform or owner it names.
2. **Find the item that carries it.** Search the decision's own nouns (the
   feature, product or release it names) and run the identifier pair (rule 7)
   on every key the decision or its facts mention. An item that shares the
   topic is a candidate, not yet a match.
3. **Read the item's current scope from the source** (rule 4): description and
   acceptance criteria, fix version, status and its latest changes. Use the
   tracker itself when one is connected; otherwise the item's newest episode.
4. **Report each term** as _covered_ (quote the scope that carries it),
   _missing_ (no item found — say which searches showed that, and call it "not
   tracked" only when the tracker itself was searched; from memory alone it is
   "not found in memory"), or _contradicted_ (quote both wordings). A page or
   plan that still states what the decision replaced is contradicted too. Call
   it out of date only when that wording predates the decision; wording written
   after it is later work that disagrees, handled as below, and when the history
   can't tell which, say so. Never count a term as covered because the topics
   match.

Run it in the other direction when the question starts from the work — "why
doesn't X do Y?", "is Y planned?". The item's scope answers what it does; then
search for decisions about the same capability (its name with decided, agreed,
planned or required) and compare as above. An exclusion in a ticket is half the
answer while a decision asks for the opposite.

**When they disagree, escalate — don't arbitrate.** Work that moves after a
decision — created, scheduled, assigned, handed to a team, progressed or
re-scoped — records that someone moved the work, not that the decision was
reversed; and a decision does not make later work wrong on its own say-so.
Neither date settles it, and neither does a later item naming the decision it
replaces: that shows the two collide, not that its author could overrule it.
One side is current only when the record shows the later side comes from the
decision's owner or someone with at least equal standing over that scope.
Otherwise the answer:

- reports both sides with their dates, authors and cited records;
- says the records conflict and neither is final yet — it presents neither side
  as the one in force, and neither as stale or as backlog noise;
- names who decides — the decision's owner, or whoever holds standing over that
  scope, traced from the records (say if the trace is circumstantial) — and
  what to put in front of them;
- says what follows until then (for example, commit to no one either way)
  without presupposing the outcome.

When the question asks which side holds, or what to do about the
disagreement, hand the pair to `conflict-adjudication` for the standing check
and answer from its verdict. When it only asks where decisions and work
differ, report each mismatch as above without a full adjudication.

## Summaries and sources

The three summary surfaces — read these first, to find where the answer is:

- **node `summary`** — from `search_memory_nodes`.
- **lesson `summary` / `context_summary`** — from `fetch_lessons_learned`
  (`context_summary` is often empty for edge-derived lessons; `summary` is the
  dependable field).
- **result `title`** — from the OpenAI-compatible `search`, when present.

Then read the source for any detail answer (rule 4). The targeted read is
`get_episode(id=…)` on an id from a fact's `episodes` list: one body, the one that
produced the fact. When a fact lists several episodes, they may be versions of
one page or ticket, or different sources backing the same fact. Pick the ones
that match the question's source and time range; among versions of one source,
read the newest first, or the one valid at the date asked about. If it lacks the
detail, open another supporting episode: an older or different source may hold
the reason or condition a newer one only repeats. The list
endpoints (`get_episodes`, `get_episodes_for_entity`) return the **full body
of every item**, so page small (`last_n`) and call them **last**. Cite what the
episode's `source_description` names (page id or title, issue key), not
internal node or fact ids. There is no server-side episode-summary retrieval;
the two-step read is a reading discipline, not a tool flag.

## Degradation

Probe with ToolSearch before assuming a tool exists. Visibility is gated in two
**independent** ways — a tool shows only if its **version** ≤ the install's
`ENABLED_TOOL_VERSIONS` _and_ its **tag** is in the `TOOL_PROFILE` (see
`references/tools.md` for the full map).

- **Rung 1 always works:** `search_memory_nodes` and `search_memory_facts` are
  `core`-tagged and v1.0 — present under any profile.
- **Hideable:** schema introspection and traversal (`navigation` / `schema`
  tags, v2.0) and the `search` / `fetch` pair (v3.0) — each can drop out by
  version _or_ by profile (e.g. `agent-lite` omits `navigation` even at v2.0).

If those are hidden: stay on rung 1 and its reformulation loop, skip schema
introspection, drop the `search` titles surface. If the memory server is absent
entirely: state the degradation in one line and proceed — never stall.

## References

- `references/tools.md` — exact per-tool parameters, return shapes, version
  tiers, scoping behavior, and the identifier route's contract: which shapes
  fire it, which spellings of a key match, which near-miss keys do not, and
  what an empty page proves at each offset.
