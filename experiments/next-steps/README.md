# Next steps — potential experiments

Ideas for future experiments. Nothing here has started, and nothing here
is numbered. When one of these becomes a real experiment, it moves out
of this folder and gets the next experiment number.

**Background:** Enterprise knowledge graphs define the rules first (an
ontology: what kinds of things exist and how they may connect), then data
must follow those rules. Most AI-built graphs today skip the rules and let
an LLM guess the connections, which leads to mistakes and contradictions
(see experiment 004).

## Ideas

1. **Rules-first graph** — build a small graph two ways: AI guessing
   connections freely vs. AI forced to follow defined rules. Show which
   makes fewer mistakes.
   Status: most likely next experiment. Plan: `plans/rules-first-graph.md`
2. **Let an AI agent ask the graph questions** — public graph data an AI
   assistant can query directly instead of reading documents.
   Status: idea only, no plan yet.
3. **Simple test, three ways** — same questions to normal search, an
   AI-guessed graph, and a rules-first graph; publish which answers best.
   Status: idea only, no plan yet.
4. **Keep the graph up to date** — notice when facts change or expire so
   the graph does not silently go stale.
   Status: idea only, no plan yet.
