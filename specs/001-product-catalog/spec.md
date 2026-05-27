# Feature Specification: Product Catalog Management

**Feature Branch**: `001-product-catalog`

**Created**: 2026-05-27

**Status**: Draft

**Input**: User description: "Create the baseline specification for the Product Catalog
Management domain module of a modular Laravel-based e-commerce platform."

---

## Domain Overview

The **Product Catalog** is the central repository of all product information within
the e-commerce platform. It is the authoritative source of truth for what the business
sells — not how much stock exists, nor at what price, nor under which promotion.

The module governs the entire lifecycle of a product from initial draft through
publication, deactivation, and archival. It defines the structure, identity,
classification, and presentation attributes of every product.

This module is **transversal**: it is consumed by Sales, Orders, Inventory, Pricing,
Promotions, Reporting, Search, and future external integrations. Its contracts and
events form the foundation upon which all downstream commerce operations depend.

---

## Actors

| Actor | Role |
|---|---|
| **Catalog Manager** | Internal staff responsible for creating and maintaining products |
| **Product Admin** | Elevated role with authority to archive and hard-delete products |
| **Sales Channel** | External or internal consumer reading published catalog data |
| **Downstream Module** | Any internal module (Orders, Inventory, Pricing, etc.) consuming catalog events or APIs |
| **Search Indexer** | Background service responsible for indexing catalog data for search |
| **AI Agent** | Automated collaborator generating or reviewing product data via specification-driven workflows |

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Catalog Manager Creates a Simple Product (Priority: P1)

A catalog manager creates a new simple product with all required identification fields,
assigns it to a category, adds a description and primary image, and publishes it so that
it becomes visible to sales channels.

**Why this priority**: This is the foundational capability of the module. Without it,
no other scenario is possible. Every downstream module depends on published products
existing in the catalog.

**Independent Test**: A simple product can be created, published, and retrieved via
the public product API without any variant or pricing data. The test is complete when
the product appears in the product listing with status `active`.

**Acceptance Scenarios**:

1. **Given** a catalog manager is authenticated, **When** they submit a valid product
   creation request with SKU, name, slug, and category, **Then** the product is created
   with status `draft` and a `ProductCreated` event is emitted.

2. **Given** a product in `draft` status, **When** the catalog manager activates it,
   **Then** its status transitions to `active`, it becomes publicly visible, and a
   `ProductActivated` event is emitted.

3. **Given** a SKU that already exists in the catalog, **When** a creation request is
   submitted with the same SKU, **Then** the system rejects the request with a validation
   error identifying the duplicate SKU.

4. **Given** a product missing required fields (SKU, name, or slug), **When** a creation
   request is submitted, **Then** the system returns a structured validation error listing
   each missing field.

---

### User Story 2 — Catalog Manager Creates a Configurable Product with Variants (Priority: P2)

A catalog manager creates a configurable product (e.g., a T-shirt available in
multiple colors and sizes). Each combination of attributes constitutes a variant with
its own SKU, independently linkable to stock and pricing.

**Why this priority**: Configurable products represent the majority of SKUs in a typical
fashion or multi-option e-commerce catalog. The variant model is foundational to
Inventory, Pricing, and Orders.

**Independent Test**: A configurable product with two variants can be created and each
variant retrieved independently by its own SKU via the API. The test is complete when
variant data is accessible without querying the parent product.

**Acceptance Scenarios**:

1. **Given** a configurable product with `color` and `size` as variant axes, **When** a
   variant is created with `color=Red, size=M`, **Then** the variant has its own unique
   SKU, is linked to the parent product, and a `VariantCreated` event is emitted.

2. **Given** a configurable product, **When** a variant is created with an attribute
   combination that already exists under the same parent, **Then** the system rejects
   the request with a uniqueness violation error.

3. **Given** a variant with its own SKU, **When** the Inventory module queries by
   variant SKU, **Then** it receives the variant's identity independently of the
   parent product.

---

### User Story 3 — Catalog Manager Manages Product Lifecycle (Priority: P2)

A catalog manager transitions products through their defined lifecycle states: draft →
active → inactive → archived. Each transition follows explicit business rules and emits
the appropriate domain event.

**Why this priority**: Lifecycle management is how the business controls what is visible
and purchasable at any given time. Incorrect lifecycle transitions cause downstream
inconsistencies (orders referencing archived products, search surfacing inactive items).

