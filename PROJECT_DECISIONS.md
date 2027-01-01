# Project decisions and working memory

## Agreed so far

- Goal: build a substantial, user-centered project that demonstrates product judgment, backend engineering, and useful AI integration. The project should address a need beyond the user's personal study workflow.
- Customer-support teams are the **provisional exploration domain**. The specific segment, recurring workflow, and product are not yet selected or validated. Prior ideas (reliable task scheduler, compiler lab, AI-assisted systems lab) remain discussion candidates, not decisions.
- The user observes that customer-service AI often answers information requests but can miss the emotional need in moments of frustration, especially when it offers canned apologies without resolving the issue or making a useful human handoff. Record this as a product hypothesis grounded in the user's experience, to validate with support workers and customers.
- The user prefers Python for this project.
- Provisional V1 presentation: responsive web app with a customer chat simulation and a support-agent workspace sharing the same conversation and handoff flow. Native mobile app and outsourced operations are outside the first version.
- Provisional architecture direction: Python backend and a modular monolith. Specific frontend framework, persistence details, and AI provider remain open for technical review.
- AI may lead scaffolding and repetitive implementation. The user wants to retain ownership of architecture, data flow, important code paths, tests, debugging, and small modifications so they can explain and defend the work.
- Plan several interaction rounds: discovery and立项, technical review, decomposition, implementation, verification, release, and retrospective. The first month can target a coherent first release; the overall project may continue longer.

## Open decisions

1. Which support segment and workflow should the project serve?
2. What concrete pain is frequent or costly enough to solve, and what evidence supports it?
3. What is the smallest useful first release and how will its value be measured?
4. Which exact customer-support segment and request type will anchor the demo?
5. Which system and AI capabilities are required by that product rather than added for technology display?
6. Which frontend framework and AI provider fit the validated workflow and available constraints?

## Current next step

Compare a small set of externally relevant product hypotheses. Use public evidence to find promising areas, then validate the actual workflow with accessible practitioners or users before selecting one.
