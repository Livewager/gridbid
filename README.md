# GridBid Ad Platform

GridBid is a programmatic advertising platform purpose-built for marketplaces that sell time- or slot-based inventory (e.g., live event streams, in-stadium signage, betting apps). The platform coordinates how advertisers onboard, configure campaigns, place bids, and measure performance across the GridBid marketplace.

## Value Proposition
- **For advertisers:** One interface to discover available inventory, set goals, and bid with predictable outcomes.
- **For publishers/operators:** Automated demand sourcing, yield optimization, and transparent controls over how inventory is priced and allocated.
- **For GridBid operations:** Centralized tooling to vet inventory, enforce policies, and monitor real-time performance.

## Core Concepts
- **Inventory Grid:** Canonical catalog of ad opportunities (time slots, geo segments, channels) with pricing floors and availability windows.
- **Campaign:** Advertiser-defined objective containing targeting rules, creatives, budget, and pacing instructions.
- **Bid Strategy:** Algorithmic instructions (fixed CPM, target CPA, dynamic yield) that determine how aggressively the platform bids for qualifying inventory.
- **Marketplace Rules:** Policies that govern eligibility, frequency caps, creative compliance, and revenue share splits.
- **Insights & Reporting:** Unified data model for spend, win rate, revenue, and engagement.

## End-to-End Workflow

1. **Publisher onboarding**
   - Publisher submits inventory metadata and creative policies.
   - GridBid ingestion service validates feed, normalizes time slots, and publishes approved inventory to the grid catalog.

2. **Advertiser onboarding**
   - Advertiser account created with billing profile and compliance checks.
   - Creative review pipeline scans uploads (format checks, policy rules) before approval.

3. **Campaign configuration**
   - Campaign manager UI/API captures targeting parameters (inventory filters, audience attributes, geo/time constraints).
   - Budget service enforces total/flight budgets, pacing mode (accelerated, even), and goal KPIs (CPM/CPC/CPA).

4. **Bidding and auctions**
   - Real-time bidding engine evaluates eligible campaigns for each inventory event emitted from the grid.
   - Predictive models score opportunity fit; bid strategy module produces bid price respecting floors and budgets.
   - Auction service runs a sealed-bid, second-price (configurable) auction, declares winner, and generates ad serving directive.

5. **Ad serving & delivery confirmation**
   - Delivery service notifies publisher integration with creative payload and tracking beacons.
   - Confirmation events feed back delivery logs, conversion signals, and anomalies to reporting pipeline.

6. **Optimization & analytics**
   - Streaming ETL aggregates spend and performance into the insights warehouse.
   - Optimization jobs adjust bid modifiers, recommend budget reallocations, and surface supply gaps to sales teams.

## Platform Architecture (Conceptual)

| Layer | Responsibilities | Example Components |
| --- | --- | --- |
| Experience | Interfaces for publishers and advertisers | GridBid Admin UI, Advertiser Console, Publisher Portal |
| Platform Services | Business logic and API endpoints | Identity & access, Campaign service, Inventory service, Billing service |
| Bidding Runtime | Low-latency decisioning | Bid router, Eligibility filter, Pricing optimizer, Auction coordinator |
| Data & ML | Storage, analytics, optimizations | Event collectors, Feature store, Model training pipelines, Reporting warehouse |
| Infrastructure | Shared foundations | Message bus (Kafka), Service mesh, Observability stack, CI/CD pipelines |

## Data Model Highlights
- **InventoryItem:** Describes a slot with attributes (publisher, channel, schedule, min bid, capacity).
- **Campaign:** Tracks budget, objectives, targeting predicates, active creatives, and status lifecycle.
- **BidRequest/BidResponse:** Real-time payloads containing slot context, pricing, creative selection, and win notification.
- **Event Streams:** Impression, click, conversion, anomaly, and pacing events feeding downstream analytics.

## APIs & Integration Surfaces
- REST/GraphQL APIs for advertiser and publisher management.
- Real-time bidding protocol (JSON over HTTP/2 or gRPC) with strict latency SLAs.
- Webhooks for delivery confirmations and reporting exports.
- Admin tooling for policy management, inventory approvals, and escalation workflows.

## Operational Considerations
- **Latency:** End-to-end bid decision must complete under 120 ms to honor real-time inventory.
- **Scalability:** Horizontal autoscaling across bidding pods; workload isolation by publisher tier.
- **Compliance:** Audit logging for financial transactions, GDPR/CCPA data handling, and creative policy enforcement.
- **Reliability:** Multi-region failover, circuit breakers for partner endpoints, synthetic monitoring of auctions.

## Roadmap Snapshot
- MVP: Manual publisher onboarding, fixed CPM bidding, daily performance reports.
- Phase 2: Dynamic pricing engine, automated creative reviews, near-real-time dashboards.
- Phase 3: Marketplace liquidity tools (deal catalogs, preferred deals), experimentation framework, ML-driven pacing optimization.

## Repository Status
This repository does not yet ship production code. As the platform components are implemented, this README should evolve with service-level docs, architectural decision records, local development guides, and deployment runbooks.
