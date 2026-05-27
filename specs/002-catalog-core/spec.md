# Feature Specification: Product Catalog Core

**Feature Branch**: `002-catalog-core`

**Created**: 2026-05-27

**Status**: Draft

**Input**: Product Catalog Core — establish ubiquitous language and domain boundaries
for product, variants, attributes, states, visibility, and basic metadata.
Explicitly excludes: stock, complex pricing, promotions, warehouse, search engine.

---

## Domain Overview

The **Product Catalog Core** defines the canonical model for what a product *is* in
this platform — its identity, structure, descriptive attributes, lifecycle states, and
visibility rules.

This is the foundational bounded context of the entire e-commerce system. Every other
domain — Inventory, Pricing, Orders, Promotions — references products using the
identifiers and contracts established here. The Catalog Core does not own stock levels,
prices, promotions, or warehouse logic. It owns **what the business offers**, not
**how it is priced, stocked, or sold**.

**Primary responsibility**: Define, describe, classify, and govern the lifecycle of
every product the business makes available.

---

## Actors

| Actor | Role |
|---|---|
| **Catalog Manager** | Creates, edits, and publishes products and variants |
| **Product Admin** | Archives and permanently retires products |
| **Downstream Consumer** | Any module (Inventory, Pricing, Orders, etc.) reading product data via contracts or events |

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Create and Describe a Simple Product (Priority: P1)

A catalog manager creates a new simple product by providing its identity fields
(SKU, name, slug), descriptive attributes (description, brand, category), and basic
metadata (SEO fields, dimensions, weight). The product starts in `draft` status and is
not yet visible to any consumer.

**Why this priority**: This is the atomic unit of the catalog. Every other scenario
builds on top of a valid, persisted product. Without this, no downstream operation
is possible.

**Independent Test**: A simple product can be created with all required fields and
retrieved by its internal ID and by its SKU. The product's status is `draft` and it
does not appear in any active-product query.

**Acceptance Scenarios**:

1. **Given** a catalog manager submits a valid product with SKU, name, slug, and at
   least one category, **When** the creation is processed, **Then** the product is
   persisted with status `draft`, assigned a unique internal ID, and a `ProductCreated`
   event is emitted containing the product ID, SKU, and timestamp.

2. **Given** a product creation request with a SKU that already exists in the catalog
   (on any product or variant), **When** the request is processed, **Then** the system
   rejects it with a `duplicate_sku` validation error and no product is created.

3. **Given** a product creation request missing any required field (SKU, name, or slug),
   **When** the request is processed, **Then** the system returns a structured validation
   error listing each missing field by name; no product is created.

4. **Given** two concurrent requests attempting to create products with the same SKU,
   **When** both are processed simultaneously, **Then** exactly one succeeds and the
   other receives a `duplicate_sku` error; no duplicate product exists after both
   requests complete.

---

### User Story 2 — Manage a Configurable Product and Its Variants (Priority: P1)

A catalog manager creates a configurable product (e.g., a garment sold in multiple
colors and sizes), defines its variant axes, and adds individual variants — each with
its own unique SKU and its own combination of attribute values.

**Why this priority**: Configurable products with variants represent the majority of
catalog entries in fashion, electronics, and most physical-goods verticals. The variant
model is the structural core that Inventory and Pricing build upon.

**Independent Test**: A configurable product with two variant axes and three variants
can be created. Each variant is retrievable by its own SKU independently of the parent.
An attempt to create a duplicate attribute combination is rejected.

**Acceptance Scenarios**:

1. **Given** a configurable product with variant axes `Color` and `Size`, **When** a
   variant is created with `Color=Blue, Size=M` and a unique SKU, **Then** the variant
   is persisted as a child of the parent product, has its own unique ID and SKU, and
   a `VariantCreated` event is emitted.

2. **Given** a configurable product that already has a variant with `Color=Blue, Size=M`,
   **When** a second variant with the same combination is submitted, **Then** the system
   rejects it with a `duplicate_variant_combination` error; the existing variant is
   unchanged.

3. **Given** a variant with SKU `SHIRT-BLUE-M`, **When** a downstream module queries
   the catalog by that SKU, **Then** it receives the variant's full attribute data
   (including parent product ID) without needing to know the parent's SKU.

