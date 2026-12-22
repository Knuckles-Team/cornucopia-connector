# CONN-CORNUCOPIA-CONNECTOR — Research

## Grounding

- Open product facts (`CONN-CORNUCOPIA-CONNECTOR-R001.2`): interface version 3; 15 product reads and 10 searches per minute and address; a named user agent; open database licence with share-alike and attribution (interface documents of the provider, read 2026-12-21).
- Producer hubs (`CONN-CORNUCOPIA-CONNECTOR-R001.5`): data-exchange interface under `/api/dfc/` with a bearer token and an older interface under `/api/v0` (public source of platform release 7.0.4, read 2026-12-21).
- Local food directory (`CONN-CORNUCOPIA-CONNECTOR-R001.1`): the public portal answered an automated read with status 403 on 2026-12-21, so its parameters are not recorded. Nothing in these specs comes from that portal. The kinds of directory come from the request of the owner and not from the document. The need for a key is unconfirmed.
- Grocery chain (`CONN-CORNUCOPIA-CONNECTOR-R001.3`): the developer portal gave no readable document to an automated client on 2026-12-21. **From secondary sources, not confirmed:** the client credentials sign-in, the scope `product.compact`, the product and store reads, the regular and promotion price per store, and the day budgets of 10,000 and 1,600 calls. The published document replaces each of them before the source is enabled.
- Affiliate interface (`CONN-CORNUCOPIA-CONNECTOR-R001.4`): the developer portal gave no readable document on 2026-12-21. **From secondary sources, not confirmed:** that an approval by the retailer is needed and that prices are part of the interface.
- Grass-fed directory (`CONN-CORNUCOPIA-CONNECTOR-R001.6`): the site reserves all rights and its terms do not mention automated reading (read 2026-12-21).
- Builder: SCION-CONNECTOR-CONTROL-R963 serves several unlike sources from one declaration.

## Assumptions

- A-1: The day budgets of the grocery chain are 10,000 product calls and 1,600 store calls. Status: decided D-2. Decision: they are settings with these starting values, and the recorded document replaces them.
- A-2: The local food directory needs a key and allows reads by an own application. Status: decided D-2. Decision: the source stays disabled until the operator records the document.
- A-3: A person accepts a coarse position at the source. Status: decided D-3. Decision: a postal code or two decimals, never more.

## Gap sweep

- crud: n/a: the connector keeps no record
- consumers: `CONN-CORNUCOPIA-CONNECTOR-R004.4`
- config: `CONN-CORNUCOPIA-CONNECTOR-R002.6`
- docs: `CONN-CORNUCOPIA-CONNECTOR-R004.3`
- observability: `CONN-CORNUCOPIA-CONNECTOR-R002.6`
- security-privacy: `CONN-CORNUCOPIA-CONNECTOR-R003.1`
- performance: `CONN-CORNUCOPIA-CONNECTOR-R003.6`
- deploy: `CONN-CORNUCOPIA-CONNECTOR-R005.2`
- non-goals: n/a: no order, no cart, no price history and no advice

## Contradictions

- same-repo: none found
- cross-repo-index: none found
- constitution: none found
- ecosystem-boundaries: none found

## Decisions

- D-1: One connector for all food sources, because they share records and questions.
- D-2: A source without a readable document stays off. Nothing is guessed. A refusal of a site is final: no reader tries again with another identity, and nothing from such a page is used. The order of enabling is the local food directory, the grocery chain, the retailer.
- D-3: The person's place is a secret setting, and every tool takes a name.
- D-4: The engine judges and the connector states facts.
- D-5: The connector ships from its repository as an image. No package index and no dependency on it.

## Alternatives

- One connector per provider. Rejected: seven servers would answer one question seven times.
- Reading store pages with a script per store. Rejected: it breaks with each layout and often breaks the terms.
- A price history inside the connector. Rejected: the engine is the one store.
- Reading reserved directories slowly. Rejected: a rate does not replace a permission.

## Review

- Author: spec group home
- Reviewer: spec writer group evolve, not an author of this spec; every row, the research and the seams were read on 2026-12-22.
- R-1: The citation of the page reader named a number that does not exist. Closed by: CONN-CORNUCOPIA-CONNECTOR-R001.7
