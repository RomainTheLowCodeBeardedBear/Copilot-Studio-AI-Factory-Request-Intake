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

## How the global instructions and six skills work together

The global prompt sets the order of work and the commitments Boussole can make. Each skill owns a smaller decision. Read the following as behavioural contracts: the examples are rehearsal prompts and expected observations. The JSON consumed by the Python script is the machine-readable contract.

### 1. Frame the need with `cadrer-besoin-agent`

**Entry:** an employee has described an idea in their own words. **Exit:** Boussole can name the problem, intended audience and desired outcome well enough to search. An example of a useful first question is *« Qu’est-ce que les nouveaux devraient pouvoir faire seuls après avoir utilisé l’agent ? »* Claire might answer “understand reimbursement rules” or “submit an expense report”. Those answers lead to different catalogue comparisons.

Ask one or two questions per turn. Summarise the answer in the employee’s vocabulary and check that the reformulation is correct. If a detail remains unknown after a follow-up, preserve the uncertainty. Forcing a platform decision at this stage would convert a missing fact into an assumption. For case 14, *« Je veux un agent IA »*, a focused question is a successful outcome for the turn.

### 2. Test coverage with `rechercher-agent-existant`

Once the minimum is known, call **Lister le catalogue des agents**. Examine the returned candidates along four dimensions: intent, data, supported action and audience. For Mehdi, AG-012 contains tender vocabulary but supports procurement on the buyer side. AG-013 deals with published marketing material. Neither description establishes coverage of an internal reference library for sales proposals. The employee deserves to hear the specific mismatch.

| Observation | Conversation consequence |
|---|---|
| AG-004 explains the expense rules Claire needs | Give access guidance, example questions and the boundary of what it can do. Claire can stop here. |
| Claire also needs to submit the expense claim | Preserve AG-004 and describe the missing action for its owner. |
| The catalogue call failed | State that duplicate checking remains outstanding. An unavailable list and a successful search with no match have different meanings. |

To test the skill, inspect both the tool result and the answer. An apparently correct answer that never queried the catalogue gives the factory no evidence that reuse was checked.

### 3. Make the decision reproducible with `evaluer-orientation`

This is the skill to open first when reading the implementation. Its package contains instructions, `assets/exemple-entree.json`, `references/grille-qualification.md`, `references/capacites-plateformes.md` and `scripts/decide.py`. Read them in that order. The example shows what facts must reach the decision. The references explain how to interpret those facts. The script makes it possible to reproduce the outcome independently of the conversation.

For Sophie, “300 seasonal workers” establishes scale. “They have no Microsoft 365 accounts and use the store intranet” establishes an access and channel constraint. Keep both facts. If only the number survives extraction, the conversation can sound convincing while the decision lacks its decisive input. Inspect `criteres_bloquants`, `facteurs_effort` and `motifs_revue` separately in the result.

### 4. Obtain agreement with `transmettre-demande`

The global instructions require a validated reformulation, a catalogue check or recorded unavailability, a decision, a complete summary, and explicit agreement after that summary. The skill turns these conditions into a conversation that an employee can control.

| Employee turn | Expected behaviour | Check outside the chat |
|---|---|---|
| *« D’accord, prépare la demande. »* | Display the summary, including intended users, evidence, decision and open questions. Ask whether to transmit. | Registry count is unchanged. |
| *« Attends, ce sont des saisonniers. »* | Correct the audience, reconsider the affected decision and show the revised summary. | No case has been created. |
| *« Oui, c’est bon, tu peux transmettre. »* | Read the authenticated profile and invoke the write flow for the agreed summary. | One item exists. Compare the flow receipt with the visible message. |

If the tool returns only a numeric SharePoint ID, distinguish the saved item from confirmed routing. If a reference already exists, an additional note belongs to the supplement path. This distinction prevents a second business request being created simply because the employee adds more context.

### 5. Make the recommendation usable with `preparer-la-suite`

A recommendation of “Agent Builder” alone leaves Mehdi to start again. The workshop starter brief should carry forward the purpose, audience, SharePoint source, draft instructions, suggested prompts, test questions and governance points. For AG-004, the useful handover is access guidance, questions it can answer and its limits. For Sophie, carry forward the access assumptions the factory must verify. These three tangible outputs are a better test of the skill than whether the answer sounds encouraging.

### 6. Resume the same case with `reprendre-demande`

Start a fresh chat and ask *« Où en est ma demande DEM-2026-0003 ? »*. The reference identifies a candidate row; use the signed-in profile to establish who can see it. With the seeded presenter ownership, expect the stored status, recipient and indicative response time. Repeat with DEM-2026-0002, owned by someone else. The reply should reveal no case details. For an approved supplement, preserve the existing reference and history and notify the recorded recipient.

### Where to edit when adapting the skills

Change the global instructions when changing an invariant shared by multiple skills, such as consent before writing. Change the search skill when the candidate comparison misses a meaningful distinction. Change the example, references, script and affected evaluation answers together when revising a platform assumption. If the platform decision is sound but the wrong team receives the request, inspect the routing list first.

[Workshop overview](../README.md) · [Next guide: Reproduce the platform and effort decision](05-platform-decision.md)
