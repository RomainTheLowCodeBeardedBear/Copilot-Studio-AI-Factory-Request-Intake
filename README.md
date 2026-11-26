# Boussole Agents · AI factory request intake with Copilot Studio

An employee asks for “a small HR agent”. The company already has one for head office. Will it work for seasonal staff on shared tablets? **Boussole Agents** asks the questions that settle reuse, platform choice and ownership. When a handover is needed, the employee reviews the request before it goes to the factory.

Built during the **public Agentathon at Microsoft on 25 November 2026**, this project uses a fictional Contoso catalogue, governance policy and routing model. The implementation guides are in English. The original agent, skills, demo data and evaluation conversations are in French. Tool names and choice values retain their workshop spelling so makers can match them in Copilot Studio.

**[Start the implementation guide](docs/03-workshop-setup.md)** · **[Run the three demonstrations](docs/08-demo-walkthrough.md)** · **[See what happened during the hackathon](docs/10-agentathon-field-notes.md)**

## Pick a starting point

| If you are… | Start here | What you can do next |
|---|---|---|
| An AI factory lead | [Why the team built Boussole](docs/01-agentathon.md) | Follow how an idea becomes a reusable answer, an enhancement or a delivery request. |
| A maker rebuilding the workshop | [Contoso setup](docs/03-workshop-setup.md) | Configure the six skills, bind four tools and build the handover flow. |
| An architect reviewing the design | [Request architecture](docs/02-architecture.md) | Trace the decision inputs, identity boundary, routing rule and receipt. |
| A facilitator | [Demo walkthrough](docs/08-demo-walkthrough.md) | Play Claire, Mehdi and Sophie; inspect the evidence behind each answer. |

## Three different outcomes

Claire only needs to explain expense rules to new starters. The catalogue already has an agent that does this. Mehdi wants to find customer references in SharePoint and use the summary himself; the workshop recommends Agent Builder. Sophie wants seasonal store workers without Microsoft 365 accounts to consult HR guidance on a tablet; Boussole prepares a Copilot Studio request. In every case the catalogue check comes before a proposal to build something new.

## Implementation and field guides

1. [How the Agentathon team framed the problem](docs/01-agentathon.md)
2. [Follow a request from conversation to handover](docs/02-architecture.md)
3. [Build the Contoso workshop environment](docs/03-workshop-setup.md)
4. [Configure the agent, six skills and four tools](docs/04-agent-and-skills.md)
5. [Reproduce the platform and effort decision](docs/05-platform-decision.md)
6. [Build the request transmission flow](docs/06-transmission-flow.md)
7. [Verify identity and case ownership](docs/07-identity-and-access.md)
8. [Run the three Agentathon demonstrations](docs/08-demo-walkthrough.md)
9. [Evaluate the conversation and the workflow separately](docs/09-evaluation.md)
10. [What the live Agentathon demonstrated](docs/10-agentathon-field-notes.md)
11. [Extend intake into an AI factory service](docs/11-factory-roadmap.md)

The workshop export intentionally excludes the Power Platform solution. Rebuild connections in your own environment. Platform assumptions in the decision grid reflect the workshop date; review them alongside the evaluation cases before adopting the grid in your organisation.