**Independent Test**: A product can be cycled through all valid state transitions, with
invalid transitions (e.g., archived → active) being rejected, and each valid transition
producing the corresponding domain event.

**Acceptance Scenarios**:

1. **Given** a product in `draft` status, **When** the catalog manager archives it
   directly, **Then** the system rejects the transition because `draft → archived` is
   not a permitted transition.

2. **Given** a product in `active` status, **When** the catalog manager deactivates it,
   **Then** its status becomes `inactive`, it is removed from public visibility, and a
   `ProductUpdated` event is emitted with the status change recorded.

3. **Given** a product in `inactive` status, **When** the catalog manager archives it,
   **Then** its status becomes `archived`, it is excluded from all listings and search,
   and a `ProductArchived` event is emitted.

---

### User Story 4 — Sales Channel Searches and Retrieves Products (Priority: P3)

A sales channel (storefront, mobile app, or third-party integration) searches the
catalog by SKU, name, brand, category, or attribute, and retrieves paginated, filtered
product listings and individual product detail views.

**Why this priority**: Read operations are the highest-volume interaction with the
catalog. They must be performant, paginable, filterable, and consistent across all
consumers.

**Independent Test**: A catalog with 100+ products can be searched by name, filtered
by category, and paginated in pages of 20. Results contain only `active` products
visible to the requesting channel.

**Acceptance Scenarios**:

1. **Given** an authenticated sales channel, **When** it requests the product listing
   with filter `category=shoes&status=active`, **Then** only active shoes are returned
   in the response, paginated with cursor or offset metadata.

2. **Given** a search query matching both the name and SKU of a product, **When** the
   search API is called, **Then** the product appears in results ranked by relevance.

3. **Given** a product in `archived` or `inactive` status, **When** the public product
   listing API is queried, **Then** that product does NOT appear in results.

---

### User Story 5 — Product Admin Manages Media Assets (Priority: P3)

A product admin uploads, reorders, and removes images from a product gallery. One image
is designated as the primary image. The gallery supports future extensibility for video
and rich media.

**Why this priority**: Media is a critical conversion driver in e-commerce. Structured
gallery management with a defined primary image is required by storefronts, search
indexers, and reporting.

**Independent Test**: A product gallery can have images added, reordered, and a primary
image designated. The primary image is returned as the first item in the media array
from the API.

**Acceptance Scenarios**:

1. **Given** a product with three images, **When** the admin designates image #2 as
   primary, **Then** the API returns image #2 first in the media array, and a
   `ProductUpdated` event is emitted.

2. **Given** a product with a primary image, **When** the primary image is removed,
   **Then** the system either designates the next image as primary automatically or
   leaves the product without a primary image (not a blocking error), and emits a
   `ProductUpdated` event.

---

### Edge Cases

- What happens when a catalog manager attempts to activate a product with no SKU set?
  → System MUST block the transition and return a validation error.
- What happens when a slug conflicts with an existing active product?
  → System MUST reject the creation or update with a uniqueness error.
- What happens when a configurable product's last variant is deleted?
  → The parent product remains; it reverts to a state requiring at least one variant
    before it can be re-activated.
- What happens when a search query returns zero results?
  → System returns an empty array with HTTP 200, not a 404.
- What happens when a downstream module (e.g., Orders) references a product that is
  subsequently archived?
  → The Catalog module does NOT invalidate historical references; downstream modules
    manage their own consistency rules via the `ProductArchived` event.

---

## Requirements *(mandatory)*

### Functional Requirements

**Product Identity & Lifecycle**

- **FR-001**: The system MUST assign a unique internal identifier to every product upon creation.
- **FR-002**: Every product MUST have a SKU that is globally unique across all products and variants.
- **FR-003**: Every product MUST have a human-readable name and a URL-safe slug; slugs MUST be unique across active products.
- **FR-004**: The system MUST enforce the product status state machine: `draft → active`, `draft → archived`, `active → inactive`, `active → archived`, `inactive → active`, `inactive → archived`. Any other transition MUST be rejected.
- **FR-005**: The system MUST support soft-deletion of products in `draft` or `inactive` status. Products in `active` status MUST be deactivated before deletion is permitted.

**Product Types & Variants**

