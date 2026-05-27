<!--
SYNC IMPACT REPORT
==================
Version change: [template] → 1.0.0
Modified principles: N/A — initial ratification; all 12 principles newly authored from template placeholders.
Added sections:
  - Core Principles (12 principles):
      I.   Domain-Driven Design (DDD)
      II.  Modular Architecture
      III. API First
      IV.  Clean Code and Maintainability
      V.   Testing Strategy
      VI.  Database and Persistence
      VII. Event-Driven Readiness
      VIII.Security and Reliability
      IX.  Frontend Principles
      X.   AI Collaboration Rules
      XI.  Documentation Rules
      XII. Long-Term Evolution
  - Development Standards (new section)
  - Governance (expanded from template placeholder)
Removed sections: N/A — template placeholders replaced; no section removals.
Templates reviewed:
  - ✅ .specify/templates/plan-template.md — "Constitution Check" gate is dynamically
       filled per-feature by /speckit-plan; no structural change required.
  - ✅ .specify/templates/spec-template.md — Requirements, testing, and API sections
       align with Principles III, IV, and V; no change required.
  - ✅ .specify/templates/tasks-template.md — Phase structure (Setup → Foundational →
       User Stories → Polish) aligns with Principles II, V, and VI; no change required.
  - ✅ .specify/extensions/git/commands/ — Git extension commands are infrastructure
       utilities; no constitution principle references to update.
  - ⚠  README.md — Does not exist; consider creating one that references this
       constitution and the SDD workflow.
Deferred TODOs: None. All placeholders resolved.
-->

# Shop Cart Constitution

## Core Principles

### I. Domain-Driven Design (DDD)

The codebase MUST be organized by business domains rather than technical layers. Each
bounded context MUST fully encapsulate its own Entities, Value Objects, Services,
Repositories, Policies, Events, and Contracts. Domains MUST NOT couple directly to
infrastructure concerns (databases, queues, HTTP clients, third-party SDKs); all
infrastructure access MUST flow through interfaces (Contracts) defined within the domain.

**Rationale**: Aligning code structure with the business model makes the codebase
navigable for both human developers and AI coding agents. Infrastructure isolation
prevents domain logic from bleeding into technology-specific layers and preserves the
ability to extract modules into independent services without rewriting core business
logic.

### II. Modular Architecture

Every major business capability MUST reside in an isolated, independently testable module.
The initial module set includes: Catalog, Products, Inventory, Pricing, Customers, Orders,
Payments, Shipping, Promotions, Authentication, and Reporting. Modules MUST communicate
exclusively through contracts (interfaces), domain events, versioned APIs, or application
services. Direct cross-module class instantiation is PROHIBITED. Shared mutable logic
between modules is PROHIBITED.

**Rationale**: Module isolation enables independent delivery, per-module horizontal
scaling, and low-risk future microservice extraction. Prohibiting direct cross-module
coupling eliminates hidden dependencies that turn into migration blockers.

### III. API First

Every business capability MUST be defined as a versioned API contract before any
implementation begins. OpenAPI 3.x documentation is MANDATORY for all public and
internal APIs. API paths MUST follow a versioned scheme (e.g., `/api/v1/`). API
contracts are first-class architectural artifacts: they MUST NOT change in a
backward-incompatible way without a specification update, a new version segment, and
a documented migration path for consumers.

**Rationale**: API-first ensures integration boundaries are explicit, discoverable,
and stable. Documentation-first prevents undocumented behavior from accreting. Versioning
protects module consumers from breaking changes during iterative development.

### IV. Clean Code and Maintainability

Code MUST prioritize readability over cleverness. Hidden magic, implicit framework
behavior, and opaque abstractions MUST be avoided or explicitly justified and documented
when unavoidable. Business rules MUST be named using domain terminology and MUST be
traceable to their originating specification. Every class MUST have a Single
Responsibility. Strict PHP typing (`declare(strict_types=1)`) is REQUIRED on all files.
Static analysis MUST be enforced at PHPStan level 8 or above on all new and modified code.

**Rationale**: Readability is non-negotiable because both human developers and AI coding
agents consume the codebase. Implicit behavior creates ambiguity that produces incorrect
AI-generated suggestions and obscures bugs. PHPStan level 8+ catches type errors before
runtime and enforces contract correctness.

### V. Testing Strategy

All business-critical behavior MUST be covered by automated tests before a feature is
considered complete. Tests MUST be structured as:

- **Unit tests**: domain logic exercised in complete isolation — no I/O, no Laravel
  framework bootstrapping, no database.
