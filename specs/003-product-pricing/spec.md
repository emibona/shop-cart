# Feature Specification: Product Pricing

**Feature Branch**: `003-product-pricing`

**Created**: 2026-05-27

**Status**: Draft

**Input**: Product Pricing domain module — a dedicated bounded context for all pricing
concerns, separated from the Product Catalog Core from day one.
Covers: base price, currency, price lists, customer groups, scheduled prices,
discounts compatibility, taxes readiness, regional pricing.
Explicitly excludes: promotions, coupons, checkout.

---

## Domain Overview

**Product Pricing** is a first-class, independent domain responsible for answering one
question: *"What is the applicable price for a given product or variant, in a given
context?"*

A product's price is not a field. It is a **resolution** — the result of evaluating
a set of price lists, customer groups, scheduled overrides, regional rules, and currency
preferences against a specific request context.

This separation is the most critical architectural decision in e-commerce. Embedding
`price` as a column on a product table is the root cause of the majority of pricing
nightmares in production systems: inability to support multiple currencies, inability
to offer different prices to wholesale vs retail customers, inability to run time-limited
sales without modifying product data, and inability to charge different prices by region.

This module owns **how much something costs** in a given context. It does not own what
the product is (Catalog Core), how it is discounted by promotions (Promotions module),
how it appears in a cart (Orders module), or how it is collected as payment (Payments
module).

---

## Actors

| Actor | Role |
|---|---|
| **Pricing Manager** | Creates and manages price lists, currencies, and scheduled prices |
| **Commercial Manager** | Assigns price lists to customer groups and sales channels |
| **Customer** | An end user whose group membership determines which price list applies |
| **Customer Group** | A named segment of customers sharing pricing rules (e.g., Retail, Wholesale, VIP) |
| **Sales Channel** | A storefront, marketplace, or API consumer requesting a resolved price |
| **Downstream Module** | Any module (Orders, Cart, Reporting) requesting a price resolution |
| **Promotions Module** | Applies discount adjustments on top of a resolved base price — does not own prices |

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Pricing Manager Defines a Base Price for a Product (Priority: P1)

A pricing manager creates a price entry for a product (or variant) in a specific price
list and currency. This base price becomes the starting point for all price resolutions
for that product in that context.

**Why this priority**: The base price is the atomic unit of the pricing domain. Without
at least one price entry, no price resolution is possible and no order can be placed.

**Independent Test**: A price entry for a product SKU can be created in the default
price list. A price resolution request for that SKU in the same currency returns the
stored value. A resolution for an unknown SKU returns a `no_price_found` response.

**Acceptance Scenarios**:

1. **Given** a pricing manager creates a price entry for SKU `SHIRT-BLUE-M` in price
   list `retail-eur` with amount `49.99` and currency `EUR`, **When** the entry is
   saved, **Then** the system persists the price entry, links it to the SKU and price
   list, and emits a `PriceEntryCreated` event.

2. **Given** an existing price entry for SKU `SHIRT-BLUE-M` in price list `retail-eur`,
   **When** the pricing manager updates the amount to `44.99`, **Then** the entry
   reflects the new amount, the previous amount is retained in the audit trail, and
   a `PriceEntryUpdated` event is emitted.

3. **Given** a price resolution request for a SKU that has no entry in any applicable
   price list, **When** the resolution is processed, **Then** the system returns a
   structured `no_price_found` response — not a null value or a zero.

4. **Given** two concurrent update requests for the same price entry, **When** both are
   processed simultaneously, **Then** the system applies them sequentially; the final
   value reflects exactly one of the updates; no data corruption occurs.

---

### User Story 2 — Multi-Currency Price Lists (Priority: P1)

A pricing manager creates separate price lists for different currencies, enabling the
platform to quote prices in EUR, USD, GBP, and others natively — without runtime
conversion. Each price list is denominated in a single currency.

**Why this priority**: Currency conversion at query time introduces exchange-rate
volatility into displayed prices. Native multi-currency pricing gives the business
full control over what customers see and removes float-point rounding risks from
revenue-critical data.

**Independent Test**: Two price lists exist — `retail-eur` (EUR) and `retail-usd` (USD).
A price resolution for the same SKU in EUR returns the EUR price; in USD returns the
USD price. No currency conversion is performed at resolution time.

**Acceptance Scenarios**:

