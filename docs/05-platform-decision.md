# Reproduce the platform and effort decision

The workshop’s capability assumptions are dated **25 November 2026**. Treat them as a versioned input when adapting the project. Start with “What happens after the user gets an answer?” A person reusing a summary in a proposal has a different requirement from an agent submitting a record or triggering approval.

## Run the example without a tenant

From the French kit root:

```bash
python agent/evaluer-orientation/scripts/decide.py --input agent/evaluer-orientation/assets/exemple-entree.json
```

The supplied example represents 12 licensed internal users, one SharePoint source and no system action. The verified result is `AGENT_BUILDER`, effort `S`, zero effort points and no human review. Save a second copy, set `utilisateurs_sans_compte_m365` to `true`, specify the web channel and run it again. Read `criteres_bloquants`, `conditions` and `explication` before looking at the label. The change in access requirements explains the platform decision.

## Read the result at three levels

- **Coverage and platform.** Full reuse, an enhancement and a new build have different owners. For a new build, the workshop checks actions, sources, channel, authentication, triggers, workflow and lifecycle requirements.
- **Effort.** The workshop scores S at 0–2 points, M at 3–5, L at 6–8 and XL at 9 or more. For example, 51–500 users contribute one point; a workflow or approval contributes two. A larger internal audience can change delivery effort while preserving the same platform.
- **Review.** Sensitive personal data, decisions about people or an autonomous write can require human review. The routing list gives that flag priority over normal delivery assignment.

To diagnose a disagreement, save the actual criteria supplied to the script, replay them, and compare with the conversation. Correct missing context in the interview skill. Correct a stale capability assumption in the script, the reference document and the expected evaluations together. Changing the routing list only changes the receiving team.

[Workshop overview](../README.md) · [Next guide: Build the request transmission flow](06-transmission-flow.md)