- **FR-006**: The system MUST distinguish between `simple` products (single SKU, no variant axes) and `configurable` products (one or more variant axes, multiple child variants).
- **FR-007**: Each variant of a configurable product MUST have its own unique SKU, independent from the parent product SKU.
- **FR-008**: The system MUST prevent duplicate attribute combinations within the same configurable product.
- **FR-009**: The system MUST support future product types (bundles, kits, digital, services) without requiring schema redesign; the type field MUST be extensible.

**Product Attributes**

- **FR-010**: Products MUST support the following standard attribute fields: description, short description, brand, categories (one-to-many), images, dimensions (height, width, depth), weight, metadata (key-value pairs), SEO fields (meta title, meta description, canonical URL), and custom attributes.
- **FR-011**: Custom attributes MUST be definable without code changes; the attribute model MUST be extensible via a schema-free or EAV-compatible structure.

**Catalog Visibility**

- **FR-012**: Only products with status `active` MUST be returned by public-facing catalog APIs.
- **FR-013**: The system MUST support channel visibility flags per product, enabling a product to be active globally but hidden from specific sales channels.
- **FR-014**: Products excluded from search MUST NOT appear in search results even if their status is `active`.

**Searchability**

- **FR-015**: The system MUST support filtering products by: SKU (exact match), name (partial match), brand, category, status, and custom attribute values.
- **FR-016**: The system MUST expose a search interface that can be backed by multiple search engine implementations (native DB, Elasticsearch, Typesense, etc.) without changing the API contract.

**Media Management**

- **FR-017**: A product MUST support zero or more media assets in an ordered gallery.
- **FR-018**: One media asset per product MUST be designatable as the primary image.
- **FR-019**: The media model MUST support future extension to video and rich media types without requiring a schema migration that affects existing image records.

**Auditability**

- **FR-020**: The system MUST record an audit trail entry for: product creation, status transitions, SKU changes, and any modification to price-related fields owned by this module.
- **FR-021**: Audit entries MUST capture: the actor (user or system), the timestamp, the field changed, the previous value, and the new value.

**Events**

- **FR-022**: The system MUST emit the following domain events on the corresponding business actions:
  - `ProductCreated` — when a product is first persisted
  - `ProductUpdated` — when any product field is modified
  - `ProductActivated` — when status transitions to `active`
  - `ProductArchived` — when status transitions to `archived`
  - `VariantCreated` — when a new variant is added to a configurable product
- **FR-023**: All domain events MUST be serializable to JSON and MUST include: event name, product ID, timestamp, and a payload of changed fields.

**APIs**

- **FR-024**: The module MUST expose versioned APIs (e.g., `/api/v1/products`) for: create product, update product, retrieve product by ID or slug, list products (paginated), archive/deactivate product, manage variants, and search/filter products.
- **FR-025**: All list and search APIs MUST support: pagination (page/cursor), sorting (by name, created date, updated date), and filtering (by status, category, brand, type).
- **FR-026**: All APIs MUST return structured error responses with field-level validation details.
- **FR-027**: OpenAPI 3.x documentation MUST be maintained for all APIs and kept in sync with implementation.

### Key Entities

- **Product**: The core aggregate. Represents a single sellable item or the parent of a family of variants. Owns lifecycle state, identity, attributes, and media.
- **Variant**: A specific configuration of a configurable product. Has its own SKU, its own attribute combination, and independent linkage points to Inventory and Pricing.
- **ProductType**: A classification that determines structural rules (simple, configurable, bundle, kit, digital, service).
- **Category**: A hierarchical classification node. Products may belong to multiple categories.
- **Brand**: A named entity representing the manufacturer or label. Owned by the Catalog module.
- **MediaAsset**: A media file reference (image URL, alt text, sort order, type) attached to a product or variant.
- **AuditEntry**: An immutable record of a change event on a product or variant.
- **ProductAttribute**: A custom attribute definition (name, type, allowed values) that can be attached to products.
- **ProductAttributeValue**: The resolved value of a ProductAttribute for a specific product.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A catalog manager can create, configure, and publish a simple product in under 5 minutes without assistance.
- **SC-002**: A catalog manager can create a configurable product with up to 50 variants in under 15 minutes without assistance.
- **SC-003**: Product listings return results for up to 10,000 active products within a time frame that maintains a responsive user experience (no degradation relative to a 100-product catalog for paginated queries).
- **SC-004**: Search queries against the catalog return results with no false positives (archived or inactive products MUST NOT appear in active-only results) — 100% accuracy.
- **SC-005**: All domain events (ProductCreated, ProductActivated, ProductArchived, VariantCreated) are emitted within the same transaction boundary as the triggering action — zero event loss under normal operation.
- **SC-006**: Every public catalog API endpoint is documented in OpenAPI 3.x and passes contract validation — 100% coverage.
- **SC-007**: The module can be tested in complete isolation from all other modules — no shared database queries, no direct module-to-module class calls.
- **SC-008**: Downstream modules consuming catalog events (Inventory, Pricing, Orders) do not require changes when a new optional product attribute is introduced.

