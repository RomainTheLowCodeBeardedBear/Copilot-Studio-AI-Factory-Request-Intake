# What the live Agentathon demonstrated

On 25 November 2026 the HR scenario reached the transmission tool. The captured conversation shows Boussole finding two related agents, distinguishing their audience, presenting a summary and waiting for permission. After the tool call, the agent reported that the request was saved as SharePoint item 4. It also reported that the tool returned neither a DEM reference nor a recipient. The conversation therefore did not confirm transmission.

## What to inspect when reproducing the run

| Evidence | What it establishes |
|---|---|
| Catalogue candidates and the follow-up about store staff | The interview used existing agents and audience restrictions. |
| Summary followed by an explicit employee reply | The visible conversation included a consent step. |
| SharePoint creation output | A record exists and has a numeric item ID. |
| Updated `DemandeID` and mapped agent-flow output | The agent can give the employee a usable business reference. |
| Resolved recipient, Teams or Outlook execution and actual delivery | The intended handover reached its destination. |

Use `demo/captures/2026-11-25_16h04_48.png` in the French kit to compare the original response with a new run. If a later step fails, preserve the record and inspect the flow execution before retrying. The original screenshot does not establish whether a Teams card or an email was delivered. The distinction matters in a pilot: “we saved your request” and “the factory received it” are different promises.

For a live presentation, have one person play the employee while a second person checks the registry and channel. Ask the audience to predict which team receives the case before opening the matching rule. This makes the business logic visible even if a connector fails.

[Workshop overview](../README.md) · [Next guide: Extend intake into an AI factory service](11-factory-roadmap.md)