1. **Given** price list `retail-eur` (currency: EUR) with SKU `SHIRT-BLUE-M` at
   `49.99`, and price list `retail-usd` (currency: USD) with the same SKU at `54.99`,
   **When** a resolution request specifies currency `EUR`, **Then** the response returns
   `49.99 EUR`; **When** it specifies `USD`, **Then** the response returns `54.99 USD`.

2. **Given** a resolution request for a currency with no matching price list for the
   requested SKU, **When** the resolution is processed, **Then** the system returns a
   `no_price_for_currency` response — it does NOT fall back to conversion.

3. **Given** a pricing manager attempts to create a price list with an invalid currency
   code (not ISO 4217), **When** the creation is submitted, **Then** the system rejects
   it with a `invalid_currency_code` error.

---

### User Story 3 — Customer Group Pricing (Priority: P1)

A commercial manager assigns different price lists to different customer groups, enabling
wholesale customers to see wholesale prices, VIP customers to see VIP prices, and
unregistered visitors to see retail prices — all without code changes.

**Why this priority**: B2B e-commerce and loyalty programs require segmented pricing.
Encoding this as an afterthought (e.g., a percentage off the retail price) always leads
to edge cases. Native price list assignment per customer group is the clean solution.

**Independent Test**: Customer group `wholesale` is assigned price list `wholesale-eur`.
A price resolution request with context `customer_group=wholesale, currency=EUR` returns
the wholesale price. The same SKU with `customer_group=retail` returns the retail price.

**Acceptance Scenarios**:

1. **Given** customer group `wholesale` assigned to price list `wholesale-eur`, **When**
   a resolution is requested with `customer_group=wholesale, currency=EUR`, **Then** the
   system returns the price from `wholesale-eur`.

2. **Given** a customer with no group assignment (anonymous visitor), **When** a
   resolution is requested, **Then** the system applies the default price list for the
   requested currency.

3. **Given** a customer group assigned to multiple price lists in different currencies,
   **When** a resolution is requested specifying a currency, **Then** the system returns
   the price from the price list matching both the group and the currency.

4. **Given** a customer group with no price list covering the requested SKU, **When**
   a resolution is requested, **Then** the system falls back to the default price list
   for the requested currency; if no default exists, it returns `no_price_found`.

---

### User Story 4 — Scheduled Prices (Time-Bounded Overrides) (Priority: P2)

A pricing manager creates a scheduled price for a product: a price that is only active
between a defined start and end date. When the schedule is active, the scheduled price
takes priority over the standard price list entry for that SKU.

**Why this priority**: Time-limited prices (sale periods, seasonal pricing, launch
prices) are a universal e-commerce requirement. Without native scheduling, businesses
are forced to manually update prices before and after each event — a fragile and
error-prone process.

**Independent Test**: A scheduled price for SKU `SHIRT-BLUE-M` is active from
2026-06-01 to 2026-06-07. A resolution request on 2026-06-03 returns the scheduled
price. A request on 2026-06-08 returns the standard price list price. A request made
on 2026-05-31 also returns the standard price.

**Acceptance Scenarios**:

1. **Given** a scheduled price of `34.99 EUR` for SKU `SHIRT-BLUE-M` active from
   2026-06-01 00:00 to 2026-06-07 23:59 (UTC), **When** a resolution is requested
   at 2026-06-03 14:00 UTC, **Then** the response returns `34.99 EUR` with
   `source: scheduled`.

2. **Given** the same scheduled price, **When** a resolution is requested at
   2026-06-08 00:00 UTC, **Then** the response returns the standard price list price
   with `source: price_list`.

3. **Given** two overlapping scheduled prices for the same SKU and price list,
   **When** a resolution is requested during the overlap, **Then** the system applies
   the scheduled price with the higher priority (lower numeric priority number wins);
   if priorities are equal, the most recently created scheduled price wins.

4. **Given** a scheduled price without an end date, **When** a resolution is requested
   after the start date, **Then** the scheduled price applies indefinitely until
   superseded by another scheduled price or manually removed.

---

### User Story 5 — Regional Pricing (Priority: P2)

A commercial manager assigns price lists to geographic regions (countries or groups
of countries), enabling the platform to quote region-specific prices without relying
on currency alone as a differentiator.

