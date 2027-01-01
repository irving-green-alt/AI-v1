# Project collaboration rules

## Product direction

- This project is in discovery. Customer-support teams are the user's provisional exploration domain; the specific user segment, workflow, and product are not selected or validated yet. Treat earlier ideas such as a task scheduler, compiler lab, or AI observability tool as candidates only.
- Start from a real user's recurring problem. Research public evidence, state what it does and does not prove, and validate workflow assumptions before locking the product or architecture.
- Optimize for a narrow, valuable vertical slice that can grow through versions. A one-month milestone is a first defensible release, not a promise to finish every advanced feature.
- Use AI where it improves the user's workflow. A model call by itself is not a product feature; consider grounding, evaluation, latency, cost, privacy, failure handling, and human review where relevant.
- Describe maturity accurately. Do not call a prototype enterprise-ready or distributed unless the design and evidence support that claim.

## Collaboration and learning

- The user owns product decisions, acceptance criteria, review, and the final explanation of design trade-offs. Codex may research, propose alternatives, scaffold code, implement repetitive parts, and help diagnose failures.
- Work in small, reviewable changes. Before a major implementation, explain the goal, affected modules, data flow, and acceptance criteria. Afterward, summarize behavior, key code paths, decisions, and any verification actually performed.
- Preserve learning checkpoints around important code: help the user trace a request through the system, explain key data structures and failure paths, and offer a small modification or debugging exercise. Do not require the user to hand-write all project code.
- Keep the user able to defend the code: call out unfamiliar or risky areas, explain generated code, and avoid large opaque changes. Do not claim tests or verification were run unless they were.
- Python is the current preferred project language. Revisit it only if the user changes that preference or a concrete target requirement calls for another language.

## Project memory

- Keep durable decisions and open questions in `PROJECT_DECISIONS.md`.
- Keep evidence, product hypotheses, and discovery questions in `PRODUCT_DISCOVERY.md`.
- The attached development-flow image is a collaboration reference (立项 → 技术评审 → 拆解 → 开发 → 测试 → 上线 → 复盘), not a project specification. The user should make decisions and accept work; AI assists with generation and analysis.
- Update these notes when the user makes a durable decision. Do not silently turn a suggestion into a decision.
