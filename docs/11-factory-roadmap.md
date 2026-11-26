# Extend intake into an AI factory service

Once a request has been qualified, the next employee question is often “What do I do now?” The following are proposed extensions to the Agentathon design. Each has a different integration point and a concrete acceptance test.

## 1. Connect implementation knowledge

Start with `preparer-la-suite`. For Mehdi’s SharePoint use case, retrieve the factory’s reviewed Agent Builder guide and return the first actionable step, prerequisites and a source link. Catalogue each guide by platform, audience, owner and review date. An unsupported scenario should identify the question for a specialist rather than invent setup instructions.

**Acceptance test:** the same platform decision yields a beginner guide for a first-time maker and a more technical reference for an experienced maker. Both refer to current, accessible internal material.

## 2. Create and track factory tickets

Add a confirmed handover from the transmission flow to Azure DevOps, Jira or ServiceNow. Map the business need, audience, requirements, rationale and assigned role into the destination’s required fields. Choose which system owns status changes. Store the external ticket ID beside the DEM reference, and return a link only where the requester has access.

**Acceptance test:** if the ticket is created but the confirmation email fails, retrying the notification preserves a single ticket. The employee can use the original DEM number for follow-up.

## 3. Route support and enhancement requests

“My agent stopped finding the policy yesterday” describes a service issue. “Can it also submit the form?” describes an enhancement. Use the catalogue to identify the agent and its owner. For support, collect the affected channel, expected behaviour and a minimal example, then show the report for confirmation. For an enhancement, keep the existing coverage assessment and route to the product owner.

**Acceptance test:** both statements about the same agent reach the appropriate queue, and the support report excludes unrelated conversation history.

## 4. Recommend training or office hours

An employee can have a viable Agent Builder use case and still need a first guided session. Connect a training catalogue with prerequisites, audience, language and registration links. Offer a workshop or office hour when it addresses the person’s specific gap. Treat registration as a separate user action from submitting a request.

**Acceptance test:** two employees with the same use case receive different next steps based on their stated experience. Neither is automatically enrolled.

Choose the first extension by observing what happens after intake. Repeated requests for setup help justify knowledge and training. Manual re-entry into a delivery backlog justifies ticket integration. Repeated reports of broken existing agents justify the support branch.

[Workshop overview](../README.md)
