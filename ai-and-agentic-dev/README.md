# AI & Agentic Development

Notes, playbooks, and experiments on AI-assisted engineering, LLM applications, and multi-agent systems.

## Suggested Subtopics

- **Agentic Workflows & Orchestration** — Multi-agent architectures, approval gates, tool use, MCP, guardrails
- **Context & Prompt Engineering** — Spec-driven development, memory patterns, RAG, structured outputs
- **Evaluation & Reliability** — Evals, benchmarks, regression testing, observability for AI systems
- **Models & Inference** — Model capabilities, routing, latency/cost trade-offs, local vs. hosted inference

## Notes & Playbooks

- **[Time & Cost Estimation for Agentic Development](./agentic-time-cost-estimation.md)** — Interactive simulator comparing Traditional vs. Agentic SDLC time and cost, plus task-archetype bucketing, P50/P90 ranges, FOCUS 1.5 & OpenTelemetry GenAI standards, tools, Do's & Don'ts, and real-world examples.
- **[Agentic Orchestration: How It Works, Patterns, Myths, Tools & Production Playbook](./agentic-orchestration.md)** — Interactive visual guide comparing Monolith Prompts, Orchestrator–Workers, and Evaluator + Human Gate patterns under failure injection, plus myths, Do's & Don'ts, tool layers, real-world examples, and foundational papers.
- **[Multi-Agent Architectures: Topologies, Internals, State Sharing & Production Do's and Don'ts](./multi-agent-architectures.md)** — Interactive visual guide to core multi-agent topologies, stateless runtime loops, state-sharing patterns (Transcript Copy vs. Blackboard vs. Pass-by-Reference), basics-to-pro industry roadmap, and production Do's and Don'ts.
- **[Building an Agentic Software Factory: End-to-End Spec-to-Production Delivery](./agentic-software-factory.md)** — Multi-agent spec-driven development with approval gates, separation of duties, a 3-attempt circuit breaker, automated STRIDE security reviews, trunk-based CI/CD, and DORA metrics.
- **[Applying DORA Metrics to an Agentic Software Factory](./dora-metrics-for-agentic-sdlc.md)** — Interactive comparison of Traditional Human SDLC vs. Agentic SDLC across all 5 DORA metrics, DORA 2025 AI findings, and 3 agentic companion metrics.