4. **Given** a configurable product with no variants, **When** a catalog manager
   attempts to activate it, **Then** the system rejects the transition with a
   `no_variants_defined` error; the product remains in its current state.

---

### User Story 3 — Manage Product Lifecycle States (Priority: P1)

A catalog manager transitions products through their defined lifecycle: `draft →
active → inactive → archived`. The system enforces which transitions are permitted and
emits the appropriate domain event for each valid transition.

**Why this priority**: Lifecycle state determines visibility and downstream
accessibility. An incorrect or uncontrolled transition corrupts the catalog's integrity
and affects every consuming module.

**Independent Test**: A product can be advanced through all valid states. Each valid
transition emits the correct event. Each invalid transition (e.g., `archived → active`,
`draft → archived`) is rejected with a descriptive error; the product state is unchanged.

**Acceptance Scenarios**:

1. **Given** a product in `draft` status with all required fields present, **When** a
   catalog manager activates it, **Then** its status becomes `active`, it becomes visible
   to consumers, and a `ProductActivated` event is emitted.

2. **Given** a product in `active` status, **When** a catalog manager deactivates it,
   **Then** its status becomes `inactive`, it is hidden from all consumer queries, and
   a `ProductUpdated` event is emitted with `previous_status: active, new_status:
   inactive`.

3. **Given** a product in `inactive` status, **When** a product admin archives it,
   **Then** its status becomes `archived`, it is permanently excluded from all queries,
   and a `ProductArchived` event is emitted.

4. **Given** a product in `archived` status, **When** any actor attempts to change its
   status to any other state, **Then** the system rejects the transition with an
   `archived_product_immutable` error; the product remains `archived`.

5. **Given** a product in `active` status, **When** a catalog manager attempts to
   delete it, **Then** the system rejects the deletion with a `deactivate_before_delete`
   error; the product is unchanged.

---

### User Story 4 — Control Product Visibility (Priority: P2)

A catalog manager controls which products are publicly visible and on which sales
channels they appear. A product that is `active` may still be hidden from specific
channels or excluded from search results via explicit visibility flags.

**Why this priority**: Visibility rules are what translate internal product state into
consumer-facing availability. Incorrect visibility causes products to appear when they
should not (or vice versa), directly impacting sales and trust.

**Independent Test**: An `active` product can be hidden from a specific channel while
remaining visible on others. The same product can be excluded from search results
without changing its status. Both behaviors are independently toggleable.

**Acceptance Scenarios**:

1. **Given** an `active` product with default visibility, **When** a consumer queries
   the public catalog, **Then** the product appears in results.

2. **Given** an `active` product explicitly excluded from channel `storefront-b`,
   **When** channel `storefront-b` queries the catalog, **Then** the product does NOT
   appear; **When** channel `storefront-a` queries the catalog, **Then** the product
   DOES appear.

3. **Given** an `active` product with `search_visible: false`, **When** a search query
   is executed, **Then** the product does NOT appear in search results, but it CAN still
   be retrieved directly by ID or SKU.

4. **Given** a product in `draft`, `inactive`, or `archived` status, **When** any
   consumer queries the public catalog listing, **Then** the product does NOT appear
   regardless of its visibility flags.

---

### Edge Cases

- A configurable product whose last variant is soft-deleted: the parent MUST transition
  to `inactive` automatically if it was `active`.
- A slug collision between two non-archived products: the system MUST reject the
  duplicate slug with a `duplicate_slug` error.
- A product activated without a primary media asset: this is permitted; a missing image
  is a content gap, not a lifecycle blocker.
- A variant axis defined with no allowed values: the system MUST reject it with a
  `variant_axis_requires_values` error.
- Concurrent status transitions on the same product (two requests simultaneously):
  the system MUST process them sequentially; only the first transition succeeds.

---

## Requirements *(mandatory)*

### Functional Requirements

**Product Identity**

- **FR-001**: Every product MUST be assigned a globally unique internal identifier upon creation.
- **FR-002**: Every product MUST have a SKU that is unique across all products and all variants in the catalog.
- **FR-003**: Every product MUST have a name and a URL-safe slug. Slugs MUST be unique among non-archived products.
- **FR-004**: The system MUST reject any creation or update that would result in a duplicate SKU or a duplicate slug among non-archived products.

