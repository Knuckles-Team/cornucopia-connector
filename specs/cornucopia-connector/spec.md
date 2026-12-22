# CONN-CORNUCOPIA-CONNECTOR — Local farms, store offers and product facts

Owner: cornucopia-connector. Cross-repo IDs: see [contracts](contracts/).

## Purpose and user stories

Find farms and markets near a named place, compare what foods cost, read product facts and labels, and find a swap that meets the rules of a household. The connector reads and never buys. The engine judges deals and fit, and the recipe system and the stock system keep plans, stock and lists.

## Delivery mapping

Component: cornucopia-connector
Part: conn.home.cornucopia — Food sources

## User Scenarios & Testing

### User Story 1 - Find local food (Priority: P1)

A person wants eggs and meat from farms near home and pays with a food assistance card.

**Acceptance Scenarios**:

1. **Given** a named place and configured directories, **When** the person asks for farms, **Then** farms return in distance order with season and payments (`CONN-CORNUCOPIA-CONNECTOR-R002.1`).
2. **Given** a farm without payment data, **When** the card is asked for, **Then** the farm counts as unknown (`CONN-CORNUCOPIA-CONNECTOR-R002.1`).

### User Story 2 - Pay less for the plan (Priority: P1)

A person has a meal plan and wants to know where the missing foods cost least this week.

**Acceptance Scenarios**:

1. **Given** two stores with prices, **When** offers are read, **Then** each offer names store, price, unit price and read time (`CONN-CORNUCOPIA-CONNECTOR-R002.2`).
2. **Given** one store that does not answer, **When** offers are read, **Then** the other offers return and the store is named (`CONN-CORNUCOPIA-CONNECTOR-R003.6`).

### User Story 3 - Swap a product (Priority: P2)

A person avoids an ingredient and wants a comparable product.

**Acceptance Scenarios**:

1. **Given** a product without an ingredient list, **When** a swap is asked for, **Then** it is listed as undecided and not as a match (`CONN-CORNUCOPIA-CONNECTOR-R002.4`).

### Edge Cases

- A market that is closed for the season returns with its season and is left out when an open-on date is given (`CONN-CORNUCOPIA-CONNECTOR-R002.1`).
- A promotion price that is higher than the regular price returns as stated and the engine judges it (`CONN-CORNUCOPIA-CONNECTOR-R002.2`).
- A barcode of 12 digits and the same one with 13 digits are one product (`CONN-CORNUCOPIA-CONNECTOR-R002.3`).
- A place name that is a postal code refuses (`CONN-CORNUCOPIA-CONNECTOR-R003.1`).

## Requirements

- **FR-001**: Seven sources answer in one record shape. Rows: `CONN-CORNUCOPIA-CONNECTOR-R001`.
- **FR-002**: A caller asks every source at once and learns which one was silent. Rows: `CONN-CORNUCOPIA-CONNECTOR-R002`.
- **FR-003**: The connector protects the place, buys nothing and invents nothing. Rows: `CONN-CORNUCOPIA-CONNECTOR-R003`.
- **FR-004**: The pack, the agents and the capability make the connector usable by the engine and the host. Rows: `CONN-CORNUCOPIA-CONNECTOR-R004`.
- **FR-005**: One declaration makes the connector and one image runs it. Rows: `CONN-CORNUCOPIA-CONNECTOR-R005`.

## Success Criteria

- **SC-001**: No log, error, record or fixture holds a position or a postal code of a person. Rows: `CONN-CORNUCOPIA-CONNECTOR-R003.1`.
- **SC-002**: Every price in an answer has a source, a currency and a read time. Rows: `CONN-CORNUCOPIA-CONNECTOR-R003.3`.
- **SC-003**: The served surface holds no write tool. Rows: `CONN-CORNUCOPIA-CONNECTOR-R003.2`.

## Assumptions

- The operator owns the accounts and keys of each source.
- The first release serves the United States directories; another country is a new source entry.
- Orders stay a manual step of the person.

## Why a new spec

The specs of the fleet connectors were searched on 2026-12-21 for farms, offers, price, product facts and grocery. None owns food sources. The capability registry of the host names no provider for them.

## Scope and interfaces

In scope: the seven sources, seven tools, two agents and three skills. Out of scope: orders, carts, coupons, a price history, a verdict on a deal, recipes, stock and shopping lists.

## Overlap check

Considered: `mealie-mcp` (recipes and meal plans), `grocy-connector` (stock and the list of record; its barcode lookup fills one own product), `wger-agent` (foods for a diary without offers), `webarchiver` (one page at a time, no provider interface) and `prospector-connector` (organizations as sales prospects with contact rules). None joins farms, offers and product facts. The seven sources answer the same questions with the same records, so they share one connector and not seven.

## Cross-connector use cases

The products and offers join with the classes of other fleet connectors.

### CQ-1 Which missing ingredients of this week are on offer?

- Join keys: mealie-mcp serves Recipe ingredients with a barcode, grocy-connector serves StockItem and ShoppingListItem, cornucopia-connector serves FoodOffer with a barcode
- OWL: FoodOffer offerOfProduct Product; Product sameProductAs Product over the barcode key
- SHACL: an Offer holds one price, one currency, one unit and one observation time
- UQL: MATCH (:ShoppingListItem) WHERE itemDone = false |> TRAVERSE -[:itemProduct]-> |> TRAVERSE <-[:offerOfProduct]-

### CQ-2 Which offers fit the protein that is still open today?

- Join keys: wger-agent serves NutritionTarget and IntakeEntry, cornucopia-connector serves ProductFacts and FoodOffer with one barcode
- OWL: ProductFacts subClassOf FoodProduct; NutritionTarget subClassOf NutritionalRequirement with NutrientAmount
- SHACL: a NutritionTarget holds one person, one period and at least one NutrientAmount
- UQL: MATCH (:FoodOffer) WHERE validUntil >= $today |> TRAVERSE -[:offerOfProduct]->

### CQ-3 What did food cost against the plan?

- Join keys: firefly-iii-mcp serves spend by category and outlet, cornucopia-connector serves Outlet and FoodOffer, mealie-mcp serves MealPlanEntry
- OWL: FoodOffer offeredAt Outlet; the outlet name joins the payee by an approved link
- SHACL: amounts of one sum share one currency
- UQL: MATCH (:FoodOffer) WHERE observedAt >= $from |> TRAVERSE -[:offeredAt]->

## Traceability

| Label | Rows | Design section | Test ID | Evidence |
|---|---|---|---|---|
| FR-001 | `CONN-CORNUCOPIA-CONNECTOR-R001` | [plan.md](plan.md#phase-1-design) | T-001 |  |
| FR-002 | `CONN-CORNUCOPIA-CONNECTOR-R002` | [plan.md](plan.md#phase-1-design) | T-002 |  |
| FR-003 | `CONN-CORNUCOPIA-CONNECTOR-R003` | [plan.md](plan.md#phase-1-design) | T-003 |  |
| FR-004 | `CONN-CORNUCOPIA-CONNECTOR-R004` | [plan.md](plan.md#phase-1-design) | T-004 |  |
| FR-005 | `CONN-CORNUCOPIA-CONNECTOR-R005` | [plan.md](plan.md#phase-1-design) | T-005 |  |
