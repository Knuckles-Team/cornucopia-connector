# CONN-CORNUCOPIA-CONNECTOR — Data model

Governing spec: [spec.md](spec.md). Rows: [requirements.md](requirements.md).

## Records

| Record | Core class | Required fields |
|---|---|---|
| `Farm`, `Market`, `FoodHub` | `:FarmOutlet`, `:FarmersMarket`, `:Outlet` | source, source id, name, read time, licence |
| `GroceryStore` | `:Store` | source, source id, name, read time |
| `FoodOffer` | `:Offer` | product name, price, currency, outlet, source, read time; package quantity and unit for the import |
| `ProductFacts` | `:FoodProduct` | barcode, source, read time, licence |
| `ProducePriceObservation` | `:PriceObservation` | product key, outlet, price, currency, package quantity, unit, read time, keep-until date |
| `Claim` | `:ProductClaim` | kind, basis, state |

Every optional field that a source leaves out is listed under `missing`.

## Source states

`ready`, `not_configured`, `disabled`, `evidence_missing`, `terms_not_accepted`, `budget_exhausted`, `failing`. The state is computed at each read (`CONN-CORNUCOPIA-CONNECTOR-R002.6`) and is not stored.