**Why this priority**: Regional pricing is required for compliance (market-specific
pricing regulations), competitiveness (local market alignment), and localization
(prices that feel native, not converted). A European customer in Germany and one in
France may share a currency (EUR) but see different prices.

**Independent Test**: Price list `retail-eur-de` is assigned to region `DE` (Germany).
Price list `retail-eur-fr` is assigned to region `FR` (France). A resolution request
with `region=DE, currency=EUR` returns the German price; `region=FR, currency=EUR`
returns the French price.

**Acceptance Scenarios**:

1. **Given** price list `retail-eur-de` assigned to region `DE`, **When** a resolution
   is requested with `region=DE, currency=EUR`, **Then** the response returns the price
   from `retail-eur-de`.

2. **Given** a region with no dedicated price list, **When** a resolution is requested
   for that region, **Then** the system falls back to the customer group price list,
   then to the default price list — in that priority order.

3. **Given** a region assignment, **When** it is removed from a price list, **Then**
   resolution requests for that region immediately fall back to the next applicable
   price list; no cached regional price is returned.

---

### User Story 6 — Tax Readiness (Price Classification) (Priority: P2)

A pricing manager assigns a tax class to a price entry or product. The tax class
classification is stored by the Pricing module and made available to the tax calculation
engine (a separate concern) at resolution time. The Pricing module does not calculate
taxes — it carries the classification.

**Why this priority**: Tax correctness is a legal obligation. The pricing model must
be designed from the start to carry tax class information so the tax engine can operate
without coupling to the product model. Retrofitting tax readiness is extremely costly.

**Independent Test**: A price entry has tax class `standard-vat`. A price resolution
response includes `tax_class: standard-vat` in the payload. The Pricing module does not
compute tax amounts — it only exposes the classification.

**Acceptance Scenarios**:

1. **Given** a price entry for SKU `SHIRT-BLUE-M` with tax class `standard-vat`,
   **When** a resolution is requested, **Then** the response includes
   `tax_class: standard-vat` alongside the resolved price amount.

2. **Given** a price entry with no explicit tax class, **When** a resolution is
   requested, **Then** the response includes the default tax class (`standard`) or
   `null` if no default is configured — it does not error.

3. **Given** a new tax class `reduced-vat` created by the pricing manager, **When**
   it is assigned to a price entry, **Then** subsequent resolutions return
   `tax_class: reduced-vat`; no other pricing data is affected.

---

### User Story 7 — Discounts Compatibility Contract (Priority: P3)

The Pricing module exposes a resolved price that the Promotions module can apply
discount adjustments to. The interface is defined here to ensure the two modules
remain decoupled. The Pricing module does not apply discounts — it provides the
base price and a compatibility contract for downstream adjustment.

**Why this priority**: The discounts compatibility contract is an architectural boundary
concern. If left undefined, the Promotions module will inevitably read pricing internals
directly, creating tight coupling. Defining the interface here preserves domain
independence.

**Independent Test**: The price resolution response includes a `discountable` boolean
and an `original_price` field. The Promotions module applies its own calculation on top
of `original_price` without modifying the Pricing module's data.

**Acceptance Scenarios**:

1. **Given** a resolved price for SKU `SHIRT-BLUE-M` at `49.99 EUR`, **When** the
   Promotions module requests the price, **Then** the response includes:
   `amount: 49.99, currency: EUR, discountable: true, original_price: 49.99`.

2. **Given** a price entry marked as `discountable: false` (e.g., clearance items),
   **When** the Promotions module requests the price, **Then** `discountable: false`
   is returned; the Promotions module MUST respect this flag and not apply adjustments.

3. **Given** the Promotions module applies a 10% discount on top of a resolved price,
   **When** the final price is presented to the customer, **Then** the Pricing module's
   stored data is unchanged; only the Promotions module's output reflects the discount.

---

### Edge Cases

- A SKU from a deleted (archived) product still has price entries: the Pricing module
  retains the entries; the Catalog Core's `ProductArchived` event triggers a
  `PriceEntriesOrphaned` event from the Pricing module — cleanup is explicit, not
  automatic.
- Two scheduled prices with identical priority and start date for the same SKU and
  price list: the system rejects the second creation with a `scheduling_conflict` error.
- A price list currency is changed after price entries exist: currency changes on a
  price list with existing entries MUST be rejected; the manager must create a new
  price list.
