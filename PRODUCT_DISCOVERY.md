# Product discovery log

## Status

Early discovery only. Customer-support teams are the user's provisional domain. No support segment, problem, or solution has been validated. Public research provides direction, not proof of demand for our particular product.

## User insight and initial product hypothesis

- The user has observed that customer-service AI can answer information requests while failing to meet a customer's need to feel understood during frustration. A canned apology without a useful next step or effective human handoff can worsen the experience.
- Treat this as a valuable discovery hypothesis, not an established claim about all customer-service systems. Validate what customers want in those moments and what agents need to resolve the issue without forcing the customer to repeat context.
- A possible product capability is a careful human/AI handoff: acknowledge the stated problem, present the next step clearly, and pass the agent a concise summary of the customer's goal, prior attempts, and unresolved issue. Avoid claiming that the system can reliably infer a person's emotions from text.
- Presentation-form recommendation for discussion: a responsive web product with a lightweight customer-chat simulation and a support-agent/supervisor workspace. This would let a demo show both the customer experience and the operational handoff. It is not yet a user-approved product decision.
- A native app, outsourced support operation, and production integrations are separate product/delivery choices; none is selected.

## Initial public signals

- DORA's 2025 research frames AI as an amplifier of an organization's existing capabilities and reports that positive outcomes depend on practices such as user-centric focus, a healthy data ecosystem, and platform quality. This supports investigating workflow and platform problems around AI adoption; it does not identify a specific customer or product for us.
- OpenAI's 2025 enterprise report describes AI being embedded in repeatable, multi-step workflows and notes that needs differ across industries. This is a broad adoption signal, not independent validation of a narrow opportunity.
- Salesforce's 2025 State of Service survey reports service teams moving AI into day-to-day work and describes human/AI collaboration across service channels. This makes customer-service handoffs a candidate workflow to investigate, but it is vendor-sponsored survey evidence and does not establish unmet demand for a new product.
- NIST's Generative AI Profile provides a risk-management framework for trustworthiness and evaluation. It supports treating evaluation and risk controls as product requirements where relevant, but is not evidence that a particular buyer will pay for them.

## Candidate hypotheses (not decisions)

1. Small teams shipping AI features may need a lightweight way to replay real cases and catch quality, latency, or cost regressions before release.
2. Customer-service teams may need a better human/AI handoff when a routine request becomes ambiguous or high impact; investigate escalation context, review queues, and measurable resolution quality.
3. A specific operations team may spend recurring time searching procedures and routing incoming requests; a grounded AI assistant with human review and an audit trail could reduce that work.
4. An incident or maintenance team may need better intake, triage, and knowledge retrieval; the workflow and user access must be researched before proposing a solution.

The first hypothesis is close to developer tooling. The other two may better test product discovery in an unfamiliar business domain. Do not choose based on trendiness alone.

## Candidate selection criteria

- A clearly described user and recurring workflow.
- Evidence of frequency, delay, cost, error, or other measurable pain.
- A realistic path to observe or interview users; public reports alone are not enough.
- A useful first slice that can be built and evaluated without pretending to replace a whole enterprise system.
- A meaningful reason to use AI, with a way to measure usefulness and handle incorrect output.
- Enough engineering depth in the actual solution: data model, APIs, concurrency or async work where needed, persistence, failure handling, access/privacy boundaries, and observability.

## Product-form decision to explore

Compare a responsive web application, an embeddable chat component/API, and a native app against the selected customer-support workflow. For a first demonstrable product, the web app can include two views (customer simulation and agent/supervisor workspace) while the backend exposes APIs that could later support integrations. Keep this as a recommendation until the workflow and demo audience are agreed.

## Sources consulted

- DORA Research, “2025 Report”: https://dora.dev/research/2025/dora-report/
- OpenAI, “The State of Enterprise AI | 2025 Report”: https://openai.com/business/guides-and-resources/the-state-of-enterprise-ai-2025-report/
- Salesforce, “State of Service, Seventh Edition”: https://www.salesforce.com/service/resources/state-of-service-report/
- NIST, “Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile” (NIST AI 600-1): https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