---

## Domain Boundaries

### This Module Owns

- Product identity (ID, SKU, name, slug)
- Product lifecycle and status management
- Product type classification
- Product attribute definitions and values
- Variant structure and attribute combinations
- Catalog visibility rules and channel flags
- Media asset references (not storage — storage belongs to a Media/CDN module)
- Brand and Category definitions as catalog-owned entities
- Domain events for all product lifecycle changes
- Audit trail for product mutations

### This Module Does NOT Own

- **Inventory**: Stock levels, warehouse quantities, stock reservations — owned by the Inventory module.
- **Pricing**: Base prices, discounts, tax rates, price lists — owned by the Pricing module.
- **Orders**: Order lines, order status, fulfillment — owned by the Orders module.
- **Payments**: Payment methods, transaction records — owned by the Payments module.
- **Shipping**: Shipping rates, carrier selection, delivery estimates — owned by the Shipping module.
- **Media Storage**: Physical file storage, CDN configuration — owned by a dedicated Media module or infrastructure layer.
- **Search Index Management**: The catalog exposes a search interface and emits events; a Search module or infrastructure layer manages the index.

### Integration Points

| Downstream Module | Integration Mechanism | Direction |
|---|---|---|
| Inventory | Domain events (`ProductCreated`, `VariantCreated`) + API (variant SKU lookup) | Catalog → Inventory |
| Pricing | Domain events (`ProductCreated`, `VariantCreated`) + API (product/variant ID) | Catalog → Pricing |
| Orders | API (product/variant retrieval by ID or SKU) | Orders → Catalog |
| Promotions | API (product/category query) | Promotions → Catalog |
| Search | Domain events (all product lifecycle events) | Catalog → Search |
| Reporting | Domain events + API (product listing) | Catalog → Reporting |

---

## Business Rules

- **BR-001**: SKU uniqueness is global across all products and all variants. No two records — regardless of type — may share a SKU.
- **BR-002**: A configurable product MUST define at least one variant axis before its first variant can be created.
- **BR-003**: A product cannot transition to `active` if it is missing: SKU, name, or slug.
- **BR-004**: A product in `active` status cannot be soft-deleted; it MUST be deactivated first.
- **BR-005**: Slugs MUST be unique among non-archived products. Archived products may retain their slug to preserve historical URLs.
- **BR-006**: A variant attribute combination MUST be unique within its parent configurable product.
- **BR-007**: Removing a product type's last required variant does not delete the parent product, but the parent MUST transition to `inactive` automatically if it was `active`.
- **BR-008**: Channel visibility flags are additive exclusions — a product is visible on all channels by default; channels are explicitly excluded per product.
- **BR-009**: Media asset sort order determines display order; primary image is always displayed first regardless of sort order.
- **BR-010**: Audit entries are immutable once written; they cannot be deleted or modified.

---

## Assumptions

- The platform uses a single-tenant model initially; multi-tenant capability is a future evolution (see Long-Term Evolution).
- Media file storage (S3, CDN) is handled by a separate infrastructure module; this module stores references (URLs, metadata) only.
- The initial search implementation uses the primary database; the search interface is designed to be replaced by Elasticsearch or Typesense without API changes.
- Currency is not managed by the Catalog module; all price-related fields (if any appear in catalog data) are owned by the Pricing module.
- Authentication and authorization are enforced by the Authentication module; the Catalog module assumes a verified actor identity is provided on each request.
- The initial scope targets the two primary product types (simple, configurable); bundle, kit, digital, and service types are deferred to a future specification.

