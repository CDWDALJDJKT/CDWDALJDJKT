# Hi, I'm CDWDALJDJKT 👋

**LLM Post-Training · RLVR · Agent Systems & Execution-Grounded Verification**

I focus on building verifiable, cost-aware LLM post-training and agentic systems—using **execution feedback** (databases, hardened Docker sandboxes, search engines) to drive online RL (GRPO), pairwise verifiers, uncertainty-aware routing, and regression evaluation.

---

## Featured Research-Engineering Repositories

### 1. [`sql-rlvr-verifier`](https://github.com/CDWDALJDJKT/sql-rlvr-verifier)
**Execution-Feedback RLVR (Online GRPO), Pairwise Execution-Aware Verifier & Reward Noise Modeling for Cross-DB Text-to-SQL**
- Hand-written PyTorch DDP online GRPO (`Qwen2.5-Coder-7B-Instruct`, 4-bit NF4 QLoRA, shared-prefix KV cache, `bwrap` + read-only SQLite sandbox): BIRD Dev greedy EX **`46.76% -> 51.57%`** (`+4.81 pp`), cross-DB held-out **`70.42% -> 76.97%`** (`+3.02 pp` over SFT).
- Execution-clustered 7B first-token (`L/R/N`) pairwise verifier with bidirectional de-biasing: BIRD Dev `K=8` **`53.14% -> 57.59%`** (`+3.22 pp` over same-pool text-only verifier, **1.50** fwd/Q).
- ReViSQL reward-noise posterior modeling (25% active review + posterior-mean fallback): offline 2,396-group advantage MSE **`-19.3%`**.

### 2. [`coding-agent-harness`](https://github.com/CDWDALJDJKT/coding-agent-harness)
**Adaptive Trajectory-Gated Sampling & Pairwise Root-Cause Verification Harness for SWE-bench Coding Agents**
- Hardened no-network Docker harness (`2 CPU / 4 GiB / 256 PID`, single-thread numeric guard, dual preflight, atomic SQLite `BEGIN IMMEDIATE` budget ledger).
- Trajectory-gated adaptive sampling on 29 held-out SWE-bench Verified tasks (`87` traces, `3,732` steps): cuts generation cost **`-29.17%`** (`87 -> 51` patches, preserving `16/29`), while strict post-edit zero-fail execution gating lifts 87-trace precision **`63.2% -> 75.0%`** with **zero false stops**.
- Single-round pairwise root-cause review (`top_logprobs=5` prefill + Sigmoid preference): cuts review calls **`24 -> 9` (`-62.77%` cost)**, solves **`367/468`** on public tasks (beating 2-round PPT, pointwise, vote, Opus 4.5) and **`16/29`** on held-out (**`+9.20 pp`** vs uniform random, 95% CI > 0).

### 3. [`graph-research-agent`](https://github.com/CDWDALJDJKT/graph-research-agent)
**Dependency-Graph Multi-Agent Deep Search with Role-Isolated Verification & Counterfactual Net-Gain Routing**
- Dual-GPU decoupled local stack (`Qwen3.5-4B` vLLM + `AgentIR-4B` over `100,195` docs, `<= 6` searches/Q, zero API cost) with bounded dependency-graph planning and automatic sliding-window deep evidence location.
- Counterfactual same-prefix branching (`2,304` deduplicated HotpotQA/MuSiQue prefixes) + 4-fold cross-fitted acceptance gate & action-specific LightGBM net-gain router.
- Full BrowseComp-Plus `830`-question Pareto tiers (2-seed means): high-accuracy **`46.33%`** (`+3.61 pp` vs native, `+5.84 pp` vs Qwen-Agent SDK), balanced **`45.60%`** (`-41.1%` tokens, `+42` net verification fixes), learned routing **`45.00%`** (Holm-corrected `p=0.0045` vs SDK, **`-42.99%`** tokens, P95 latency **`365.0s -> 83.3s`**, missing answers **`0.4%`**).

### 4. [`data-agent-eval`](https://github.com/CDWDALJDJKT/data-agent-eval)
**Execution-Grounded Verification, Counterfactual Business Auditing & Multi-Turn SQL Regression for Enterprise Data Agents**
- Tri-engine read-only `bwrap` sandbox (`SQLite / DuckDB / PostgreSQL 14.25`), `SQLGlot` AST validation, `vLLM` constrained JSON decoding, and `MLflow 3.18` lineage across `6` domains (`450` deliveries).
- Constrained DB verification lifts 5-domain error-detection F1 **`30.91% -> 48.60%`** (`+17.69 pp`, 95% CI > 0, `-52.5%` tokens; tool-spec **`52.38%`**); Answer-Blind Field Contract eliminates judge anchoring on CRM (`Recall 17.39% -> 78.26%`, **0 false passes**, `-96.6%` input tokens, `598/598` deterministic repro).
- Counterfactual auditing exposes `62/112` top-state flips from dirty customer IDs and recovers `1,845` missed join rows (`278 -> 531` conflicts across `704` quotes); per-turn user-span condition ledger on `DB-GPT` lifts unseen SParC final-turn EX **`40.6% -> 53.1%`** (`+12.50 pp`, 95% CI > 0).

---

## Core Tech Stack

`PyTorch (DDP)` · `Transformers` · `PEFT / 4-bit QLoRA` · `vLLM` · `Docker` · `SQLite / DuckDB / PostgreSQL` · `SQLGlot` · `MLflow` · `LightGBM` · `Qwen-Agent` · `DB-GPT` · `SWE-bench`
