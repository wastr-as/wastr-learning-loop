# ADR-0025: Sales Channels — One Platform, a Marketplace Channel and White-Label Channels per Collector

- **Status:** Proposed
- **Date:** 2026-12-09
- **Deciders:** Siarhei (CTO), Denis (CEO)
- **Related:** ADR-0004 (test and prod environments), ADR-0007 (multi-tenancy), ADR-0016 (project ownership, Builder app), ADR-0021 (market model), ADR-0023 (market selection), ADR-0024 (agreements and billing)

## Context

WASTR was planned as a SaaS platform in each market: one for Norway, one for Brazil, with WASTR as the place where
customers find a collector. Recent conversations with collectors suggest some of them would rather use WASTR as
their own ordering system, under their own name, with their own customers and prices.

What the repository holds on this, and what it does not:

- WASTR's own pilot pitch offers it: *"Teknologipartner, ikke renovatør. WASTR kan være underleverandør eller
  utviklingspartner. I operatørens egen salgskanal (whitelabel) beholder operatøren kunderelasjonen og prisingen."*
  (`docs/stakeholders/partners/reg/materials/2026-10-16_pilot-pitch.html`, line 60). That is WASTR offering white
  label, not a collector asking for it.
- The builder-app sketch lists *"White-labelling the QR poster — graphics task, not architectural"*
  (`docs/architecture/sketches/builder-app.md`, line 99), which covers a poster, not an ordering channel.
- inference: the founders' recent collector interviews are the evidence that demand is moving towards white
  label. They are not filed as `[SIGNAL]` issues yet, so the demand is stated by the deciders, not recorded.

What the code does today (checked on `main`, 2026-12-09):

- The Customer app is one build with the WASTR logo and colours fixed in the code. Its settings (API URLs,
  Azure AD ids) are injected when the container starts (`config.js`), the same for every visitor.
- Orders go to the marketplace: Matching offers new orders to collectors through it. Nothing yet says which
  collector company an order is meant for.
- Tenant isolation for **staff** of collector companies is by `CompanyId` and Azure AD groups (ADR-0007). There is
  no concept of who the **customer** is buying from.
- `ProductPrice.CollectorId` exists and is nullable (null means the indicative price), but nothing sets it, and
  the unique index on prices does not include it.

## Decision

1. **Separate three things that were one.** *Market* is the set of rules and data for a country or region
   (ADR-0021, ADR-0023). *Channel* is who sells to the customer and under which name. *Company* is the tenant
   that owns data (ADR-0007). A market has many channels; a company owns zero or more channels.
2. **A `Channel` record** with: an id, a type (`Marketplace` or `WhiteLabel`), the owner company, the markets it
   serves, its domains, and branding (display name, logo, colours, support contact, links to its terms and
   privacy text). A white-label channel also has its price policy (the owner's own prices, using
   `ProductPrice.CollectorId` and a changed unique index), its payment methods per market, and its routing rule.
3. **WASTR's own shops are the first channels.** Norway and Brazil become the `Marketplace` channel of each
   market, so the existing behaviour is one channel among others and nothing is built twice.
4. **One Customer app for every channel.** The app works out its channel from the host name (for example
   `bestill.operator.example` or `operator.wastras.com`) or from the QR code (`?channel=`), then loads the
   channel's branding, markets and payment methods from the API (`GET /api/channel/current`). No deployment
   per operator: the release workflow and the tests stay as they are.
5. **Routing by channel.** An order records its `ChannelId`. A `WhiteLabel` order goes only to the owner company
   and is never offered in the marketplace; a `Marketplace` order behaves as today. With ADR-0024, an order
   under an agreement is a white-label or marketplace order with a billing mode; the two ADRs are independent.
6. **Prices and customers belong to the channel's owner.** In a white-label channel the owner sets the prices and
   keeps the customer relationship, as in the pilot pitch quoted above.
7. **Domains in two steps.** First a subdomain of WASTR's domain per operator (no certificate or DNS work for the
   operator); then custom domains where an operator wants its own, each needing a hostname binding and
   certificate in Terraform.
8. **Roles for personal data** differ by channel: in a white-label channel the owner is the data controller and
   WASTR a processor, so a data processing agreement is needed; in the marketplace channel WASTR's own terms
   apply. inference: this needs legal review before the first white-label customer.
9. **What WASTR does not promise.** It does not claim a white-label product exists today; the Customer app shows
   WASTR branding only. Phase 3 of the delivery plan builds it.

## Alternatives Considered

1. **Only the marketplace (status quo).** Valid if collectors keep using only the Collector and Driver apps. It
   leaves out the operators who want their own customer-facing ordering, which is the demand described above.
2. **A separate deployment per operator.** Rejected: every release would fan out to a copy of every service and
   app, and the cost and the secrets multiply per operator.
3. **Branding in the build (one image per operator).** Rejected for the same reason, and it moves a business
   setting into a release.
4. **Make each market a white-label tenant** (a market is just a channel). Rejected: markets carry regulatory
   rules and data (ADR-0021) that no single operator owns; mixing them would repeat the problem ADR-0021 solved.
5. **Operators embed WASTR through the API and build their own front end.** Compatible, and a likely later step
   for the largest operators; it does not replace a ready-made branded app for the rest.

## Consequences

### Positive
- The platform serves both models: collectors who want customers and collectors who bring their own.
- The existing Norway and Brazil shops are not a special case.
- One codebase and one release path.

### Negative
- Every customer-facing text and asset (emails, SMS, PDFs, the Vipps screen) needs to know the channel; some may
  name WASTR today (to be checked per template, for example notifications and the compliance documents).
- Price policy per channel changes the price table's unique index and every query that reads prices.
- Each operator's domain needs a Terraform change; there is no self-service.
- Data protection roles and the terms differ by channel (see decision 8).
- Support load: operators' customers will contact the operator, not WASTR; WASTR still operates the platform.

### Not decided here
- Billing of the operators for the platform (per vehicle, per order, per channel).
- Whether an operator can have more than one channel.
- Branding of the Collector and Driver apps for an operator's own staff.
- Branding limits (WASTR attribution, fonts, custom colours that fail contrast checks).

## Revisit Trigger

- No collector uses a white-label channel for real orders within a quarter of the first one being live
  (proposed; the deciders set the period).
- Two or more operators ask for custom domains in the same month (build self-service domains).
- The data protection review finds that the marketplace and white-label channels cannot share one data model.

## Definition of Done

- [ ] Confirmed (Status set to Accepted).
- [ ] `[DECISION]` issue filed and linked in the index.
- [ ] Collector interviews filed as `[SIGNAL]` issues, so the demand for white label is on record.
- [ ] Phase 3 of the delivery plan scoped as a SPEC: channel record, host-name resolution, branding API, routing,
      price policy.
- [ ] Legal review of the data protection roles per channel.
