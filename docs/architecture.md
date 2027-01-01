# Architecture Sketch

**Status:** provisional design, subject to product discovery and technical review.

## Product shape

The first demonstrable product is a responsive web application with two views over one conversation:

1. A customer-facing chat simulation.
2. A support-agent workspace that receives the handoff and its context.

The project targets support teams. The specific industry, team size, channel, and support request type remain open.

## High-level structure

```mermaid
flowchart LR
    Customer[Customer chat view] --> API[FastAPI application]
    Agent[Support workspace] --> API
    API --> Workflow[Conversation and handoff workflow]
    Workflow --> DB[(PostgreSQL)]
    Workflow --> AI[AI adapter]
    AI --> Model[Configured model provider]
    Workflow --> Worker[Background worker]
    Worker --> DB
    Worker --> AI
```

This is a modular monolith for the first version. Separate services would add deployment and debugging cost before the product workflow is validated.

## Main modules

- **Web UI:** customer chat simulation and agent workspace; role-specific screens share conversation state.
- **API/application layer:** validates requests, enforces access rules, and coordinates domain operations.
- **Conversation workflow:** tracks messages, failed attempts, explicit requests for a person, handoff status, and agent ownership.
- **AI adapter:** provides structured summaries and response suggestions using conversation evidence. Keep provider-specific code behind one interface.
- **Persistence:** stores conversations, messages, handoff events, AI suggestions, and agent actions.
- **Background worker:** performs slow summarization or evaluation work without blocking the customer's immediate interaction.

## Handoff flow

1. A customer describes an issue in the chat view.
2. The assistant may use approved support material and record the steps tried.
3. A handoff can be triggered by an explicit human request, repeated unresolved attempts, or a support rule. Any model-based signal is advisory and must not be presented as a certain reading of the customer's emotions.
4. The system creates a handoff record and produces a structured summary: customer goal, attempted steps, observed result, unresolved question, and reason for handoff.
5. An agent reviews the summary, takes ownership, and continues the conversation. The customer should not need to repeat known details.
6. Agent actions and handoff outcomes are retained for audit and later quality review.

## Data and state

Initial entities likely include `Conversation`, `Message`, `Handoff`, `HandoffEvent`, and `AgentAction`. The implementation should use explicit states (for example `active`, `waiting_for_agent`, `assigned`, `resolved`) and validate allowed transitions. Final schemas should follow the selected workflow.

## Reliability and AI behavior

- Persist the handoff before asking a model to summarize it, so the conversation is not lost if the model provider fails.
- Treat model summaries as suggestions; preserve source message references and allow agent correction.
- Use request timeouts and clear fallback behavior. If AI is unavailable, provide the raw conversation and allow manual handoff.
- Avoid asserting that the model knows a customer's emotional state. Prefer observable facts such as repeated failed steps or an explicit request for a person.
- Keep secrets out of source control and avoid sending unnecessary customer information to a model provider.

## Provisional technology choices

- **Backend:** Python + FastAPI.
- **Frontend:** framework not selected yet; choose after the two-screen interaction is sketched.
- **Database:** PostgreSQL is the leading candidate for durable relational workflow state.
- **Worker/queue:** one worker process is sufficient for a first vertical slice. Select a durable queue only after deciding the required delivery and retry guarantees; do not add Redis solely for a résumé keyword.
- **AI:** provider adapter with a structured output contract; provider and model remain open.
- **Deployment:** Docker Compose is a likely local demonstration path, to be decided during technical review.

## First-version boundaries

- No native mobile client.
- No live integration with a commercial helpdesk or messaging channel; use a simulator or documented mock API.
- No autonomous refund, account, or other high-impact action.
- No promise of accurate emotion detection.
- No microservice split before there is a measured reason.

## Measures to validate

Candidate measures include how often a customer must repeat information after handoff, time for an agent to understand the issue, whether the handoff contains the key facts, and whether the issue is resolved. These need a realistic scenario set and later practitioner feedback before they become acceptance targets.
