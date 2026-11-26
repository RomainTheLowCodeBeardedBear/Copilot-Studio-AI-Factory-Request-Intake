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

## A maker lab: change one fact and trace the consequence

Keep the supplied example intact. From the kit root, the following Python experiment builds each variation from that same baseline and prints a compact comparison. It invokes the workshop script through its documented CLI. Run it locally with Python 3; the observations below are workshop expectations.

```python
import json
import subprocess
import sys
from pathlib import Path

skill = Path("agent/evaluer-orientation")
baseline = json.loads((skill / "assets/exemple-entree.json").read_text(encoding="utf-8"))
experiments = [
    ("Mehdi: twelve internal users", {}),
    ("Rollout to 300 internal users", {"nb_utilisateurs": 300}),
    ("Approval now required", {"workflow_approbation": True}),
    ("Store access without M365 accounts", {
        "nb_utilisateurs": 300,
        "utilisateurs_sans_compte_m365": True,
        "canal": ["web"],
    }),
]
for label, changes in experiments:
    criteria = {**baseline, **changes}
    run = subprocess.run(
        [sys.executable, str(skill / "scripts/decide.py"), "--json",
         json.dumps(criteria, ensure_ascii=False)],
        check=True, capture_output=True, text=True, encoding="utf-8",
    )
    result = json.loads(run.stdout)
    print(label, {field: result[field] for field in (
        "orientation", "effort", "points_effort", "criteres_bloquants",
        "revue_humaine", "porteur_realisation",
    )})
```

For the baseline, expect Agent Builder, zero points and effort S. At 300 internal users, the audience contributes one point, still in S. Moving approval into the agent’s remit introduces a platform constraint as well as an effort factor. The final row is a **paired access scenario**: both the account constraint and web channel are explicit, as in Sophie’s interview. It represents a different audience; keep “external users” and “internal seasonal workers without accounts” distinct.

### Reconstruct an effort estimate

| Input from the interview | Workshop points |
|---|---|
| 2–3 sources / 4 or more sources | 1 / 2 |
| 1–2 actions / 3 or more actions | 2 / 3 |
| Workflow or approval / autonomous trigger / integration outside Microsoft 365 | 2 for each applicable factor |
| 51–500 users / over 500 | 1 / 2 |
| External users / users without Microsoft 365 accounts | 2 / 1 |
| Confidential / highly confidential data | 1 / 2 |
| Managed application lifecycle required | 1 |

Compare the returned `points_effort` with `facteurs_effort` before explaining the band to the employee. Two requests can both be S while targeting different platforms. In the store example, 300 users and the absence of Microsoft 365 accounts can account for two effort points. The channel and account requirements still matter to platform choice.

### Understand what the script cannot discover

A score is reproducible only for the criteria it was given. Suppose the employee says, “the reference documents are in SharePoint, and I copy the result into my proposal”. Recording a system write in `actions_systeme` would turn a human action into an agent action. Ask who performs the step and inspect the actual JSON before adjusting a threshold. Conversely, a blank answer about data sensitivity should remain open for qualification. Review `a_confirmer`, `sous_reserve` and `motifs_revue` before presenting an unconditional recommendation.

The script output is also a useful ownership boundary. `porteur_realisation` describes a delivery profile, such as an accompanied maker. The selected routing rule supplies the named recipient. A new HR contact can therefore be introduced through RR-45 without rewriting an effort calculation.

[Workshop overview](../README.md) · [Next guide: Build the request transmission flow](06-transmission-flow.md)
