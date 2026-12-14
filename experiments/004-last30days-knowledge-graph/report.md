# Knowledge Graph — last 30 days (2026-11-14 to 2026-12-14)

Short version: almost nobody is talking about knowledge graphs the old
enterprise way anymore. The whole conversation has moved to **agent
memory** — and the loudest signal this month is people pushing back on
whether graphs are even the right tool for it.

## 1. Knowledge graphs = agent memory now

Across Reddit, Threads, Instagram, and GitHub, the dominant use is giving
AI agents a memory they can query: facts, decisions, and how they connect.
The most-liked post found was a Threads demo of a visible memory graph
(320 likes) — one commenter: "a memory graph you can actually see beats a
black box agent every time"
(https://www.threads.com/@growthflo/post/Dfwq9z4gO7l). On the shipping
side: Graphiti (Zep's temporal knowledge-graph framework) hit its 1.0
release candidate Dec 9, Cognee iterated rapidly all month, basic-memory
shipped v1.1, and AWS open-sourced a Neptune-based agent memory server.
Even Neo4j's pitch is now "context graphs" for agents.

## 2. The backlash: simpler might beat fancier

The biggest developer discussion in the window was a Hacker News thread,
"The bitter lesson for agent memory" (~560 points, 176 comments), arguing
plain SQL + full-text search over raw logs matches or beats specialized
memory systems. Commenters mostly reported turning auto-memory *off*
because stale memories hurt their work — HN user mr_roboto: "I've found
the built in method in Claude is a disaster. I make the only memory a rule
that there are no memories allowed."
(https://news.ycombinator.com/item?id=50779419) Meanwhile hindsight —
which markets itself as fixing the shortcomings of "RAG and knowledge
graph" — gained ~7,100 stars in a week
(https://github.com/hindsightai/hindsight). And Microsoft's GraphRAG, the
project that kicked off the GraphRAG wave, is now officially in
maintenance mode: no new features, no new PRs
(https://github.com/microsoft/graphrag).

## 3. When graphs actually win

The fair-minded takes converge on one rule: graphs earn their keep only
when questions depend on relationships. A DEV Community test found graph
retrieval went 3/3 on two-hop questions where vector search went 1/3, but
tied on simple ones — "The graph didn't make the model smarter. It made
the retriever return the evidence"
(https://dev.to/kapilanspec/is-graphrag-worth-it-a-70-line-test-for-when-graph-retrieval-beats-vector-rag-36g4).
Same conclusion on LinkedIn: "GraphRAG starts to shine when the answer
depends on structure" — and it shouldn't be a default upgrade
(https://www.linkedin.com/posts/savasiliev_rag-vs-graphrag-vs-kag-a-graph-practitioner-activity-7530642722815143937-N01T).

## 4. The real problem is staleness, not extraction

The recurring worry everywhere: what happens when the graph is wrong or
out of date? The Threads demo's top counterpoint: "what happens when the
graph goes stale? Does it ask u, or just guess?" Reddit discussion of a
new open-source Agentic GraphRAG focused almost entirely on flagging
decisions when source documents change. Research is moving the same way —
EMERGE, a NeurIPS 2026 benchmark, tests *updating* knowledge graphs
(including deprecating outdated facts), not just building them. Vendors
are responding too: Graphwise's GraphRAG 2.0 (Dec 2) leads with quality
measurement before deployment, and LightRAG added guardrails that refuse
to start if your embedding model changed under an existing graph.

## 5. Vendors shipping, community shrugging

Neo4j had a busy month — Document Intelligence (build a knowledge graph
from your PDFs) went generally available Dec 3, plus a Gemini agent
integration via MCP and "Virtual Graph" for zero-copy GraphRAG over
BigQuery/Snowflake. But its own social posts about context graphs got
2–3 likes. The enterprise plumbing is real; the excitement is elsewhere.
One repo worth noting: **Graphify** turns codebases, docs, and schemas
into a queryable knowledge graph with no vector store — 160k stars,
~2,900 added this week (https://github.com/Graphify-Labs/graphify).

## Patterns

- If you're building agent memory, start with files or SQL + search. Add
  a graph only when relationship/multi-hop questions are a real share of
  your queries.
- Whatever you build, staleness handling — provenance, deprecation,
  source-change flags — matters more than extraction quality. That's
  where this month's research and releases concentrated.
- Don't start new work on Microsoft GraphRAG; it's maintenance-only.
  Graphiti 1.0 and LightRAG are where the open-source energy is.
- As one carousel put it: "Pick the pattern, not the hype."

## Coverage notes

X returned nothing usable in-window and no in-window YouTube videos could
be verified; Reddit evidence came via aggregators rather than direct
threads, so treat those items as lower confidence.
