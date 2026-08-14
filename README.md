# Claude Skills

Four Claude skills built from real, recurring problems across my AI/ML coursework and
projects — the Multimodal Emotion Recognition System, LoRA/quantization research, database
work on a pgvector research project, and the general pattern of starting new technical builds
under time pressure. Each skill: a `SKILL.md` (trigger conditions, phased workflow, and a
final quality-gate self-check) plus a `references/` file loaded only when the skill actually
fires.

## Repository Structure

```
skills/
├── multimodal-sanitizer/
│   ├── SKILL.md
│   └── references/multimodal-precheck-patterns.md
├── project-scope-primer/
│   ├── SKILL.md
│   └── references/jit-learning-heuristics.md
├── sql-schema-optimizer/
│   ├── SKILL.md
│   └── references/indexing-and-explain-guide.md
└── stats-and-results-formatter/
    ├── SKILL.md
    └── references/apa-stat-reporting.md
```

---

## 1. `multimodal-sanitizer`

**Problem it solves:** building the Multimodal Emotion Recognition System (audio, video, and
text fused through an ensemble of trained models) meant debugging training crashes and
distorted loss curves that traced back to data, not the model — a sample rate mismatch in
audio preprocessing, an inconsistent image channel count, an audio-visual-label misalignment.
Those bugs are expensive to find from inside a training loop, because the stack trace points
at the model layer, not the actual data problem three steps upstream.

**What it does:** generates a standalone diagnostic script that runs *before* training and
fails loudly and specifically — "file X has sample rate 44100, expected 16000" instead of a
generic shape-mismatch crash mid-run. Covers audio checks (sample rate, channels, NaN/Inf),
vision checks (resolution, channel count, normalization range), and cross-modal alignment
(every audio/video file has a matching label, no orphans). Never silently mutates data — a
separate, explicit "sanitize" mode is offered only after "check" mode reports what's actually
wrong.

**Contents:** `SKILL.md` · `references/multimodal-precheck-patterns.md`

---

## 2. `project-scope-primer`

**Problem it solves:** the default failure mode when asking an AI assistant "what do I need
to know to build X" is a firehose — full derivations, library history, every configuration
option — most of which isn't load-bearing until much later, if ever. That's expensive to read
and delays actually writing Phase 1 code. This came up repeatedly starting new builds this
summer (a RAG pipeline, the LoRA fine-tuning research, FastAPI services) under real time
pressure — 2 hours a day for 40 days doesn't leave room for reading a textbook chapter before
every new tool.

**What it does:** produces a bounded "Just-In-Time Briefing" that sorts every relevant concept
into three buckets — must-know to implement Phase 1, explicitly deferred "out of scope for
now," and silently omitted pure theory/derivation — so nothing needed later is lost, but
nothing not yet needed gets in the way. Explicitly does *not* trigger for genuine theory
requests or exam prep, where full depth is exactly what's wanted.

**Contents:** `SKILL.md` · `references/jit-learning-heuristics.md`

---

## 3. `sql-schema-optimizer`

**Problem it solves:** grounded in coursework plus the pgvector/PostgreSQL work on a
hubness-based poisoning-attack research project, which required similarity search over CLIP
embeddings at scale — a fundamentally different indexing problem than a standard `WHERE`
clause. This version of the skill is built around a stricter standard than "this should be
faster": every recommendation has to be something defensible if a professor or evaluator asks
"why exactly does this fix work," not vague performance advice.

**What it does:** a three-phase pipeline — static audit (missing FK indexes, implicit type
conversions, bad schema type choices, all findable before running anything), confirmation
against real `EXPLAIN ANALYZE` evidence, then a fix with its performance outcome honestly
labeled as either measured (if a before/after plan is provided) or explicitly projected and
unverified. Covers pgvector-specific indexing (IVFFlat vs. HNSW) alongside standard relational
indexing. Includes a "defense-prep" mode that appends anticipated evaluator questions with
one-line defensible answers.

**Contents:** `SKILL.md` · `references/indexing-and-explain-guide.md`

---

## 4. `stats-and-results-formatter`

**Problem it solves:** raw output from `scipy`, `statsmodels`, or R's `summary()` is built for
a programmer to debug, not a reader to interpret — it buries the numbers that matter and
prints things like `p = 0.000`, which APA style forbids (`p` is never exactly zero). I built
this originally to format statistical results from my own LoRA/quantization experiments for
write-ups, and I'm including it here because it's a real tool I already use, not something
built fresh for this assignment — worth being upfront about that distinction rather than
implying otherwise.

**What it does:** a two-phase pipeline — a significance audit first (catches p-value
formatting traps, df inconsistencies, effect-size-vs-significance conflation, uncorrected
multiple comparisons) before any typesetting happens, since a beautifully formatted table with
a misread p-value is worse than no table. Then converts to APA 7th/IEEE LaTeX tables,
Markdown tables, or narrative prose — never fabricating a missing statistic, always asking for
it instead.

**Contents:** `SKILL.md` · `references/apa-stat-reporting.md`

---

## Design notes (for defense)

- **Every skill's "why it exists" section states the real, specific problem it came from** —
  a training crash traced to bad audio preprocessing, being flooded with theory before writing
  Phase 1 code, needing to defend an indexing decision under interrogation, needing to format
  statistical output correctly rather than confidently-wrong.
- **Two of the four (`project-scope-primer`, and to a large extent `multimodal-sanitizer`)
  are about my own recurring workflow, not a technical domain I'd need to out-argue an expert
  on** — I'm the source of truth on how I actually work and what actually broke in my own
  projects.
- **`sql-schema-optimizer` is deliberately built to require mechanistic justification for
  every claim** — the quality gate explicitly rejects any fix that couldn't be explained in
  one or two sentences if asked "why does this work," and separates measured performance
  outcomes from projected ones so nothing is overclaimed.
- **`stats-and-results-formatter` predates this assignment** — stated plainly above rather
  than presented as newly built, since it's a real tool from my own research writeups.
- **None of the four fabricate missing information.** `multimodal-sanitizer` asks for actual
  dataset structure rather than guessing it; `stats-and-results-formatter` asks for a missing
  statistic rather than inventing one; `sql-schema-optimizer` labels unverified performance
  claims as projected, not measured.

## Install

Each skill folder is self-contained. In Claude.ai: **Settings → Capabilities → enable "Code
execution and file creation,"** then **Customize → Skills → Add**, and upload the skill
folder (or a zip of it) — `SKILL.md` plus its `references/` subfolder need to stay together.
