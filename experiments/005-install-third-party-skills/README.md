# 005 — Installing third-party Agent Skills into Muse

**Date:** 2026-12-01
**Type:** Integration

**Goal:** Install two open-source Agent Skills (nuwa-skill, last30days-skill)
into Muse as custom skills and see how well the format translates.

**What was done:**
- Cloned both repos and pinned specific commits.
- Reviewed source before adapting: instructions, references, and scripts
  checked for credential handling, unexpected network calls, and
  destructive commands. No installer scripts were run.
- Adapted each method into Muse's custom skill format, mapping the
  workflow onto Muse's own tools (web search, social search, deep
  research, parallel subagents).
- Verified both skills are discoverable via skill search.

**Findings:**
- Agent Skills (SKILL.md) translate well to Muse's format, but it is an
  adaptation, not a copy: Muse skills carry metadata separately and use
  Muse tool names.
- Method-only skills (nuwa) port cleanly. Code-heavy skills (last30days)
  port partially: sources needing API keys or logged-in sessions
  (TikTok, Instagram, Threads, full LinkedIn search) do not carry over
  when run on Muse's built-in tools.

**Outcome:** Both skills installed and discoverable. Full end-to-end runs
(a distillation, a research brief) still untested.
