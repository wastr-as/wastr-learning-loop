# ADR-0025: Sales Channels — Entry Points per Collector: a Directed Link First, White Label When a Collector Asks for It

- **Status:** Proposed
- **Date:** 2026-12-09
- **Deciders:** Siarhei (CTO), Denis (CEO)
- **Related:** ADR-0004 (test and prod environments), ADR-0007 (multi-tenancy), ADR-0010 (payment), ADR-0016 (project ownership, Builder app), ADR-0021 (market model), ADR-0023 (market selection), ADR-0024 (agreements, routing rule, price rule)

## Context

WASTR was planned as a SaaS platform in each market: one for Norway, one for Brazil, with WASTR as the place where
customers find a collector. Recent conversations with collectors suggest some of them would rather use WASTR as
their own ordering system, under their own name, with their own customers and prices.

Three questions are easy to run together, and they vary independently:

| Question | Answered by |
|---|---|
| Whose front door is it: brand, domain, texts, who is the data controller? | the **channel** (this ADR) |
| Which collector receives the order? | the **routing rule**, `IsDirected` with `CollectorCompanyId` (ADR-0024, decision 5) |
| Who pays when, at what price? | the **agreement** and the **price rule** (ADR-0024, decisions 1 and 6) |

A collector's own shop for private customers who pay with Vipps is a channel with no agreement. A large builder
with an agreement ordering in the WASTR-branded app is an agreement with no white-label channel. Fixing the
collector is what both have in common; it is not what a white-label channel is.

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
  collector company an order is meant for (ADR-0024 adds the field).
- Tenant isolation for **staff** of collector companies is by `CompanyId` and Azure AD groups (ADR-0007). There is
  no concept of who the **customer** is buying from.
- The User service keeps one customer record per e-mail address across the platform: its unique index is on
  (`Email`, `IsGuest`) (`WastrDbContext.cs`). A customer who orders from two operators would share one record
  between two data controllers.
- `ProductPrice.CollectorId` exists and is nullable (null means the indicative price), but nothing sets it, and
  the unique index on prices does not include it. Ordering now rebuilds prices from the catalogue (ADR-0023), so
  a collector's own prices change that rule.

**Tension with the neutral platform.** WASTR's position is a neutral platform that connects independent
collectors. A directed order never reaches the marketplace, so every directed order is volume that does not feed
it. inference: the licence per vehicle (not a fee per marketplace order) is what keeps white label compatible with
the business model; that has not been checked with the founders' pricing work.

## Decision

1. **Four things, kept apart.** *Market* is the set of rules and data for a country or region (ADR-0021,
   ADR-0023). *Company* is the tenant that owns data (ADR-0007). *Agreement* is the standing terms between a
   collector and a customer company (ADR-0024). *Channel* is the entry point: what the customer sees, and who is
   the data controller. A channel does **not** decide routing or prices; those come from ADR-0024 decisions 5 and
   6, through the collector the channel fixes.
2. **Stage A: a directed link.** A link or QR code carries a collector (`?collector=<slug>`, a slug on the Company
   record). The Customer app passes it to Ordering, which checks that the collector is active in the order's
   market and sets `CollectorCompanyId` and `IsDirected` (ADR-0024, decision 5). There is no branding, no domain and no new
   entity. The customer sees the WASTR app saying which collector it is ordering from. The order is prepaid unless
   an agreement applies. This serves the enterprise case with agreements and a collector's own customers, and
   needs nothing built twice later.
3. **Stage B: a `Channel` record, only when a collector needs its own brand, domain or data role.** Fields: an id,
   a type (`Marketplace` or `WhiteLabel`), the owner company, a default collector (none for `Marketplace`), the
   markets it serves, its domains, branding (display name, logo, colours, support contact, links to its terms and
   privacy text) and its payment methods per market. A `WhiteLabel` channel's default collector sets
   `CollectorCompanyId`, exactly as a link does. Norway and Brazil then become the `Marketplace` channel of each
   market, so the existing behaviour is one channel among others.
4. **One Customer app for every channel.** In stage B the app works out its channel from the host name (for
   example `bestill.operator.example` or `operator.wastras.com`) or from the QR code (`?channel=`), then loads
   the channel's branding, markets and payment methods from the API (`GET /api/channel/current`). No deployment
   per operator: the release workflow and the tests stay as they are. The order records its `ChannelId` for
   reporting and for the branding of messages; the channel plays no part in routing.
