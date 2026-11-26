# Build the Contoso workshop environment

Use a test environment with Copilot Studio skills and agent flows, a SharePoint team site, a Teams team and a mailbox for notifications. Identify a presenter and a second tester. You will need both identities to distinguish successful case lookup from disclosure to the wrong employee. Paths on this page are relative to the extracted French kit.

## Place the files where they are consumed

Create a team site named **Agents – Gouvernance et Factory**. Create its **Référentiel** library and upload the three Word documents from `connaissances/`: the Contoso governance policy, platform capabilities and routing guidance. The project proposal, workflow specification, evaluation answers and demo script belong with the workshop facilitators. The workbook in `demo/` helps people inspect the mock data before import.

Create the lists below from the CSV files in `setup/`. Compare internal names and field types with `Schema_Listes.csv` before building filters or writing expressions.

| SharePoint list | Source | Check |
|---|---|---|
| Catalogue_Agents | Catalogue_Agents.csv | 18 records. AG-016 has the retired status. |
| Regles_Routage | Regles_Routage.csv | 12 rows. `Actif` is Yes/No; `Priorite` and `SLA_jours` are numbers. RR-99 is the final fallback. |
| Demandes_Agents | Demandes_Agents_exemples.csv | Import the three entries first into a fresh list. Assign DEM-2026-0003 to the presenter and keep a different owner on DEM-2026-0002. |

In team **Factory Agents**, create channels **Gouvernance**, **Demandes Copilot Studio** and **Demandes Agent Builder**. For Teams rules, populate `Canal_Teams_ID` from the channel link. Replace fictional destination and copy addresses with test mailboxes you control.

## Optional provisioning script

From the kit root, use PowerShell 7.4 or later, PnP.PowerShell, an Entra app for interactive PnP authentication and an account with appropriate site permissions.

```powershell
./setup/Provision-BoussoleDemo.ps1 -SiteUrl "https://<tenant>.sharepoint.com/sites/AgentsGouvernance" `
  -ClientId "<PnP-app-id>" -Domaine "<tenant-domain>" `
  -PresentateurNom "<presenter>" -PresentateurEmail "<test-address>" `
  -DossierReferentiel "./connaissances" -RestreindreDemandes
```

The script skips imports into a populated list. After an interrupted run, check all three counts and verify membership permissions directly. Read-only list permissions can still allow a user to read someone else’s request. The original script still requires validation on a test tenant. Teams channels, mailbox permissions and service connections are separate setup steps.

[Workshop overview](../README.md) · [Next guide: Configure the agent, six skills and four tools](04-agent-and-skills.md)
