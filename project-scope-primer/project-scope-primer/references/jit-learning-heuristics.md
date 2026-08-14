# JIT Learning Heuristics: Prerequisites vs. Theory by Domain

Reference for `project-scope-primer`. Use this to decide, per domain, what's load-bearing for Phase 1 implementation vs. what's real-but-deferrable vs. what's pure theory to omit entirely.

## The core test

For any candidate concept, ask: **"If the user didn't know this, would their Phase 1 code be wrong, or would it not run?"**
- Yes → must-know
- "No, but it'll bite them in Phase 2/3" → out of scope for now (mention it)
- "No, and it never will at the implementation level" → silently omit

A second useful test for borderline cases: **"Is this a parameter/decision I have to make right now, or a mechanism happening underneath a library call I'm making anyway?"** If it's underneath a call the user is already making with sane defaults, it's usually safe to omit or defer — they can learn it when they need to tune it, not before.

---

## ML / Modeling domain

**Usually must-know:**
- Input/output tensor or array shapes for the model/library being used (batch dim, sequence length, feature dim)
- Train/val/test split mechanics and why leakage matters (practical, not theoretical)
- Loss function choice tied to the task (which loss for classification vs. regression vs. ranking) and what the library expects as input format for it (logits vs. probabilities, one-hot vs. class index)
- Basic overfitting signal (train vs. val curves diverging) — enough to know Phase 1 is working, not a full bias-variance derivation

**Usually out of scope for now:**
- Hyperparameter tuning strategy (grid/random/Bayesian search) — matters once a baseline exists, not for first working version
- Regularization technique selection beyond a sane default — matters once overfitting is actually observed
- Cross-validation schemes beyond a simple holdout — matters once results need to be more rigorous than "does it run and look reasonable"
- Advanced architectures/ensembling — matters after a simple baseline works

**Usually silently omit:**
- Full derivation of the loss function's gradient
- Proofs of convergence
- Historical development of the algorithm

---

## LLM / RAG / Fine-tuning domain

**Usually must-know:**
- Tokenizer behavior at the I/O level: what goes in (string), what comes out (token IDs / list[int]), and that tokenization affects both cost and context-window limits — not the BPE algorithm itself
- Context window size for the specific model being used, since it directly constrains chunk size / prompt design decisions in Phase 1
- API contract for the model/library call being made (input schema, required params, streaming vs. non-streaming, rate limits if relevant to Phase 1 volume)
- For fine-tuning: what format the training data must be in (e.g., instruction/response pairs, chat template format) — this is a hard requirement, code won't run correctly without it
- For RAG: embedding model input/output contract and that vector store dimension must match the embedding model's output dimension (a very common Phase 1 bug)
- For quantization/LoRA work specifically: which layers a given library targets by default (e.g., attention projections) and the adapter's rank/alpha as tunable knobs — not the low-rank matrix factorization math itself

**Usually out of scope for now:**
- Advanced prompting techniques (chain-of-thought, few-shot optimization) — matters once a baseline prompt is working and needs improvement
- Reranking, hybrid search, query rewriting — matters once naive retrieval quality is observed to be insufficient
- Evaluation frameworks (RAGAS, custom eval harnesses) — matters once there's something to evaluate
- Multi-agent orchestration — matters only if Phase 1 genuinely requires more than one agent, which is rare

**Usually silently omit:**
- Full transformer/attention mechanism derivation (unless the project *is* implementing a transformer from scratch, in which case this flips to must-know)
- The mathematical justification for why LoRA's low-rank approximation works
- Tokenizer algorithm internals (BPE/WordPiece training)

---

## Backend / API / Deployment domain

**Usually must-know:**
- The API contract being built or consumed: request/response schema, required headers, auth mechanism at the level of "what do I send," not the cryptography behind it
- Core framework primitives being used (e.g., FastAPI: path operations, request/response models via Pydantic, dependency injection at a basic level if Phase 1 uses it)
- Data flow: request → validation → business logic → response, and where errors are expected to be caught
- Environment/config basics needed to run Phase 1 locally (env vars, expected ports, required services like a database being up)

**Usually out of scope for now:**
- Authentication/authorization beyond a minimal working scheme — matters once there's more than one user role or real security requirements
- Caching strategy — matters once performance is actually measured and found lacking
- Horizontal scaling / load balancing — matters at deployment scale, not for a Phase 1 that runs locally or on a single instance
- CI/CD pipeline design — matters once there's a repo worth automating around

**Usually silently omit:**
- TCP/IP or HTTP protocol internals beyond what's needed to debug a request
- Full OAuth spec details when a simple API key or JWT library call suffices for Phase 1
- Database engine internals (B-tree index structure, MVCC internals) unless the project is specifically about database internals

---

## General red flags that a briefing has drifted into theory

- Any section with a proof, derivation, or "let's start from first principles"
- Historical framing ("this was introduced in [paper/year] because...") unless the history changes what code to write
- Explaining *why* an algorithm works at a level deeper than what's needed to use its parameters correctly
- Comparing more than 2-3 alternative approaches when the user hasn't asked to choose between them yet — pick a sane default for Phase 1 and mention alternatives exist, don't survey the whole design space
