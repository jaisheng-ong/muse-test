# 004 — last30days skill: Knowledge Graph

**Date:** 2026-12-14
**Type:** Research skill test

**Goal:** Run the installed `last30days` skill end to end for the first
time (see experiment 002) and see whether its multi-source method produces
a useful brief on a fast-moving technical topic: Knowledge Graph.

**Setup:**
- Topic and window: "Knowledge Graph", 2026-11-14 to 2026-12-14
- Three parallel sweeps: social/community posts, web/news, and
  Hacker News/GitHub
- Findings ranked by real engagement and synthesized into one brief,
  with coverage gaps stated instead of filled in

**Findings:**
- The conversation has moved from enterprise knowledge graphs to agent
  memory: graphs as a queryable store of an AI agent's facts, decisions,
  and how they connect.
- The loudest developer signal was pushback — a Hacker News thread
  (~560 points) argued plain SQL + full-text search over raw logs matches
  or beats specialized memory systems, and Microsoft's GraphRAG is now
  in maintenance mode.
- The consensus rule: graphs earn their keep when questions depend on
  relationships (multi-hop), not as a default upgrade over vector search.
- Staleness handling — provenance, deprecation, flagging decisions when
  sources change — mattered more in the discussion than extraction
  quality.

**Coverage gaps:** X returned nothing usable in-window, no in-window
YouTube videos could be verified, and Reddit evidence came via
aggregators rather than direct threads.

**Outcome:** First full end-to-end run of the skill completed; the brief
was delivered in chat. The method works on Muse's built-in tools, with
the source gaps noted above.
