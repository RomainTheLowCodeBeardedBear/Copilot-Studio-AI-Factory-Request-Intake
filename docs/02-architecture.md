# Follow a request from conversation to handover

A successful conversation can finish with an existing agent, an enhancement request, an Agent Builder starter brief, a Copilot Studio project brief or guidance to use a simpler approach. These outcomes rely on different evidence.

```mermaid
flowchart TD
 A[Employee describes a need] --> B[Clarify audience and outcome]
 B --> C[Search agent catalogue]
 C -->|Full coverage| D[Explain how to use the existing agent]
 C -->|Gap| E[Qualify the remaining need]
 E --> F[Run decision script]
 F --> G[Explain recommendation]
 G -->|Employee wants a handover| H[Show request summary]
 H -->|Explicit agreement| I[Flow selects owner and records request]
 I --> J[Return reference and notification outcome]
```

## Three decisions with different owners

| Decision | Evidence | Where to change it |
|---|---|---|
| Does an existing agent cover the work? | Catalogue entries, actions, audience, exclusions and the employee’s objective | Catalogue content and search skill |
| What platform and effort fit the gap? | Structured criteria extracted from the conversation | Decision script, skill references and dated capability guide |
| Who receives the case? | Orientation, effort, review flag, business domain and first matching active rule | SharePoint routing list |

Follow Sophie’s request. A head-office HR assistant matches her subject. Its audience and access channel rule out direct reuse for seasonal shop workers. The script explains the platform decision. Only after Sophie reviews the summary and consents does the flow select a recipient. The name of an AI platform alone cannot tell Sophie who owns her request.

## Find the component responsible for an unexpected result

Inspect the returned catalogue rows before changing the search prompt. Replay the structured inputs before changing the decision script. Inspect rule priority before changing a correctly recommended platform. For a missing receipt, compare the SharePoint item ID, the business reference and the flow outputs. Each observation narrows the diagnosis to one handover.

[Workshop overview](../README.md) · [Next guide: Build the Contoso workshop environment](03-workshop-setup.md)