**Product Types**

- **FR-005**: The system MUST support two product types: `simple` (single SKU, no variants) and `configurable` (one or more variant axes, one or more child variants).
- **FR-006**: The product type MUST be immutable after creation.
- **FR-007**: The type field MUST be designed to accommodate future types (bundle, kit, digital, service) without schema redesign.

**Variants**

- **FR-008**: A configurable product MUST define at least one variant axis before any variant can be created.
- **FR-009**: Each variant MUST have its own globally unique SKU, independently from its parent product.
- **FR-010**: Each variant MUST have a unique combination of attribute values within its parent product; duplicate combinations MUST be rejected.
- **FR-011**: Variants are independently identifiable by SKU; a lookup by variant SKU MUST return the variant data without requiring knowledge of the parent product SKU.

**Attributes**

- **FR-012**: Products MUST support the following standard attributes: `description`, `short_description`, `brand`, `categories` (one-to-many), `dimensions` (height, width, depth), `weight`, `seo_title`, `seo_description`, `seo_canonical_url`.
- **FR-013**: Products MUST support a `metadata` field for arbitrary key-value pairs that do not belong to the standard attribute set.
- **FR-014**: The attribute model MUST support custom, business-defined attributes that can be added without code changes.
- **FR-015**: Custom attribute definitions MUST specify: name, data type (string, number, boolean, date), and whether a value is required.

**Lifecycle States**

- **FR-016**: Every product MUST be in exactly one of these states at all times: `draft`, `active`, `inactive`, `archived`.
- **FR-017**: The system MUST enforce the following permitted transitions only:
  - `draft → active` (requires: SKU, name, slug present; configurable products require ≥1 variant)
  - `draft → inactive` (direct deactivation without prior publication)
  - `active → inactive`
  - `active → archived`
  - `inactive → active`
  - `inactive → archived`
  - All other transitions MUST be rejected.
- **FR-018**: `archived` is a terminal state. No transition out of `archived` is permitted.
- **FR-019**: A product in `active` status MUST NOT be soft-deleted directly; it MUST be deactivated first.

**Visibility**

- **FR-020**: Only products in `active` status MUST be returned by public catalog queries. `draft`, `inactive`, and `archived` products MUST be excluded.
- **FR-021**: Each product MUST support a set of excluded channel identifiers. A product excluded from a channel MUST NOT appear in that channel's catalog query, even if its status is `active`.
- **FR-022**: Each product MUST support a `search_visible` boolean flag. When `false`, the product MUST be excluded from search-context queries but MUST remain retrievable by direct ID or SKU lookup.
- **FR-023**: Visibility flags do not alter the product's lifecycle state.

**Domain Events**

- **FR-024**: The system MUST emit the following events on the corresponding actions:
  - `ProductCreated` — product first persisted
  - `ProductUpdated` — any field on product or variant modified
  - `ProductActivated` — status transitions to `active`
  - `ProductArchived` — status transitions to `archived`
  - `VariantCreated` — new variant added to a configurable product
- **FR-025**: Every event MUST be serializable to JSON and MUST include: event name, product ID, actor ID, ISO timestamp, and a payload of changed fields with previous and new values where applicable.

### Key Entities

