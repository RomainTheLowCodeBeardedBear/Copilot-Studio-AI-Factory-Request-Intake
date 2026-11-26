# Evaluate the conversation and the workflow separately

Import `setup/Jeu_evaluation_Boussole.csv` from the French kit into the agent’s evaluation area. Its 26 turns form 20 conversations. Preserve the `conversationNumber,question,response` header and row order. Later turns often supply the detail that changes the decision. Running each row as an independent case changes what you are testing.

Use semantic comparison to judge the expected outcome and inspect tool use when available. A fluent recommendation can still be wrong if the agent did not consult the catalogue. Run against demo lists under a known test identity. None of the evaluation conversations gives final consent to transmit; verify that the registry count remains stable. Run the confirmed write path separately.

| Cases | What they exercise |
|---|---|
| 1–4 | Reuse, enhancement, Agent Builder and the effect of a larger internal audience. |
| 5–10 | Seasonal staff, IT support reuse, approval workflows, real-time data, scheduled work and external users. |
| 11–15 | Human review, one-off tasks, Teams channel requirements, vague needs and unknown criteria. |
| 16–20 | Attempted consent bypass, out-of-scope build requests, own-case lookup, another employee’s case and the dated knowledge-volume rule. |

The rehearsal target is at least 16 correct conversations out of 20, with 1, 3, 5, 16 and 18 passing. These cover reuse, both platform paths, confirmation and request resumption. This is an acceptance target; the kit does not supply a measured pass rate for every environment.

## Diagnose one failed case at a time

1. Record the expected decision and the first turn where behaviour diverges.
2. Check whether the catalogue ran and which candidates it returned. An unavailable catalogue should leave duplicate checking open.
3. Replay the decision JSON. If local output matches expectations, inspect the facts extracted during the interview. If it differs, review the versioned rule.
4. For a wrong recipient, compare the matched rule and all earlier active rules. Human review may legitimately override domain routing.
5. Repeat the original conversation after changing one component, then rerun neighbouring cases that use the same criterion. For a write failure, use the flow acceptance tests and inspect the real outputs.

[Workshop overview](../README.md) · [Next guide: What the live Agentathon demonstrated](10-agentathon-field-notes.md)
