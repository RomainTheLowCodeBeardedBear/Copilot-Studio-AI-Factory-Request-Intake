# Build the request transmission flow

Name the agent tool **Enregistrer et transmettre la demande**. Build the round trip first: call the flow, create a test record, assign a DEM reference and return it to the conversation. Add routing and notifications once that response is visible. This order lets you tell whether a missing receipt originates in storage or in the return mapping.

## Define the contract

| Group | Inputs |
|---|---|
| Operation | `mode` (`creer` or `completer`), Boolean `confirmation_utilisateur`, and `demande_id` for an update |
| Requester | `demandeur_nom`, `demandeur_email`, `demandeur_service` from the verified user profile |
| Business case | `titre`, `domaine`, `besoin_reformule`, `utilisateurs_cibles`, `nb_utilisateurs`, `licences` |
| Requirements | `sources_donnees`, `actions_attendues`, `declenchement`, `canal_souhaite`, `sensibilite` |
| Existing agents | `agents_evalues`, `agent_existant_id`, `couverture_existant`, `catalogue_disponible`, `proprietaire_agent_email` |
| Decision | `orientation`, `plateforme_recommandee`, `effort`, `criteres_bloquants`, `conditions`, `a_confirmer`, `revue_humaine`, `motifs_revue`, `porteur_realisation`, `justification`, `recap_markdown` |

Return `demande_id`, `statut`, `destinataire_role`, `destinataire_nom`, `canal_notification`, `sla_jours`, `message_utilisateur` and `erreur`. Keep the user-facing message aligned with the actions already completed.

## Validate and resolve the owner

1. Compose **Demande**, mapping each named key from the trigger. Validate the operation and explicit confirmation before writing. For creation require at least a title, reformulated need, authenticated requester, orientation and summary. For a supplement require a reference, the authenticated requester and the proposed additional text.
2. In the create branch, read active rows from **Regles_Routage** with `Actif eq 1`, ordered by `Priorite asc`. For the workshop dataset a maximum of 100 is sufficient.
3. Filter the returned `value` array. Empty rule conditions accept any value for that dimension; populated conditions must all match. This is the workshop expression for **Filtrer_les_regles**:

```text
@and(
or(empty(item()?['Condition_Orientation']),
equals(item()?['Condition_Orientation'], outputs('Demande')?['orientation'])),
or(empty(item()?['Condition_Effort']),
contains(concat(';', item()?['Condition_Effort'], ';'), concat(';', outputs('Demande')?['effort'], ';'))),
or(empty(item()?['Condition_Revue']),
equals(item()?['Condition_Revue'], if(equals(outputs('Demande')?['revue_humaine'], true), 'Oui', 'Non'))),
or(empty(item()?['Condition_Porteur']),
contains(toLower(coalesce(outputs('Demande')?['porteur_realisation'], '')), toLower(item()?['Condition_Porteur']))),
or(empty(item()?['Condition_Domaine']),
equals(item()?['Condition_Domaine'], outputs('Demande')?['domaine']))
)
```

4. Take the first matching rule. RR-10 sends review cases to governance. RR-20 sends enhancements to the existing agent owner, with a CoE fallback. RR-30 and RR-40 separate larger and smaller Copilot Studio projects. RR-45 through RR-47 take domain-specific accompanied requests before RR-50. Keep unconditional RR-99 last. Return a configuration error if no rule matches.

## Persist and acknowledge

Create the SharePoint item with the validated inputs, selected recipient, initial status and SLA. Map Boolean columns to actual Booleans and choice fields to the values in the schema. Use the returned item ID to update that same record with its business reference:

```text
concat('DEM-', formatDateTime(utcNow(), 'yyyy'), '-', formatNumber(body('Creer_demande')?['ID'], '0000'))
```

For Teams, use `setup/carte_teams_nouvelle_demande.json` in a Compose action named **Carte** and pass `string(outputs('Carte'))` to the channel post. For an email rule, use its destination and optional copy address. Build requester confirmation from `setup/modele_email_confirmation.html`. Weekly-summary and no-notification rules do not post an immediate card.

