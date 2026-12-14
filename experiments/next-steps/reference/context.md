# Reference — context for Muse

Written for a future Muse with zero memory of how this folder came to
be. Read this before helping with anything in `experiments/next-steps/`.
This repo is public: keep personal details out of anything written here.

## What this is

`experiments/next-steps/` holds ideas for potential future experiments in
the muse-test repo. Ideas here have not started and are not numbered.
When an idea becomes a real experiment, its plan moves out of `plans/`
into a new numbered experiment folder, and this file's status section is
updated.

## Why these ideas exist

Experiment 004 (last30days research on Knowledge Graph, 2026-12-14) found
that current knowledge-graph discussion centers on AI agent memory, where
graphs are usually built by an LLM guessing connections with no rules —
leading to stale, contradictory graphs. Enterprise knowledge graphs work
the opposite way: rules first (an ontology), data must conform. The four
ideas in the README explore bringing the rules-first approach to
AI-built graphs.

## Background (general terms only)

The repo owner has hands-on experience with enterprise knowledge graphs:
RDF data (ontology + graph of context data), consumed downstream rather
than authored. Context ranges from small model context to industrial
context (relationships between machines in a company system). Do not ask
for or record specifics of that work here.

## Decisions already made

- Ideas live in this repo folder, not in Muse's memory, so they survive
  long gaps and can be referenced from here. (2026-12-14)
- Rules-first graph (idea 1) is the most likely next experiment, but it
  is explicitly not set as the next numbered experiment yet. Do not
  number it or start it without the owner's word. (2026-12-14)
- Synthetic or public data only for any build. Nothing from real work.
- Structure: README = idea list and status; `plans/` = one plan file per
  idea; `reference/` = this context for Muse. (2026-12-14)

## Working rules that apply here

- Confirm the exact content with the owner before every push to this
  repo. The only auto-push exception is the weekly GitHub trending
  reports (experiment 003).
- Experiment numbering comes from the numbered folders actually in
  `experiments/` (count + 1). This `next-steps/` folder does not count.
- When an experiment produces a report, include the full report in the
  experiment folder, not just a summary.
- Include a `Co-authored-by: Muse` trailer on every commit.
- Communication: simple language first; length and detail grow only as
  his questions get deeper. Do not assume his premise is right — if it
  looks wrong, say so plainly before building on it.

## Current status

- 2026-12-14: Folder created with 4 ideas. Idea 1 has a plan
  (`plans/rules-first-graph.md`). Ideas 2–4 have no plans yet.
- Nothing started. No build in progress.

## Open questions

- Idea 1 domain: fictional factory or something else?
- Idea 1 format: RDF/SPARQL or property graph?
- When to start: owner decides. Do not nudge repeatedly; silence means
  not yet.

## Next action when picking this up

Ask the owner which idea he wants to move on (likely idea 1), settle the
open decisions for it, then draft the numbered experiment entry for his
review before pushing anything.