- **Integration tests**: interactions between modules and their infrastructure adapters
  (repositories, queues, external APIs).
- **Feature tests**: full HTTP/API request-response cycles validating end-to-end behavior.

Tests are specifications. They MUST be written as part of the implementation cycle, not
appended after the fact. A pull request that introduces business logic without
corresponding tests MUST NOT be merged. A feature with outstanding test failures MUST NOT
be declared complete.

**Rationale**: Tests are the executable contract between specification and implementation.
They provide a regression safety net for refactoring and allow AI-generated code to be
validated automatically without manual inspection of every line.

### VI. Database and Persistence

Database schemas MUST be designed for scalability and future service decomposition.
Each module MUST own its tables explicitly; cross-module foreign key constraints are
DISCOURAGED — prefer event-driven consistency or identifier-based references across
module boundaries. All Laravel migrations MUST implement reversible `up()` and `down()`
methods; a migration with an empty or no-op `down()` MUST NOT be merged. Schema changes
that affect module contracts MUST be accompanied by a specification update.

**Rationale**: Schema ownership mirrors module ownership, making future service extraction
a schema-split rather than a full redesign. Reversible migrations reduce deployment risk
and enable rollback without data loss.

### VII. Event-Driven Readiness

All significant business actions MUST emit named domain events immediately after the
action is committed. Event class names MUST use past-tense, business-domain language
(e.g., `OrderPlaced`, `PaymentConfirmed`, `InventoryReserved`, `CustomerRegistered`).
The application MUST support asynchronous event processing via Laravel Queues. Events
MUST be serializable to JSON and MUST be consumable independently by any subscribing
module without shared state.

**Rationale**: Domain events enable loose coupling between modules, create a built-in
audit trail of business actions, and allow high-throughput operations to be processed
asynchronously. Business-intent naming makes event logs comprehensible to non-technical
stakeholders and AI agents alike.

### VIII. Security and Reliability

Authentication and authorization are MANDATORY across all protected operations. No API
endpoint or controller action accessing protected resources may execute without explicit
policy or gate validation — implicit access is PROHIBITED. Sensitive operations
(payments, order mutations, admin actions, data exports) MUST produce tamper-evident
audit log entries. Input validation MUST be enforced at two layers: the API boundary
(request validation) and the domain layer (value objects, domain services). The system
MUST fail predictably: all exceptions MUST be caught, logged with full operational
context, and surfaced as structured error responses — uncaught exceptions reaching the
user are a defect.

**Rationale**: Defense in depth at multiple layers prevents bypasses at any single point.
Audit trails are a legal and operational requirement for e-commerce platforms. Predictable
failure modes reduce mean time to diagnosis and minimize customer-visible downtime.

### IX. Frontend Principles

Backend and frontend concerns MUST remain architecturally decoupled. Blade templates,
Livewire components, Vue, React, or direct API consumers MAY coexist provided that module
boundaries remain clear and the rendering technology does not influence backend design
decisions. The frontend layer MUST NOT encode or enforce business rules; all business
rules MUST be enforced server-side regardless of frontend behavior. UI components MUST
treat the backend as an API, even if co-located in the same repository.

**Rationale**: Decoupling enables independent evolution of UI technology without
refactoring domain logic. Server-side enforcement of business rules prevents client-side
bypasses, ensures correctness for non-browser API consumers, and guarantees rules apply
uniformly across all interfaces.

### X. AI Collaboration Rules

AI coding agents and code generation tools are first-class collaborators and MUST be
treated as such throughout specification, planning, and implementation. Specifications
MUST be sufficiently explicit and unambiguous to support autonomous implementation —
vague or underspecified requirements MUST be clarified via `/speckit-clarify` before
any implementation begins. Generated code MUST be deterministic, readable, and fully
reviewable by human developers. No AI-generated code may be merged without (1) human
code review and (2) passing automated test validation. AI agents MUST NOT resolve
ambiguity by assumption; they MUST surface the ambiguity and request clarification.

**Rationale**: AI agents require the same precision that good engineering demands of
human developers. Explicit specifications reduce hallucination risk and maximize the
quality and correctness of AI-assisted output. Human review + automated tests form the
quality gate that makes AI collaboration safe.

### XI. Documentation Rules

Every module MUST contain a `README.md` in its root directory documenting: (1) Purpose —
what business capability this module owns; (2) Responsibilities — what it does and does
not do; (3) API contracts — links to OpenAPI specifications; (4) Domain terminology
glossary — ubiquitous language used within this bounded context; and (5) Integration
points — which other modules it communicates with and through what mechanism.
Architectural decisions that affect module boundaries, technology choices, or governance
MUST be recorded as Architecture Decision Records (ADRs) in `docs/adr/`. ADRs are
immutable once ratified; amendments require a new ADR that supersedes the prior record.

