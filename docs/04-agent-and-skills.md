# Configure the agent, six skills and four tools

Create **Boussole Agents** with French as its conversation language and Microsoft Entra ID authentication. The workshop uses the Microsoft Copilot harness. Copy `agent/prompt_global_Boussole_Agents.md` into the agent instructions and add the **Référentiel** library as knowledge. Allow it to finish indexing. The workshop configuration removes Work IQ or limits it to reading so request writes go through the designated flow.

## What to import

Import each of the six ZIP files in `agent/` as a separate skill. Its neighbouring directory exposes the editable source. When repackaging a skill, keep `SKILL.md` at the ZIP root. Include the script, example input and references in `evaluer-orientation`.

| Skill | Trigger | What the employee should experience |
|---|---|---|
| cadrer-besoin-agent | A new idea | One or two questions per turn, enough context to start searching. |
| rechercher-agent-existant | Problem, expected result and audience are understood | A comparison of real candidates and their coverage. |
| evaluer-orientation | A gap or decision remains | An explanation backed by a reproducible script result. |
| transmettre-demande | The employee wants to proceed | A summary, a separate confirmation turn and a receipt from the tool. |
| preparer-la-suite | The employee asks how to proceed | A useful starting point tailored to the orientation. |
| reprendre-demande | A DEM reference is mentioned | An identity check and a status update or proposed addition. |

## Bind the tools by their French names

| Exact tool name | Binding | First test |
|---|---|---|
| Lister le catalogue des agents | SharePoint Get items on Catalogue_Agents; filter `Statut ne 'Retiré'` | AG-004 appears for expense guidance. AG-016 is excluded. |
| Obtenir mon profil | Office 365 Users, Get my profile (V2) in the caller’s context | Two testers receive different, correct profiles. |
| Consulter une demande | Look up one DemandeID and verify ownership before returning details | Test both demo references with the presenter account. |
| Enregistrer et transmettre la demande | Agent flow with SharePoint, Teams and Outlook connections | Preparing a summary leaves the registry unchanged. |

Start a fresh test chat with Claire’s expense question. Inspect the tool trace. If AG-004 never reaches the agent, correct the connection or query. If it was returned but the answer overlooks it, inspect the candidate comparison and the active skill. This first check is useful before the transmission flow exists.

[Workshop overview](../README.md) · [Next guide: Reproduce the platform and effort decision](05-platform-decision.md)