- **Product**: The root aggregate. Owns its identity (ID, SKU, name, slug), type, lifecycle state, standard attributes, metadata, visibility flags, and media references.
- **Variant**: A child of a `configurable` Product. Has its own ID, SKU, and a unique combination of variant attribute values. Independently referenceable by downstream modules.
- **VariantAxis**: A named dimension used to differentiate variants of a configurable product (e.g., `Color`, `Size`, `Material`). Belongs to the parent product.
- **VariantAxisValue**: A permitted value for a given VariantAxis (e.g., `Red`, `Blue` for the `Color` axis).
- **Category**: A hierarchical classification node. Products may belong to multiple categories. Owned by the Catalog Core.
- **Brand**: A named entity representing the product's manufacturer or label. Owned by the Catalog Core.
- **ProductAttribute**: A custom attribute definition (name, type, required flag) applicable to products.
- **ProductAttributeValue**: The resolved value of a ProductAttribute for a specific product instance.
- **MediaAsset**: A reference to a media file (URL, alt text, type, sort order, primary flag) attached to a product or variant. The Catalog Core stores references only — physical storage is external.
- **LifecycleTransition**: An immutable record of a state change event (from state, to state, actor, timestamp, reason).

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A catalog manager can create a fully-described simple product (all standard attributes filled) in under 3 minutes without assistance.
- **SC-002**: A catalog manager can create a configurable product with 3 variant axes and 10 variants in under 10 minutes without assistance.
- **SC-003**: Any product or variant is retrievable by its unique SKU with 100% accuracy — no false positives, no false negatives.
- **SC-004**: An invalid lifecycle transition (e.g., `archived → active`) is rejected 100% of the time with a descriptive error; the product state is never corrupted.
- **SC-005**: All five domain events (`ProductCreated`, `ProductUpdated`, `ProductActivated`, `ProductArchived`, `VariantCreated`) are emitted within the same operation boundary as the triggering action — zero event loss under normal conditions.
- **SC-006**: The Catalog Core module passes its full test suite in complete isolation from all other modules — no shared state, no cross-module database queries, no direct class instantiation across boundaries.
- **SC-007**: A new custom attribute type can be introduced without requiring changes to any existing product record or downstream module contract.

---

## Domain Boundaries

### This Module Owns

- Product identity: internal ID, SKU, name, slug
- Product type classification: simple, configurable (extensible)
- Variant structure: variant axes, axis values, variant SKUs, variant attribute combinations
- Standard product attributes: description, short description, brand, categories, dimensions, weight, SEO fields
- Custom attribute definitions and values
- Basic metadata (key-value `metadata` field)
- Lifecycle state and state machine enforcement
- Visibility flags: per-channel exclusions, search visibility toggle
- Media asset references (URL, alt text, sort order, primary flag) — not physical storage
- Domain events for all product and variant lifecycle changes
- Category and Brand as catalog-owned classification entities

### This Module Does NOT Own

- **Stock / Inventory**: Quantities, warehouse locations, stock reservations → Inventory module
- **Pricing**: Base prices, discounts, tax rates, price lists, currency → Pricing module
- **Promotions**: Discount rules, coupon codes, campaign logic → Promotions module
- **Orders**: Order lines, fulfillment status, order history → Orders module
- **Warehouse**: Physical logistics, receiving, replenishment → Warehouse module
- **Search Engine**: Index management, full-text search, ranking algorithms → Search module / infrastructure
- **Media Storage**: File hosting, CDN, image processing → Media module / infrastructure

### Integration Contracts (Outbound)

All downstream modules consume the Catalog Core through these contracts — they MUST NOT
read catalog data directly from the catalog's data store:

| Contract | Mechanism | Purpose |
|---|---|---|
| Product identity lookup (by ID or SKU) | Synchronous API | Downstream modules resolve product references |
| Variant identity lookup (by variant SKU) | Synchronous API | Inventory and Pricing reference variants |
| Product lifecycle events | Asynchronous domain events | Downstream modules react to catalog changes |

---

## Business Rules

- **BR-001**: SKU uniqueness is global across all products and all variants. No two records of any type may share a SKU.
- **BR-002**: A `configurable` product MUST define at least one VariantAxis before any Variant can be created.
- **BR-003**: A `configurable` product MUST have at least one Variant before it can transition to `active`.
- **BR-004**: A Variant's attribute combination (the set of VariantAxisValues) MUST be unique within its parent product.
- **BR-005**: Product type (`simple` / `configurable`) is immutable after first creation; it cannot be changed.
- **BR-006**: A product's slug MUST be unique among all non-archived products. Archived products retain their slug to preserve historical references.
- **BR-007**: The `archived` state is terminal. No actor, including Product Admin, can transition a product out of `archived`.
- **BR-008**: A product in `active` status cannot be soft-deleted. It MUST be deactivated (→ `inactive`) before deletion is permitted.
- **BR-009**: If a configurable product's last remaining Variant is deleted or archived, the parent product MUST automatically transition to `inactive` if it was `active`.
- **BR-010**: Channel visibility exclusions are additive. A product is visible on all channels by default; channels are explicitly listed as exclusions per product.
- **BR-011**: Visibility flags (`search_visible`, channel exclusions) do not alter and cannot override the lifecycle state. A `draft` product with `search_visible: true` is still not visible to consumers.

