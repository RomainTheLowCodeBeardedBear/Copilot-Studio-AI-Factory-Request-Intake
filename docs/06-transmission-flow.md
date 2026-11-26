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

[Workshop overview](../README.md) · [Next guide: Verify identity and case ownership](07-identity-and-access.md)