- A customer group is deleted while assigned to a price list: the assignment is
  removed; resolution requests for the now-deleted group fall back to the default
  price list.
- A price resolution for a bundle or kit product type: the Pricing module resolves
  each component's price independently; bundle pricing aggregation is a future concern
  owned by a Bundle Pricing extension.
- Amount precision: prices MUST be stored as integers in the minor currency unit
  (e.g., cents) to avoid floating-point rounding — this is a data integrity rule, not
  an implementation detail.

---

## Requirements *(mandatory)*

### Functional Requirements

**Price Lists**

- **FR-001**: The system MUST support multiple named price lists. Each price list MUST
  be denominated in exactly one ISO 4217 currency.
- **FR-002**: A price list MUST have: a unique identifier, a name, a currency code, a
  status (active / inactive), and an optional description.
- **FR-003**: The currency of an existing price list MUST NOT be changed if the list
  contains price entries. The system MUST reject such a request with a
  `currency_immutable` error.
- **FR-004**: A default price list per currency MUST be designatable. The default is
  used when no more specific list applies during resolution.
- **FR-005**: Price lists MUST be independently activatable and deactivatable without
  affecting price entries.

**Price Entries**

- **FR-006**: A price entry MUST reference: a price list, a product or variant SKU
  (resolved via the Catalog Core contract), an amount in the price list's currency,
  and optionally a tax class.
- **FR-007**: Amounts MUST be stored as integers representing the minor currency unit
  (e.g., cents for EUR/USD/GBP). The system MUST reject decimal storage of amounts.
- **FR-008**: A price list MAY have at most one active base price entry per SKU at
  any given time (excluding scheduled overrides).
- **FR-009**: The system MUST reject a price entry referencing a SKU that does not
  exist in the Catalog Core.
- **FR-010**: Price entries MUST support a `discountable` boolean flag. When `false`,
  the Promotions module MUST NOT apply automatic discounts to that price.

**Customer Groups**

- **FR-011**: Customer groups are defined by the Customer/Authentication module. The
  Pricing module stores group-to-price-list assignments only — it does not own group
  definitions.
- **FR-012**: A customer group MAY be assigned one price list per currency. Assigning
  a second price list in the same currency to the same group MUST replace the existing
  assignment (upsert behavior).
- **FR-013**: An anonymous (ungrouped) customer MUST be resolved using the default
  price list for the requested currency.

**Scheduled Prices**

- **FR-014**: A scheduled price MUST reference: a price list, a SKU, a start datetime
  (UTC), an optional end datetime (UTC), an amount, and a priority integer.
- **FR-015**: A scheduled price with a start datetime in the past MUST NOT be created;
  the system MUST reject it with a `schedule_in_the_past` error.
- **FR-016**: Two scheduled prices for the same SKU and price list MUST NOT have
  identical priority and overlapping active windows. The system MUST reject the
  conflicting entry.
- **FR-017**: When a scheduled price's end datetime is reached, the system MUST
  automatically revert to the base price entry for that SKU in the same price list.

**Regional Pricing**

- **FR-018**: Price lists MUST support assignment to one or more ISO 3166-1 alpha-2
  country codes (regions).
- **FR-019**: One price list per currency per region MAY be designated as the regional
  default for that combination.
- **FR-020**: A region with no explicit price list assignment resolves using the
  customer group price list, then the currency default price list, in that priority order.

**Tax Readiness**

- **FR-021**: The system MUST support a configurable set of named tax classes
  (e.g., `standard`, `reduced`, `exempt`, `zero-rated`).
- **FR-022**: Each price entry MAY be assigned a tax class. Price entries without an
  explicit tax class inherit the system-level default tax class.
- **FR-023**: The resolved price response MUST include the applicable tax class
  identifier. Tax amount calculation is NOT performed by this module.
- **FR-024**: Tax classes are defined by the Pricing module and are referenced by the
  Tax Calculation module (a separate concern). The Pricing module does not import or
  depend on the Tax module.

**Price Resolution**

- **FR-025**: The system MUST expose a price resolution contract that accepts:
  product/variant SKU, currency, and optional context (customer group, region, datetime).
- **FR-026**: Price resolution MUST apply the following priority order (highest to lowest):
  1. Active scheduled price for the SKU in the applicable price list
  2. Customer group price list for the SKU and currency
  3. Regional price list for the SKU and currency
  4. Default price list for the currency