5. **Customers and the data controller.** In a white-label channel the owner is the data controller and WASTR a
   processor, so a data processing agreement is needed; in the marketplace channel WASTR's own terms apply. The
   customer record must not be shared between controllers: a user created through a white-label channel belongs
   to that channel, and the same e-mail address in two channels gives two records (the unique index in the User
   service changes accordingly). inference: this needs legal review before the first white-label customer.
6. **Domains in two steps.** First a subdomain of WASTR's domain per operator (no certificate or DNS work for the
   operator); then custom domains where an operator wants its own, each needing a hostname binding and
   certificate in Terraform.
7. **Neutrality guards.** A white-label channel's staff and customers see only that channel's orders and
   customers (ADR-0007), never the marketplace or another collector's data. WASTR reports directed and
   marketplace orders separately from the first day, so the effect on the marketplace is measured.
8. **What WASTR does not promise.** It does not claim a white-label product exists today; the Customer app shows
   WASTR branding only. Stage A builds the link; stage B starts only on the evidence in the Definition of Done.

## Alternatives Considered

1. **Only the marketplace (status quo).** Valid if collectors keep using only the Collector and Driver apps. It
   leaves out the operators who want their own customer-facing ordering, which is the demand described above.
   Stage B is this option until a collector asks for a brand or a domain.
2. **A separate deployment per operator.** Rejected: every release would fan out to a copy of every service and
   app, and the cost and the secrets multiply per operator.
3. **Branding in the build (one image per operator).** Rejected for the same reason, and it moves a business
   setting into a release.
4. **Make each market a white-label tenant** (a market is just a channel). Rejected: markets carry regulatory
   rules and data (ADR-0021) that no single operator owns; mixing them would repeat the problem ADR-0021 solved.
5. **Operators embed WASTR through the API and build their own front end.** Compatible, and a likely later step
   for the largest operators; it does not replace a ready-made branded app for the rest.
6. **Give the channel its own routing and price policy.** Rejected: it would duplicate ADR-0024's routing and agreed
   price list, could contradict it on whether an agreement order reaches the marketplace, and would leave two
   collector-specific price sources with no precedence.

## Consequences

### Positive
- The platform serves both models: collectors who want customers and collectors who bring their own.
- Stage A is small and is used by agreements as well; nothing in it is thrown away if stage B follows.
- Routing and prices are defined once (ADR-0024); a channel adds only presentation and the data role.
- One codebase and one release path.

### Negative
- Every customer-facing text and asset (emails, SMS, PDFs, the Vipps screen) needs to know the channel in stage B;
  some may name WASTR today (to be checked per template, for example notifications and the compliance documents).
- A collector's own prices change the price table's unique index and every query that reads prices, and extend
  Ordering's server-side price rule (ADR-0024, decision 6).
- Separate customer records per channel change the User service's unique index and mean the same person can
  exist several times.
- Each operator's domain needs a Terraform change; there is no self-service.
- Data protection roles and the terms differ by channel (see decision 5).
- Directed orders leave the marketplace; the effect on its volume is a risk to the neutral-platform position.
- Support load: operators' customers will contact the operator, not WASTR; WASTR still operates the platform.

### Not decided here
- Billing of the operators for the platform (per vehicle, per order, per channel).
- Whether an operator can have more than one channel.
- Branding of the Collector and Driver apps for an operator's own staff.
- Branding limits (WASTR attribution, fonts, custom colours that fail contrast checks).
- Who receives the payment for a prepaid directed order (ADR-0010 covers the marketplace case).

## Revisit Trigger

- No collector uses a directed link for real orders within a quarter of it being live (proposed; the deciders set
  the period).
- Directed orders exceed marketplace orders in a market: check what is left of the network effect.
- Two or more operators ask for custom domains in the same month (build self-service domains).
- The data protection review finds that the marketplace and white-label channels cannot share one data model.

## Definition of Done

- [ ] Confirmed (Status set to Accepted).
- [x] `[DECISION]` issue filed and linked in the index (#132).
- [ ] Collector interviews filed as `[SIGNAL]` issues, so the demand is on record. Stage A needs one signal that
      a collector wants its own customers ordering through WASTR; stage B needs one that a collector wants its
      own brand or domain.
- [ ] Stage A scoped as a SPEC together with ADR-0024's routing and price rules.
- [ ] Stage B scoped as a SPEC only after its signal: channel record, host-name resolution, branding API.
- [ ] Legal review of the data protection roles per channel and of the separate customer records.
- [ ] Founders confirm how white label fits the licence model (see the tension in Context).
