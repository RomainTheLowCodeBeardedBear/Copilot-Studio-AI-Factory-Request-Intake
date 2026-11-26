# Verify identity and case ownership

The catalogue helps everyone discover agents. The request registry can contain employee details, sensitive business needs and private follow-up notes. An employee who knows a request number must still pass an ownership check before learning its contents.

| Operation | Identity that matters | Observable check |
|---|---|---|
| Read the employee profile | The person in the conversation | Two test accounts see their own names and departments. |
| Create or route a request | The flow connection authorized to write | The employee can submit without editing the routing list. |
| Read an existing case | Trusted caller identity and recorded owner | Lookup returns details only when the case belongs to the caller. |
| Append a supplement | Ownership checked again at write time | One existing item gains a dated note and retains its original reference. |

## Run the two-account test

Assign DEM-2026-0003 to the presenter. Leave DEM-2026-0002 with a different fictional owner. Ask for the first case and compare the answer with its recorded status, recipient and indicative response time. Then ask for the second case by its valid reference. The response should disclose no title, status, history or recipient. Finally add a confirmed supplement to the first case and check that the number of list items stays constant.

The workshop specification describes a connector lookup and a profile comparison in the skill. For a pilot with real employee data, enforce access in SharePoint permissions or in a trusted service before returning fields. Test direct SharePoint access from the second account too. Removing write permissions alone does not restrict reading. Never treat a requester address typed in free text as proof of identity.

[Workshop overview](../README.md) · [Next guide: Run the three Agentathon demonstrations](08-demo-walkthrough.md)