- **FR-027**: The resolution response MUST include: resolved amount, currency, price
  list ID, source (`scheduled` / `price_list`), `discountable` flag, `tax_class`,
  and `original_price` (equal to amount before any external adjustment).
- **FR-028**: The resolution contract MUST return a structured `no_price_found` response
  (not null, not zero) when no applicable price exists.

**Domain Events**

- **FR-029**: The system MUST emit the following domain events:
  - `PriceEntryCreated` — a price entry is first persisted
  - `PriceEntryUpdated` — a price entry's amount or tax class changes
  - `PriceEntryRemoved` — a price entry is explicitly deleted
  - `PriceListCreated` — a new price list is created
  - `PriceListStatusChanged` — a price list is activated or deactivated
  - `ScheduledPriceActivated` — a scheduled price window begins
  - `ScheduledPriceExpired` — a scheduled price window ends
  - `CustomerGroupPriceListAssigned` — a group-to-list assignment is created or replaced
- **FR-030**: All events MUST be serializable to JSON and include: event name, entity ID,
  actor ID, ISO timestamp, and relevant changed fields.

### Key Entities

- **PriceList**: A named, currency-denominated container for price entries. The unit
  of pricing policy. Has a status, a currency, optional channel associations, and
  optional region assignments.
- **PriceEntry**: The base price of a specific product or variant SKU within a price list.
  Has an amount (integer minor unit), a tax class, and a `discountable` flag.
- **ScheduledPrice**: A time-bounded price override for a specific SKU in a price list.
  Has a start datetime, optional end datetime, amount, and priority.
- **Currency**: An ISO 4217 currency code. Not a free-form string — validated against the
  standard. Owned by the Pricing module as a reference table.
- **TaxClass**: A named classification (e.g., `standard-vat`) that informs the Tax
  Calculation module of the applicable tax rules. The Pricing module defines and stores
  tax classes but does not calculate tax amounts.
- **CustomerGroupPriceListAssignment**: A mapping between a Customer Group identifier
  (owned by the Customer module) and a PriceList, scoped to a currency.
- **RegionPriceListAssignment**: A mapping between an ISO 3166-1 alpha-2 country code
  and a PriceList, scoped to a currency.
- **PriceResolutionRequest**: A value object capturing the context for a price
  resolution: SKU, currency, optional customer group, optional region, optional datetime.
- **PriceResolutionResult**: A value object containing the resolved price: amount,
  currency, price list ID, source, tax class, discountable flag, and original price.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A pricing manager can create a complete price list with 100 price entries
  in under 10 minutes without assistance.
- **SC-002**: A price resolution request returns a result in a time consistent with a
  responsive user experience — no degradation as the number of active price lists grows
  from 1 to 50.
- **SC-003**: A scheduled price activates and deactivates at its configured datetimes
  with no manual intervention — 100% of scheduled transitions occur within 1 minute of
  the configured time.
- **SC-004**: A change to a price entry (amount update) is reflected in all subsequent
  resolution requests immediately — 0 stale prices served after a confirmed update.
- **SC-005**: All five domain events are emitted within the same operation boundary as
  their triggering action — zero event loss under normal conditions.
- **SC-006**: The Pricing module resolves prices for a given SKU + currency + context
  without directly accessing the Catalog Core's data store — 100% of resolutions go
  through the defined contract.
- **SC-007**: The Pricing module passes its full test suite in complete isolation from
  the Promotions module and the Orders module — no shared state, no direct class
  instantiation across boundaries.
- **SC-008**: A new customer group can be assigned a price list and immediately receive
  correctly resolved prices — zero deployment or restart required.

---

## Domain Boundaries

### This Module Owns

- Price list definitions (name, currency, status, description)
- Price entries (SKU reference, amount, tax class, discountable flag)
- Scheduled prices (time-bounded overrides with priority)
- Customer group-to-price list assignments (not the group definitions themselves)
- Regional price list assignments (country code → price list)
- Currency reference table (ISO 4217 validation)
- Tax class definitions (name, description — not calculation)
- Price resolution logic and priority rules
- Domain events for all pricing lifecycle changes

### This Module Does NOT Own

