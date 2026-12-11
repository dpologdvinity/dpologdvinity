## Hi, I'm Kaitlyn 👋

CS @ Columbia Engineering ('28). I'm a software engineer focused on AI: I build **LLM agents** and the systems around them (retrieval, guardrails, evals, CI), and I do lower-level systems work in C++ too. I also use AI coding agents heavily, with my own specs, reviews, and CI gates keeping their work to my standards.

**Focus:** agent design · RAG · guardrails · LLM evaluation · local inference · agentic CI/CD

### Featured

| Project | What it shows |
|---|---|
| [**deadline-rescue**](https://github.com/deadlinerescueorg/deadline-rescue) | Tool-calling agent (team of 3; I led development and wrote most of the code). *"The model chooses tools; code enforces correctness"*: CP-SAT scheduling with an independent validator, strict tool-argument schemas, step and time budgets, prompt-injection fencing, verbatim-verified citations, adversarial replay evals. |
| [**einstein-chat**](https://github.com/dpologdvinity/einstein-chat) · [project page](https://dpologdvinity.github.io/einstein-chat/) | RAG persona agent with hybrid retrieval, query rewriting, grounded planning, and two-stage guardrails. A 60-case LLM-judged safety benchmark took it from **65.0 → 93.3 / 100**. |
| [**What Does a Wish Leave Out?**](https://github.com/wish-driven-rsi/wish-driven-rsi) | NLP research on what coding agents miss in underspecified tasks. In a preregistered held-out test (300 tasks), the full spec beat a terse "wish" by **+6.0 pts pass@1** for a Qwen3-8B agent; I ran the v2 pipeline, held-out and model-swap experiments, and the analysis. |
| [**nibble**](https://github.com/dpologdvinity/nibble) | LLM inference engine from scratch in C++20: GGUF loading, quantized CPU kernels with runtime SIMD dispatch, benchmarked against llama.cpp. |
| [**guardrail-gateway**](https://github.com/dpologdvinity/guardrail-gateway) | Self-hosted enterprise AI portal (OpenWebUI + LiteLLM + PostgreSQL + a local model) with gateway guardrails: prompt-injection blocking, document-marking and secret detection, forced local routing for sensitive requests, content-free audit logs, scoped keys. Adversarially reviewed and hardened; on a separate 80-case held-out set, recall 0.80–0.93 per category with **0 false positives** on benign prompts. |
| [**agent-workflow-template**](https://github.com/dpologdvinity/agent-workflow-template) | My agentic dev pipeline as a reusable template: agent-ready issue specs → agents in worktrees → AI review against repo rules → heavy CI gates and visual screenshots → human approval. Ships with GitHub Actions and GitLab CI. |
| [**undo**](https://github.com/dpologdvinity/undo) | Ctrl-Z for AI agents. Snapshots the working tree before every Claude Code tool call. Rust, on crates.io, Homebrew, and apt. |

### Also

- **ML from scratch:** [transformer](https://github.com/dpologdvinity/transformer) · [diffusion-from-scratch](https://github.com/dpologdvinity/diffusion-from-scratch) · [multimodal-face-analyzer](https://github.com/dpologdvinity/multimodel-face-analyzer)
- **Developer tools I've shipped:** [gitwhy](https://github.com/dpologdvinity/gitwhy) · [safesweep](https://github.com/dpologdvinity/safesweep) · [whoisport](https://github.com/dpologdvinity/whoisport) · [depwhy](https://github.com/dpologdvinity/depwhy) · [yonder](https://github.com/dpologdvinity/yonder) · [flaky](https://github.com/dpologdvinity/flaky)

**Coursework:** NLP · Designing LLM Agents · Applied Machine Learning · Artificial Intelligence · Deep Learning for Computer Vision

🌐 [kaitlynbassford.netlify.app](https://kaitlynbassford.netlify.app/) · 📄 [CV](https://kaitlynbassford.netlify.app/cv) ([PDF](https://kaitlynbassford.netlify.app/Kaitlyn_Bassford_CV.pdf))
