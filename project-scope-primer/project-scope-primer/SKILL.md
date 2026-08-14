---
name: project-scope-primer
description: Generates a bounded "Just-In-Time Prerequisite & Architecture Briefing" before the user starts coding a new project (RAG pipelines, LLM fine-tuning, ML APIs, backend services, data pipelines). Use for "I'm about to start building X," "what do I need to know before I build...," "give me a briefing on...," "help me scope this project," or a pasted project idea/spec where the user wants to know what to learn first, not a full tutorial. Also trigger for an overview of a new library/framework/architecture pattern before first-time implementation. Splits knowledge into "must-know now" vs "out of scope for now," blocks derivations and textbook history unless explicitly requested, and focuses on practical primitives (data shapes, API contracts, libraries, data flow). Not for deep theory requests, debugging existing code, or exam/coursework study prep — those want depth.
---

# Project Scope Primer

## Why this skill exists

The default failure mode when asking an AI model "what do I need to know to build X" is a firehose: full mathematical derivations, historical context, every configuration option, every edge case — most of which isn't needed until much later phases, if ever. That's expensive to read and actively delays getting to Phase 1 code. This skill inverts the default: it assumes the user wants the smallest set of concepts and primitives that unblocks writing correct Phase 1 code, and explicitly quarantines everything else into a visible "not yet" bucket so nothing is silently lost — just deferred.

## When to use this skill

Trigger on:
- "I'm about to build a [RAG pipeline / fine-tuning script / ML API / agent / data pipeline], what do I need to know first?"
- "Give me a briefing on [library/framework/pattern] before I start"
- "Help me scope this project" + a description of what they're building
- A pasted project idea, assignment spec, or job/internship task description, paired with an intent to start implementing

Don't trigger for:
- Deep theoretical questions asked for their own sake ("explain the math behind attention") — answer those directly with full depth, that's not what this skill is for
- Debugging or reviewing code that already exists — that's a different mode entirely
- Exam or coursework study prep, where full depth and derivations are exactly what's wanted (see Azlan's context: theory-heavy exam prep is legitimate and should NOT be scoped down)

The signal that distinguishes this skill from a normal explanation request is **temporal intent**: the user is about to start writing code and wants the minimum runway, not a comprehensive understanding. If in doubt, ask which one they want rather than assuming.

## Workflow

### Step 1: Identify the project and Phase 1 boundary

Before generating anything, pin down two things — ask if either is unclear rather than guessing, since a wrong Phase 1 boundary undermines the whole point of the skill:
1. **What is being built** (the project, in one sentence)
2. **What counts as "Phase 1"** — the first working, runnable slice, not the full final system. E.g., for a RAG pipeline, Phase 1 might be "chunk documents, embed them, retrieve top-k for a query" — not reranking, not hybrid search, not evaluation harnesses. If the user hasn't stated a Phase 1 boundary, propose a reasonable one based on the smallest end-to-end runnable version of what they described, and state your assumption so they can correct it.

### Step 2: Classify every concept into one of three buckets

Work through the domain's concept space (use `references/jit-learning-heuristics.md` for domain-specific guidance on where the line usually falls in ML, LLM, and backend work) and sort into:

- **Must-know to implement Phase 1** — concepts the user cannot write correct Phase 1 code without. Test: if this were missing, would Phase 1 code be wrong or would it not run at all? If yes, it belongs here.
- **Out of scope / ignore for now** — real concepts that matter for the *eventual* full system but aren't load-bearing for Phase 1. These aren't dismissed as unimportant — they're explicitly deferred so the user knows they exist and can come back later, rather than discovering a gap mid-project with no warning.
- **Silently omit** — pure theory/history/derivation that doesn't affect implementation at any phase relevant to a working engineer (e.g., the full derivation of backprop when using a framework that autodiffs it, the history of the Transformer paper). Don't list these at all — including them even in the "out of scope" bucket defeats the anti-overengineering goal, since a long "ignore this" list is almost as noisy as a long explanation.

### Step 3: For must-know items, give primitives, not theory

For every must-know concept, prefer this over prose explanation wherever applicable:
- **Data shape / schema**: what shape does data enter and leave in (tensor dims, JSON schema, DataFrame columns)
- **API contract**: function/class signatures, required vs optional params, return types — from the actual library being used, not a generic description
- **Data flow**: a short sequence of steps showing what calls what, not a diagram-heavy architecture essay
- **Library/tool name + minimum version** where version matters (e.g., a breaking API change between versions)

One or two sentences of "why this exists" is fine and often necessary for the primitive to make sense — the goal is bounding depth, not eliminating all explanation. Cut derivations, proofs, and exhaustive parameter lists, not basic orientation.

### Step 4: Produce the briefing in the fixed output format

Always use this structure — it's what makes the briefing scannable and lets the user quickly jump to what they need:

```markdown
# JIT Briefing: [Project Name]

## Phase 1 scope
[One or two sentences stating what Phase 1 delivers — the runnable slice this briefing unblocks.]

## Must-know to implement Phase 1
### [Concept 1 name]
- **What it is**: [1-2 sentence plain explanation, no derivation]
- **Primitive**: [data shape / API signature / data flow — whatever is concrete and load-bearing]
- **Library/tool**: [name + version if relevant]

### [Concept 2 name]
...

## Out of scope for now
- **[Concept]** — [one line on what it's for and why it can wait]
- **[Concept]** — [one line]
...

## Suggested Phase 1 file/module layout
[Optional — only include if the project has enough moving parts that a skeleton actually helps, e.g. more than 2-3 files. Skip for trivial scripts.]
```

Keep the "must-know" section tight — if it's ballooning past 5-7 concepts, the Phase 1 boundary from Step 1 is probably drawn too wide. Go back and narrow it rather than padding the briefing with a long must-know list; that's the same overengineering problem in a different bucket.

### Step 5: Offer the next unlock, don't dump it

End by naming what would unlock Phase 2 (one line, not another briefing) so the user knows where to come back to this skill next, rather than either stopping cold or preemptively explaining Phase 2 now.

## Example (abbreviated)

User: "I'm about to build a RAG pipeline for querying my thesis PDFs using LangChain. What do I need to know first?"

Phase 1 boundary (proposed): load PDFs → chunk → embed → store in a vector DB → retrieve top-k for a query → pass to an LLM for an answer. No reranking, no hybrid search, no chat memory, no eval harness.

Must-know: PDF loading (`PyPDFLoader` input/output), chunking strategy (`RecursiveCharacterTextSplitter` params: chunk_size, chunk_overlap, and why overlap matters for context continuity — 1 sentence, not a derivation), embedding model API contract (input: list[str], output: list[vector], dimension must match vector store config), vector store minimal API (`.add_documents()`, `.similarity_search(query, k)`), prompt assembly (how retrieved chunks get concatenated into context).

Out of scope for now: reranking (matters once naive top-k retrieval starts returning irrelevant chunks), hybrid search / BM25 (matters for keyword-heavy queries), chat memory (matters once it's multi-turn), evaluation harness (matters once you need to measure retrieval quality objectively, not before).

Silently omitted: the mathematical derivation of cosine similarity, the transformer architecture behind the embedding model, HNSW index internals.

## Reference

Read `references/jit-learning-heuristics.md` for domain-specific guidance on where the must-know/out-of-scope line typically falls in ML, LLM/RAG, and backend/API work — it has worked examples per domain so you're not deciding the boundary from scratch each time.