- **Promotions**: Discount rules, coupon codes, campaign logic → Promotions module
- **Checkout / Cart**: Cart totals, order line pricing, payment amounts → Orders module
- **Tax Calculation**: VAT/GST amounts, tax rates, tax jurisdiction rules → Tax module
- **Customer Groups**: Group definitions, membership, segmentation → Customer module
- **Product / Variant Definitions**: What a product is, its attributes → Catalog Core
- **Payment**: Collection, currency exchange at payment time → Payments module
- **Currency Exchange Rates**: FX conversion, live rates → external service / Treasury module

### Integration Contracts

| Integration | Mechanism | Direction | Purpose |
|---|---|---|---|
| Catalog Core | Synchronous API (SKU validation) | Pricing → Catalog | Validate SKU exists before creating a price entry |
| Catalog Core | Domain events (`ProductArchived`, `VariantCreated`) | Catalog → Pricing | React to product lifecycle: orphan detection, pre-create price stubs |
| Customer module | Domain events (`CustomerGroupAssigned`) + identifier contract | Customer → Pricing | Pricing receives group ID; does not query customer internals |
| Promotions module | Synchronous resolution contract | Promotions → Pricing | Promotions reads resolved base price + `discountable` flag to apply adjustments |
| Tax module | Tax class reference (read-only) | Tax → Pricing | Tax module reads `tax_class` from resolved price to determine tax rate |
| Orders module | Synchronous resolution contract | Orders → Pricing | Orders reads resolved price at order creation time; price is snapshotted into order |

---

## Business Rules

- **BR-001**: Every price list MUST be denominated in exactly one ISO 4217 currency. A
  price list's currency MUST NOT change after creation if it has any price entries.
- **BR-002**: Amounts MUST be stored as integers in the minor currency unit (e.g., EUR
  `4999` = €49.99). Decimal amounts MUST be rejected at input.
- **BR-003**: A price entry's SKU MUST reference an existing product or variant in the
  Catalog Core. Entries referencing non-existent SKUs MUST be rejected.
- **BR-004**: At most one active base price entry per SKU per price list is permitted
  at any given time. Creating a second base entry for the same SKU in the same list
  MUST replace the existing entry (upsert), not create a duplicate.
- **BR-005**: Scheduled prices override base price entries during their active window.
  Priority (lower number = higher priority) determines which scheduled price applies
  when multiple overlap.
- **BR-006**: A scheduled price's start datetime MUST be in the future at the time of
  creation. Back-dating scheduled prices is PROHIBITED.
- **BR-007**: Two scheduled prices for the same SKU in the same price list with the
  same priority MUST NOT have overlapping active windows.
- **BR-008**: The `discountable: false` flag on a price entry is binding. The Promotions
  module MUST NOT apply automatic discounts to entries with this flag. Manual overrides
  by an authorized operator are a Promotions module concern, not a Pricing concern.
- **BR-009**: Price resolution falls back through priority layers in order
  (scheduled → group → regional → default). It MUST NOT skip layers silently; each
  layer is evaluated, and the first match wins.
- **BR-010**: When a `ProductArchived` event is received from the Catalog Core, the
  Pricing module MUST emit a `PriceEntriesOrphaned` event for all active price entries
  linked to the archived SKU. It MUST NOT automatically delete those entries.
- **BR-011**: A price list in `inactive` status MUST NOT participate in price resolution.
  Its entries are retained and become active again when the list is reactivated.

---

## Assumptions

- The platform initially targets single-currency markets; multi-currency is supported
  from the schema level but only one currency may be active in early deployments.
- The Tax module is a separate bounded context. The Pricing module exposes tax class
  classifications; the Tax module performs the actual tax calculation independently.
- Customer group definitions are owned by the Customer/Authentication module. The Pricing
  module receives group identifiers as opaque references — it does not validate their
  internal structure.
- Currency exchange rates are NOT managed by this module. The business decides prices
  per currency directly; there is no automatic conversion between price lists.
- The initial resolution contract is synchronous (request/response). Async bulk
  resolution (for catalog export, reporting) is a future extension.