**Rationale**: Module documentation is a prerequisite for effective AI-assisted
development and long-term maintainability. Without it, AI agents lack the context to
generate correct, domain-aligned code. ADRs preserve the reasoning behind decisions,
preventing their reversal without understanding the original trade-offs.

### XII. Long-Term Evolution

The system MUST be designed from day one to support: (1) horizontal scaling of individual
modules behind load balancers or dedicated workers; (2) queue-based asynchronous
processing for high-throughput operations (order processing, payment webhooks, email
dispatch); (3) multi-tenant evolution should future business requirements demand it; and
(4) independent extraction of any module into a standalone service. Premature microservices
are PROHIBITED — the system starts as a modular monolith, and service extraction MUST only
occur when driven by operational evidence (performance, scale, team autonomy). Modular
boundaries MUST be preserved and hardened continuously within the monolith so that
extraction remains a low-risk operation at any future point.

**Rationale**: The modular monolith pattern provides the organizational and architectural
benefits of microservices — clear ownership, independent deployability of extracted
services — at a fraction of the operational complexity. Extraction becomes a bounded
refactoring operation rather than a rewrite when boundaries are clean and events are
well-defined from the start.

## Development Standards

The following standards govern day-to-day development and apply to all contributions:

- **Laravel conventions**: MUST be followed where they improve clarity, productivity, and
  community interoperability. A convention MAY be broken only when domain clarity or
  modularity explicitly requires it; any deviation MUST be documented with rationale in
  an inline comment or ADR.
- **Composition over inheritance**: Favor trait composition, dependency injection, and
  interface-driven design over class hierarchies. Abstract base classes are acceptable
  only for infrastructure adapters, not domain logic.
- **Explicit contracts over framework magic**: Prefer explicit service interfaces and
  constructor injection over implicit Laravel facade resolution wherever business logic
  is involved. Facades MAY be used in infrastructure layers and HTTP controllers.
- **CI/CD gates**: Every pull request MUST pass all automated tests (PHPUnit) and static
  analysis (PHPStan level 8+) before merge is permitted. CI failures are blocking; there
  are no exceptions.
- **Semantic naming**: All identifiers — classes, methods, tables, events, queue jobs, API
  endpoints — MUST use business-domain terminology rather than technical jargon.
  Abbreviations are PROHIBITED unless they are universally accepted in the e-commerce
  domain (e.g., `SKU`, `VAT`).
- **SDD workflow**: All features MUST follow the Specification-Driven Development
  lifecycle: Spec (`/speckit-specify`) → Clarify (`/speckit-clarify`) →
  Plan (`/speckit-plan`) → Tasks (`/speckit-tasks`) → Implement (`/speckit-implement`).
  Implementation MUST NOT begin before the plan is approved and tasks are defined.

## Governance

This constitution is the supreme governance document for the Shop Cart platform. It
supersedes all prior conventions, ad-hoc decisions, framework defaults, and informal
practices that conflict with its principles.

**Amendment procedure**: Amendments require (1) a written proposal describing the change
and its rationale submitted as a pull request updating this file, (2) team review and
explicit approval by at least one other contributor, and (3) a migration plan for
existing code if the amendment introduces a breaking change to prior guidance. Amendments
are applied by updating this file and incrementing the version per the versioning policy
below.

**Versioning policy**:
- **MAJOR**: Backward-incompatible principle removals or redefinitions that invalidate
  prior architectural decisions (e.g., removing a principle, reversing a MUST to
  MUST NOT).
- **MINOR**: New principles or sections added, or material expansion of existing
  guidance that introduces new mandatory behaviors.
- **PATCH**: Clarifications, wording improvements, typo fixes, and non-semantic
  refinements that do not alter intent or obligation.

**Compliance review**: All pull requests MUST include a Constitution Check in their
implementation plan (`plan.md`) verifying compliance with principles relevant to the
feature. Pull request reviewers are responsible for flagging violations before approval.
Merging a PR with known, unjustified violations constitutes a governance breach.

**Runtime guidance**: During AI-assisted development sessions, agents MUST load
`.specify/memory/constitution.md` as the canonical governance source before generating
specifications, plans, tasks, or implementation code.

**Version**: 1.0.0 | **Ratified**: 2026-05-27 | **Last Amended**: 2026-05-27
