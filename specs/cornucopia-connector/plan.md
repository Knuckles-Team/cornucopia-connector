# CONN-CORNUCOPIA-CONNECTOR — Implementation plan

Governing spec: [spec.md](spec.md). Rows: [requirements.md](requirements.md).

## Summary

One connector reads food sources through the declared operations of the SDK and serves seven tools with typed records. A fan-out helper asks the configured sources and names the silent ones.

## Technical Context

- **Language/Version**: Python 3.14, floor 3.12
- **Primary Dependencies**: scion-sdk with its `mcp` extra; no other runtime dependency
- **Storage**: N/A; the connector keeps no store
- **Testing**: pytest with recorded answers; the SDK conformance plugin
- **Target Platform**: Linux container, not root
- **Project Type**: connector, delivered as source from its repository and as a container image; no package index
- **Performance Goals**: p95 under 2 s for one read page of one upstream, without the upstream time
- **Constraints**: 20 s timeout, 8 MiB per answer, at most four parallel sources, day budgets per source
- **Scale/Scope**: one household or one small business; at most 10 requests per second at the peak

## Constitution Check

- Connector scope: pass. Food sources: local food directories, grocery price interfaces, open product facts and producer hubs is one subject.
- No engine mirror: pass. The connector returns records and keeps none.
- Destructive operations: pass. Each write previews first and runs on a plan reference.
- No secret in text: pass. Each credential is a secret reference.
- Specs name no person, place or address: pass.

## Project Structure

```text
cornucopia_connector/                      new
  __init__.py                 new, the connector entry point
  tools/                      new, places, offers, facts
  fanout.py                   new, code module
  places.py                   new, code module
  mapping.py                  new, code module
  data/sources.yaml           new, licences and link-only directories
  connector.yml               new, systems, limits, exclusions, roles, capabilities and code list
  descriptions/               new, the pinned interface descriptions
  ontology/                   new, the pack that rolls up to the core
  prompts/                    new, the agents
  skills/                     new
tests/                        new
```

## Phase 0: Research

The grounding, the assumptions and the decisions are in [research.md](research.md).

## Phase 1: Design

The SDK serves the declared operations. A question tool resolves the place, asks at most four sources, maps the answers and returns records and silent sources. The mapping has no default for a fact.

- **Owner:** this repository owns the calls and the mapping. The engine owns joins and judgements, and the host owns confirmation.
- **Cohesion:** One module per subject of the tools; a system changes alone.
- **Dependency direction:** Tools call the declared operations, and the SDK sends the requests. Nothing imports another connector.
- **Interface depth:** Seven tools hide seven sources. Call sites: the two agents and the built-in agents of the host.
- **Special cases:** A link-only directory is data in one list and no code path.
- **State:** None beyond the bounded response cache and the request budget of the SDK in one process.
- **Environment:** Offline tests with recorded answers. A live call needs the settings of the system.

### Settings

| Setting | Kind | Meaning |
|---|---|---|
| `CORNUCOPIA_PLACES` | secret | named places with postal code and position |
| `CORNUCOPIA_DIRECTORY_BASE_URL`, `CORNUCOPIA_DIRECTORY_TOKEN` | address, secret | local food directory |
| `CORNUCOPIA_FACTS_CONTACT` | text | contact in the user agent of the open database |
| `CORNUCOPIA_CHAIN_CLIENT_ID`, `CORNUCOPIA_CHAIN_CLIENT_SECRET` | secret | grocery chain |
| `CORNUCOPIA_RETAILER_TOKEN`, `CORNUCOPIA_RETAILER_TERMS_ACCEPTED` | secret, date | affiliate interface |
| `CORNUCOPIA_HUBS` | secret | instances with address and token |
| `CORNUCOPIA_WATCHED_FOODS` | text | foods for daily price observations |

## Phase 2: Task approach

The declaration comes first, reads next, writes after them, then content and deployment. Rows on different systems run in parallel.

## Complexity Tracking

None.

## Build contract

- Cyclomatic complexity 10 and cognitive complexity 15 per function.
- Clone similarity under 0.85 at 40 tokens; 300 lines and 10 functions per file.
- `uv run pytest tests`, `scion-connector check` and `pre-commit run --all-files` pass without a suppression.

## Production caller chain

A person asks an agent, the agent calls `fleet.call` of the host, the host previews a write and asks for the confirmation, the served tool runs, the SDK sends the request of the declared operation. Obsolete paths to delete: none.

## Cross-repo seams

- cornucopia-connector and its neighbours: `CONN-CORNUCOPIA-CONNECTOR-R001.1` and the rows named in the contract. Contract: [neighbour-seams.md](contracts/neighbour-seams.md).