- Price history is maintained via the audit trail and domain events; there is no
  time-travel query interface in the initial scope (e.g., "what was the price on
  date X?" is a Reporting concern).

---

## Risks and Open Questions

| # | Risk / Question | Impact | Mitigation |
|---|---|---|---|
| R-001 | Price resolution performance may degrade with large numbers of active scheduled prices and price lists | High | Design resolution as a deterministic, indexed query; defer caching strategy to plan phase |
| R-002 | Scheduled price activation/expiration relies on a time-based trigger; clock skew or job failure may cause missed transitions | Medium | Specify activation as event-driven (time-based job emits event); resolution logic also performs real-time window check as a fallback |
| R-003 | The Promotions module may bypass the `discountable` contract by reading price data directly | High | Enforce boundary via architectural review; Pricing module must not share its data store |
| R-004 | Minor-unit integer storage requires agreement on precision across all consumers | Medium | Document as BR-002; include in all API contracts; validate at input layer |
| R-005 | Bundle/kit pricing is not in scope but bundle products exist in the Catalog | Low | Specify explicitly in exclusions; handle via `no_price_found` response for bundle-type SKUs until a Bundle Pricing extension is specified |

---

## Future Extensibility Considerations

- **Bundle Pricing**: Bundle products need a composed price resolution (sum of component
  prices with optional bundle discount). This is a Pricing module extension, not a
  separate module.
- **Dynamic Pricing**: Machine-learning-driven price suggestions can be introduced as
  a `SuggestedPrice` entity that a pricing manager approves before it becomes a live
  `PriceEntry`.
- **Price Approval Workflow**: High-value catalogs may require manager approval before
  a price change goes live. The existing event model supports this via a `pending` state.
- **Bulk Price Import**: CSV/Excel import of price entries is a UX concern over the
  existing `PriceEntry` creation contract — no new domain concepts required.
- **Price Versioning / Snapshots**: Orders need a price snapshot at purchase time.
  The resolution contract already returns `original_price`; the Orders module is
  responsible for snapshotting, not the Pricing module.
- **Microservice extraction**: The Pricing module owns its own tables, its own events,
  and exposes only contracts to other modules. Extraction requires promoting the
  event bus to a broker and replacing in-process resolution calls with HTTP —
  no other module changes are required.

---

## Glossary — Ubiquitous Language

| Term | Definition |
|---|---|
| **Price List** | A named, currency-denominated container of price entries. The fundamental unit of pricing policy. |
| **Price Entry** | The base price of a specific product or variant SKU within a price list. Immutable in currency; updatable in amount. |
| **Scheduled Price** | A time-bounded price override for a specific SKU in a price list. Takes priority over the base price entry during its active window. |
| **Price Resolution** | The process of evaluating all applicable price lists, schedules, customer groups, and regions to determine the single applicable price for a given context. |
| **Price Resolution Context** | The inputs to a resolution request: SKU, currency, customer group (optional), region (optional), datetime (optional, defaults to now). |
| **Resolution Source** | The origin of a resolved price: `scheduled` (from a scheduled price) or `price_list` (from a base price entry). |
| **Default Price List** | The fallback price list for a given currency when no more specific list applies. |
| **Customer Group** | A named segment of customers that can be assigned a dedicated price list. Group definitions are owned by the Customer module. |
| **Customer Group Price List Assignment** | The mapping between a customer group and a price list, scoped to a currency. |
| **Regional Price List Assignment** | The mapping between a geographic region (country code) and a price list, scoped to a currency. |
| **Currency** | An ISO 4217 alphabetic code (e.g., EUR, USD, GBP) identifying a monetary denomination. |
| **Minor Currency Unit** | The smallest unit of a currency (e.g., cents for EUR/USD). All amounts are stored as integers in this unit. |
| **Tax Class** | A named classification (e.g., `standard-vat`, `reduced-vat`, `exempt`) that identifies the applicable tax regime for a price entry. The Pricing module defines classes; a separate Tax module calculates amounts. |
| **Discountable Flag** | A boolean on a price entry indicating whether the Promotions module is permitted to apply automatic discounts. `false` = discount-protected. |
| **Original Price** | The resolved price before any external adjustment (e.g., by the Promotions module). Always equal to the Pricing module's resolved amount. |
| **Orphaned Price Entry** | A price entry whose referenced SKU has been archived in the Catalog Core. It is retained but flagged via `PriceEntriesOrphaned` event. |
| **Priority** | An integer on a scheduled price determining which override wins when multiple active scheduled prices overlap. Lower number = higher priority. |
| **Price History** | The immutable record of all price changes for a given SKU, reconstructable from domain events and the audit trail. |