---

## Assumptions

- The platform is initially single-tenant; multi-tenant scoping is a future evolution and does not affect this specification.
- Media file storage and CDN are managed by an external infrastructure layer. The Catalog Core stores references (URLs) only.
- Authentication and authorization are enforced by the Authentication module. The Catalog Core receives a verified actor identity on every request and does not re-authenticate.
- Basic metadata (`metadata` key-value field) does not require indexing for filtering; it is intended for lightweight custom data and integration annotations.
- The initial implementation covers `simple` and `configurable` types only. `bundle`, `kit`, `digital`, and `service` are future types and are not in scope for this specification.
- Pricing (even a single base price) is not stored in the Catalog Core. Price references that appear in catalog API responses are resolved by the Pricing module and injected at query time.

---

## Glossary — Ubiquitous Language

This glossary defines the canonical terms used within the Product Catalog Core bounded
context. All team members, specifications, code, events, and APIs MUST use these terms
consistently.

| Term | Definition |
|---|---|
| **Product** | The root aggregate representing a single sellable offering or the parent of a family of Variants. Owns identity, attributes, state, and visibility. |
| **Simple Product** | A Product with a single SKU and no Variant Axes. Purchased directly. |
| **Configurable Product** | A Product that offers multiple purchasable options defined by Variant Axes. Not directly purchasable itself; its Variants are. |
| **Variant** | A unique, purchasable configuration of a Configurable Product. Has its own SKU and a unique combination of VariantAxisValues. |
| **Variant Axis** | A named dimension that differentiates Variants of a Configurable Product (e.g., Color, Size). |
| **Variant Axis Value** | A permitted value within a Variant Axis (e.g., Red for Color). |
| **Attribute Combination** | The complete set of VariantAxisValues that uniquely identifies a Variant within its parent Configurable Product. |
| **SKU** | Stock Keeping Unit. A globally unique alphanumeric code assigned to a Product or Variant. |
| **Slug** | A URL-safe, human-readable identifier derived from the product name. Unique among non-archived products. |
| **Lifecycle State** | The current operational status of a Product: `draft`, `active`, `inactive`, or `archived`. |
| **Draft** | Initial lifecycle state. Product is being defined. Not visible to any consumer. |
| **Active** | Published lifecycle state. Product is visible to consumers per its visibility flags. |
| **Inactive** | Temporarily unpublished state. Product is hidden from consumers but retains all data and can be re-activated. |
| **Archived** | Terminal lifecycle state. Product is permanently retired. Cannot be re-activated. Not visible or searchable. |
| **Lifecycle Transition** | A permitted state change following the enforced state machine. Emits a domain event. |
| **Visibility Flag** | A per-product boolean or set that controls consumer-facing availability independently of lifecycle state. |
| **Channel Exclusion** | An explicit flag indicating a product should not appear in a specific sales channel's catalog, even if `active`. |
| **Search Visibility** | A boolean flag (`search_visible`) indicating whether an `active` product should appear in search-context queries. |
| **Domain Event** | An immutable record of a significant business action, named in past tense (e.g., `ProductCreated`). Consumed by other modules. |
| **Bounded Context** | The explicit boundary within which this domain model is consistent. The Catalog Core is one bounded context. |
| **Ubiquitous Language** | The shared vocabulary used consistently across code, specs, events, and conversations within this bounded context. |
| **Category** | A hierarchical classification node. Products may belong to multiple Categories. Owned by the Catalog Core. |
| **Brand** | A named entity representing a product's manufacturer or label. Owned by the Catalog Core. |
| **Metadata** | A product-level key-value store for non-standard, integration-specific, or lightweight custom data fields. |
| **MediaAsset** | A reference (URL, alt text, type, sort order, primary flag) to a media file attached to a product or variant. Physical storage is external. |
| **Standard Attribute** | A predefined, named attribute field on every product (e.g., description, weight, SEO title). |
| **Custom Attribute** | A business-defined attribute added without code changes, using the extensible attribute model. |