---

## Risks and Open Questions

| # | Risk / Question | Impact | Mitigation |
|---|---|---|---|
| R-001 | Custom attribute extensibility model (EAV vs. JSON column vs. dedicated table) may constrain query performance at scale | Medium | Design the attribute interface as an abstraction; defer implementation choice to plan phase; ensure the spec is independent of this decision |
| R-002 | SKU global uniqueness enforcement across products and variants requires coordination during high-concurrency creation | Medium | Specify uniqueness as a business rule; enforce at domain level and database constraint; handle conflict as a business error, not a race condition |
| R-003 | Channel visibility rules may grow in complexity as new sales channels are onboarded | Low | Design channel visibility as a set of exclusions rather than an explicit allowlist; allows unlimited channels without schema changes |
| R-004 | Media asset ordering after primary image designation is unclear when the primary is removed | Low | BR-009 specifies primary image is always first; BR on removal to be clarified in `/speckit-clarify` if needed |
| R-005 | Downstream modules may start coupling to catalog internals (database tables) rather than contracts | High | Enforce module boundary through architectural review; catalog exposes only contracts and events — no shared database access |

---

## Future Extensibility Considerations

- **Product types**: Bundle, Kit, Digital, and Service types share the same identity and lifecycle model; they extend the type taxonomy without schema changes.
- **Multi-channel visibility**: The channel exclusion model scales to any number of channels; future channels require no catalog schema changes.
- **Search engine**: The search interface is designed as a contract; swapping the backing engine (DB → Elasticsearch → Typesense) requires no API change.
- **Microservice extraction**: The Catalog module owns its tables, its events, and its contracts. Extraction into a standalone service requires: (1) promoting the event bus to a message broker, (2) replacing in-process API calls with HTTP, and (3) running the module database independently. No other module changes are required.
- **Multi-tenancy**: Tenant scoping can be introduced as a cross-cutting concern on top of the existing product identity model without changing the domain model.
- **AI-driven enrichment**: The explicit attribute model and structured event stream make the catalog a natural candidate for AI-driven content generation (descriptions, SEO fields, category suggestions) as a future enhancement.

---

## Glossary

| Term | Definition |
|---|---|
| **Product** | A sellable item in the catalog. May be simple (single SKU) or configurable (parent of variants). |
| **SKU** | Stock Keeping Unit. A unique alphanumeric identifier assigned to a product or variant. Global uniqueness enforced. |
| **Variant** | A specific configuration of a configurable product defined by a unique combination of attribute values (e.g., Color=Red, Size=M). |
| **Configurable Product** | A product that offers multiple purchasable options defined by variant axes. The parent itself is not directly purchasable; its variants are. |
| **Simple Product** | A product with a single SKU and no variant axes. Directly purchasable. |
| **Variant Axis** | An attribute dimension used to define variants (e.g., Color, Size, Material). |
| **Slug** | A URL-safe, human-readable identifier derived from the product name. Used in product URLs. Must be unique among non-archived products. |
| **Lifecycle State** | The current operational status of a product: Draft, Active, Inactive, or Archived. |
| **Draft** | A product that is being created and is not yet ready for publication. Not visible to sales channels. |
| **Active** | A published product visible to all sales channels (unless explicitly excluded). |
| **Inactive** | A product that has been temporarily unpublished. Not visible to sales channels but not permanently removed. |
| **Archived** | A product that has been permanently retired. Not visible to sales channels, not searchable, and cannot be reactivated. |
| **Channel Visibility** | A per-product flag set that excludes the product from specific sales channels while keeping it globally active. |
| **Domain Event** | An immutable record of a significant business action that occurred, named in past tense (e.g., `ProductCreated`). |
| **Bounded Context** | The explicit boundary within which a domain model is defined and consistent. The Catalog is its own bounded context. |
| **Audit Trail** | An immutable, append-only log of significant changes to a product, capturing actor, timestamp, field, and values. |
| **OpenAPI** | A specification format (version 3.x) used to document and validate REST API contracts. |
| **EAV** | Entity-Attribute-Value. A data model pattern for flexible, schema-free attribute storage. Referenced as one implementation option for custom attributes. |
| **Transversal Module** | A module whose data is consumed by many other modules. The Catalog is transversal because all commerce operations reference products. |
