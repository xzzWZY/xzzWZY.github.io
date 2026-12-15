---
layout: page
title: Research
# subtitle: 
---

## Publications

{% include publications.html %}

## Projects

### Sentry: Efficient Agent Execution via Lineage-Guided State Management
Oct 2025 – Dec 2026; Supervisor: [Fan Lai](https://www.fanlai.me/) @ GAEA Lab

- Built Sentry, a state-management control plane for long-running, stateful AI agents, centered on *action-attributed lineage*: a cross-layer abstraction linking model and tool actions to the state versions they consume and produce, along with their execution costs, replay constraints, and realization paths.
- Designed lineage-guided state compilation, which jointly plans state realization from reuse, checkpoint loading, and selective replay under a resource budget, preserving independent work when agents revise earlier decisions.
- Designed version-guarded execution that learns symbolic dependency contracts from observed state accesses to uncover latent parallelism among tool calls, validating provisional results against the agent-issued execution order.
- Designed lookahead state management that uses historical lineage and model self-consistency probing to prepare state and eligible tool calls ahead of demand, with just-in-time KV-cache page recycling across model–tool transitions.
- Implemented beneath LangGraph on existing sandboxes and serving engines (e.g., vLLM). Across software engineering, terminal automation, GPU kernel optimization, and state-revision workloads, Sentry improves serving throughput by 1.4–2.3×, cuts end-to-end latency by 17–50% and per-token GPU cost by 10–65%, and reduces checkpoint storage by 2.1–7.2×.

### CacheFlow: Efficient LLM Serving via Automated 3D-Parallel KV Cache Restoration
Aug 2024 – Sept 2026; Supervisor: [Fan Lai](https://www.fanlai.me/) @ GAEA Lab

- Formulated KV cache restoration as a multidimensional scheduling problem, coordinating recomputation and cache loading across tokens, layers, and GPUs.
- Developed a batch-aware dynamic-programming planner that jointly selects recomputation boundaries across requests and layers, accounting for heterogeneous full-attention and recurrent-layer costs.
- Enabled concurrent restoration across model shards by caching lightweight boundary activations, removing sequential recomputation dependencies between GPUs.
- Implemented CacheFlow atop vLLM and LMCache, reducing TTFT by 10%–62% across diverse models, chatbot and agentic workloads, and hardware configurations.

### JITServe: SLO-aware LLM Serving with Imprecise Request Information
Jul 2024 – Sept 2025; Supervisor: [Fan Lai](https://www.fanlai.me/) @ GAEA Lab

- Developed an SLO-aware scheduler for latency-sensitive, throughput-sensitive, and compound requests, allocating resources to meet heterogeneous performance requirements.
- Represented multi-agent workflows as DAGs and applied graph matching to predict execution dependencies and remaining workload; used quantile regression forests to estimate response lengths.
- Designed service-density-based prioritization to maximize service gain while preserving capacity for other requests and preventing starvation of lower-priority workloads.
- Achieved 1.3–8.3× higher service gain and 4.0–10.3× higher SLO goodput than existing serving systems across diverse workloads and models.

### Andes: Defining and Enhancing Quality-of-Experience in LLM-Based Text Streaming Services
May 2023 – April 2024; Supervisors: [Mosharaf Chowdhury](https://www.mosharaf.com/), [Amber Liu](https://websites.umich.edu/~amberljc/) @ Symbiotic Lab

- Identified the mismatch between conventional serving metrics and streaming user experience, highlighting the importance of delivering text at a pace that matches user reading speed.
- Defined a Quality-of-Experience (QoE) metric that tracks token delivery throughout generation and captures its impact on the user's reading experience.
- Formulated online scheduling as a knapsack optimization problem, allocating serving resources to maximize overall QoE across concurrent requests.
- Built Andes atop vLLM and integrated the QoE-aware scheduler into the serving runtime to improve the responsiveness of LLM text streaming.
