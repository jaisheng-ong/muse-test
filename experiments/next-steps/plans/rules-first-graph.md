# Plan — Rules-first graph (idea 1)

## Question

Does defining rules first actually make an AI-built knowledge graph more
reliable?

## Method

1. Fake a small world: a fictional factory with machines, sensors, parts,
   and maintenance events. Write 20–30 short documents about it.
   (Synthetic data only — nothing from real work.)
2. Write the rules: about 8 kinds of things, about 10 kinds of
   connections, and a few hard constraints. Example: a sensor belongs to
   exactly one machine; a part cannot be in two places at once.
3. Build graph A: an LLM reads the documents and extracts connections
   freely, no rules.
4. Build graph B: the same LLM, but every connection must fit the rules.
   Anything that breaks a rule is rejected or flagged.
5. Ask both graphs the same 15 questions, including ones that need
   following connections across several steps. Example: "Which machines
   use parts from supplier X and had a fault after March?"
6. Score both: correct, wrong, and self-contradictory answers. Also count
   how many invalid connections each graph accepted.

## Deliverables (when it becomes an experiment)

- Experiment folder with summary README and full report, updated with
  results.
- The fake dataset and the rules file, so anyone can reproduce it.

## Open decisions

- Domain: fictional factory, or something else?
- Format: RDF/SPARQL (enterprise style) or property graph (the style most
  AI-memory tools use)?

## Status

Idea only. Not started, not numbered.