For `completer`, retrieve the case, verify ownership, append dated text to `Historique`, preserve its status and number, and notify its recorded recipient. A failed notification after successful creation is a partial success: record the affected item, check the registry before retrying, and tell the employee which operation remains unconfirmed.

## Acceptance checks

| Test | Expected observation |
|---|---|
| Confirmation false or mandatory title/need missing | Explicit input error; registry count unchanged. |
| Copilot Studio, effort S, no review | RR-40 selects the maker channel. |
| Accompanied Agent Builder request for HR | RR-45 selects the HR contact before the general contact. |
| Enhance AG-009 | RR-20 selects the catalogue owner. |
| Human review required | RR-10 takes precedence over a platform-specific rule. |
| Supplement own case, then try another employee’s case | The first history changes; the second returns no case details. |
| Rules read fails on a test connection | Error response; inspect the execution to determine which actions completed. |

## Walk three requests through the same rule list

The query reads active rules in ascending priority. The array filter keeps a rule when every populated condition matches. The first surviving row wins. To debug a particular handover, capture the input, ordered rule IDs, surviving IDs and chosen recipient in a test run.

| Incoming dossier | How priority resolves it | What the maker should inspect |
|---|---|---|
| Sophie: Copilot Studio, effort S, no review | RR-10 drops out because review is false. RR-30 covers L/XL. RR-40 matches S/M before the unconditional RR-99. | The selected rule’s channel ID, maker role and SLA are written to the dossier or used for notification. |
| Agent Builder, accompanied delivery, HR domain | RR-45 matches the domain before the generic accompanied rule RR-50. Both can describe a valid recipient. | Compare the **first** surviving rule with what the chat reports. |
| Enhancement to AG-009, human review required | RR-10 takes precedence over RR-20. Without review, RR-20 resolves the existing agent owner from the catalogue. | Verify who actually receives the dossier, especially if the catalogue owner is missing. |

A useful workshop exercise is to change only RR-40 in a test list. Record its original channel and destination, switch delivery to a test email address, submit a new agreed request and restore the rule. The platform explanation and effort should remain stable. The receiving channel should follow the changed rule. This demonstrates why the prompt can stay unchanged when the organisation changes its delivery process.

### Map business values to the right SharePoint fields

| Source of truth | Examples of destination values | Failure symptom |
|---|---|---|
| Verified caller profile | `Demandeur_nom`, `Demandeur_email`, `Demandeur_service` | Follow-up works for the maker account only, or lookup refuses the rightful requester. |
| Interview and catalogue | `Besoin_reformule`, `Actions_attendues`, `Agents_evalues`, `Agent_existant_id` | The receiving team sees a platform name but cannot tell what gap it must deliver. |
| Decision output | `Orientation`, `Effort`, `Criteres_bloquants`, `Revue_humaine` | The filter receives a friendly label where it expects a code, or a string where it expects a Boolean. |
| Selected rule and owner lookup | `Destinataire_role`, `Destinataire_nom`, `Destinataire_email`, `SLA_jours`, initial status | The record is created correctly but the wrong team is notified. |
| Create/update actions | Numeric list ID, then `DemandeID` | The employee receives “item 4” and cannot resume the case with its business reference. |

### Read a partial execution without creating a duplicate

1. Locate **Creer_demande** in run history. If it returned an ID, inspect that exact row. Record creation is already an observed side effect.
2. Inspect **Mettre_a_jour_DemandeID**. Confirm that it updated the same numeric ID and that the business reference is present on the row.
3. Compare **Destinataire** with the selected rule and catalogue owner. For Teams, check the channel ID supplied to the connector. For email, check the resolved address and sending connection.
4. Inspect **Repondre_creation**. Verify that the business reference and recipient fields are bound to outputs visible to the agent. A successful SharePoint action alone cannot populate the chat response.
5. If a notification failed, finish or recover that step using the existing reference. For a production pilot, add a request correlation key and a durable notification state before allowing automatic retries of a partially completed write. These are extensions to the hackathon flow.

Use distinct employee messages for “saved”, “assigned” and “notification confirmed” when those states can differ. A catch branch reached after creation cannot safely claim that nothing was recorded. This is the design implication of the item 4 observation in the field notes.

[Workshop overview](../README.md) · [Next guide: Verify identity and case ownership](07-identity-and-access.md)
