### Kaitong Jiang

M.S. student in Artificial Intelligence at **East China Normal University (ECNU)**. Previously B.S. in Information Management and Information Systems at Shandong University of Finance and Economics.

My research centers on **LLM post-training and execution-grounded verification**—specifically how verifiable signals from databases, isolated code sandboxes, and retrieval environments can improve online reinforcement learning, pairwise reranking, and budget-constrained agent execution.

#### Research Interests

- **RL with Verifiable Rewards (RLVR)**: online GRPO post-training, reward-noise posterior modeling, and compute-matched sample efficiency.
- **Test-Time Verification & Scaling**: execution-aware pairwise verifiers, bias-controlled patch selection, and answer-blind evaluation contracts.
- **Agent Systems & Control**: trajectory-gated adaptive sampling, dependency-graph multi-hop search, and counterfactual net-gain routing.

#### Selected Codebases

- **[`sql-rlvr-verifier`](https://github.com/CDWDALJDJKT/sql-rlvr-verifier)** — From-scratch PyTorch DDP online GRPO (`Qwen2.5-Coder-7B`, 4-bit QLoRA, shared-prefix KV caching), execution-clustered pairwise verifier (`L/R/N` first-token logits), and cluster-posterior reward-noise modeling for cross-database Text-to-SQL.
- **[`coding-agent-harness`](https://github.com/CDWDALJDJKT/coding-agent-harness)** — Isolated no-network Docker SWE-bench harness with atomic SQLite budget metering, trajectory-gated adaptive sampling, and single-round pairwise root-cause review via prefill log-probabilities.
- **[`graph-research-agent`](https://github.com/CDWDALJDJKT/graph-research-agent)** — Dual-GPU local multi-agent deep search (`Qwen3.5-4B` + `AgentIR-4B`) with bounded dependency-graph planning, sliding-window evidence location, isolated blind verification, and counterfactual LightGBM routing.
- **[`data-agent-eval`](https://github.com/CDWDALJDJKT/data-agent-eval)** — Tri-engine read-only sandbox (`SQLite / DuckDB / PostgreSQL`) for constrained database verification, answer-blind business field contracts, counterfactual metric auditing, and multi-turn SQL condition-ledger regression.
