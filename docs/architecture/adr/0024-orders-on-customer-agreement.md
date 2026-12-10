# ADR-0024: Orders on a Customer Agreement — Billing Mode on the Order, an Agreement Between Two Companies, Invoicing Stays With the Collector

- **Status:** Proposed
- **Date:** 2026-12-09
- **Deciders:** Siarhei (CTO)
- **Related:** ADR-0007 (multi-tenancy), ADR-0008 (audit trail), ADR-0010 (Vipps; manual invoice rejected for SMB), ADR-0016 (project ownership), ADR-0021 (market model, party identifiers), ADR-0022 (compliance documents), ADR-0023 (market selection), ADR-0025 (channels and white label)

## Context

Every order today is a sale at the moment of ordering. The price shown comes from the Product service's
indicative price list plus a flat collection fee added by Ordering; in Norway the customer pays through Vipps
(ADR-0010). ADR-0010 rejected manual invoicing for the small-customer segment and wrote: *"Rejected for SMB
segment; may revisit for large-account builders."*

Enterprise customers do not order that way. They buy under an agreement with their collector, the collector
invoices them later, and the order carries no price at the moment it is placed. The stakeholder analyses in this
repository describe the same practice on the operator side:

- *"Online bag collection: choose bag, fraction and collection day; fixed price per bag; invoice after
  collection"* (`docs/stakeholders/partners/hente-no/analysis/2026-10-21_positioning.md`, line 17).
- *"Tailored agreements, named contact, invoicing arrangement, collection priority and free initial site
  assessment"* (`docs/stakeholders/partners/easyavfall-no/analysis/2026-10-21_positioning.md`, line 22).
- *"It retains the customer relationship and customer invoicing; the subcontractor invoices the operator."*
  (`docs/stakeholders/partners/medarbeiderne/analysis/2026-11-02_account-assessment.md`, line 32).

What the code can and cannot do today (checked on `main`, 2026-12-09):

- `OrderItem.Price` and `OrderItem.TotalPrice` are already nullable, so an order without a price can exist.
  Nothing records **how** an order is billed or **under which terms**.
- `Order.CompanyId` already carries two meanings: it is stamped from the project at creation (the builder's
  company, ADR-0016; `OrderService.cs`) and overwritten with the collector's company when the order is accepted
  (`OrderRepository.SetStatusAsync`). An agreement links two companies, so it cannot reuse that one field.
- The marketplace (Matching) offers an order to collectors through the marketplace. Nothing yet says which
  collector company an order is meant for, so an order under an agreement has no way to go to one collector only.
- The Customer app lets a visitor order without signing in, and a project is found through a QR code (ADR-0016).
  Nothing yet says which people may order for a company. That is harmless for a prepaid order and not for one
  billed to a company.
- Collector-specific prices are needed by this ADR (an agreed price list) and by ADR-0025 (a collector's own
  prices). They are one mechanism here, not two.
- WASTR has no invoicing, credit or payment-terms features, and this ADR does not add any.

## Decision

1. **Billing mode on the order, separate from its status.** `Order.BillingMode` is `Prepaid` (what happens
   today: Vipps in Norway, nothing in the app in Brazil) or `OnAccount`. The order lifecycle
   (Pending → Accepted → InProgress → Completed) does not change. A `BillingStatus` tracks the money side only:
   `Prepaid`: AwaitingPayment → Paid (→ Refunded); `OnAccount`: ToBeInvoiced → Exported.
2. **An `Agreement` between two companies.** Owned by the collector company, with a customer company named by
   a party identifier (`NO_ORGNR`, `BR_CNPJ`; ADR-0021), the markets it covers, optionally the fractions or
   products it allows, its validity period, a status (Draft, Active, Suspended, Ended), and whether each order
   must carry a customer reference (purchase-order or cost-centre number). It may point to an agreed price list;
   without one, an order carries no price.
3. **Explicit company fields on the order, one meaning each, replacing `CompanyId`:**
   - `CustomerCompanyId`: the company that ordered, when we know it: the project's optional customer company
     (ADR-0016, amended). Set at creation, never changed. Empty for an order without a known customer company.
   - `CollectorCompanyId`: the collector company that carries out the order. Set at creation when the order is
     directed (decision 5), otherwise when a collector accepts it from the marketplace; not changed afterwards.
   - `CollectorUserId`: the collector user who accepted the order (renamed from `CollectorId`, which read like a
     company).
   - The other people on an order and a route are named the same way: `Order.CustomerUser` (from `Customer`),
     `Order.DriverUserId` (from `DriverId`). A route has `CollectorUserId` (from `CollectorId`, its partition key),
     `CollectorCompanyId` (from `CompanyId`) and `DriverUserId`. Every name says whether it is a user or a company.
   - `IsDirected`: true when the order was created for one collector, also after it is accepted. This is what keeps a
     directed order apart from a marketplace order that has been accepted, since both then have a collector company.
   - `AgreementId`: the agreement the order is billed on (decision 4).
   - `CompanyId` is **removed**. It carried two meanings (the project's company until accepted, then the accepting
     collector company), and every reader now asks for the one it means: the project report and receipts use
     `CollectorCompanyId` (the collector company owns the project), compliance documents use `CollectorCompanyId`,
     and a company's queue holds the orders where it is either collector or customer. There was no production data
     to migrate.
   - A **project** has the same two fields: a required `CollectorCompanyId` (the collector that serves the site and
     hands out its QR code; the Cosmos partition key) and an optional `CustomerCompanyId`. Every order from a
     project is directed to the project's collector, whatever collector link the request carries, and is priced
     from that collector's list.
4. **Who may order on account, and which agreement applies.**
   - *Who.* An order is billed on account only when it is placed by a signed-in user linked to the customer
     company. A guest who reaches a project through a QR code can place a prepaid order only. A customer
     reference is a reference for the invoice, not an authorisation.
   - *Lookup.* A project (ADR-0016) names the builder company when it is known. Ordering looks for Active agreements
     between that company and any collector that cover the order's market (ADR-0023) and every fraction on the order.
   - *One match:* it is used and shown ("Billed on your agreement with <collector>"). *Several matches:* the
     customer chooses; one company holding agreements with different collectors for different fractions is the
     normal case, not an exception. An order belongs to one agreement; lines it does not cover go in a separate
     order. *No match:* the order is prepaid and follows the routing rule below.
   - The client only shows the result. Ordering decides and rejects an order that claims an agreement it does not
     qualify for.
5. **One routing rule.** `Order.IsDirected` decides who receives the order. A *directed* order is created with its
   `CollectorCompanyId`: it is not offered in the marketplace and appears in that company's queue, where the company
   accepts or reassigns it, and only that company may accept it. Any other order goes to the marketplace as today,
   and gets its `CollectorCompanyId` when a collector accepts it. Anything that fixes a collector at creation sets
   `CollectorCompanyId` and `IsDirected` and nothing else decides: an agreement (this ADR), a collector link or a
   white-label channel (ADR-0025). An order on account is always directed, because credit needs a known
   counterparty; a directed order can be prepaid.
6. **One price rule.** Ordering prices each line from the first list that has a price for it, and the client never
   sends a price (the server-side rule of ADR-0023): (1) the agreement's price list, (2) the directed collector's
   own price list for the market (`ProductPrice.CollectorId`; ADR-0025 uses the same list), (3) the indicative
   price. An order on account whose agreement has no price list is not priced: the lines carry quantity only and
   the collector sets the price when invoicing. The actual weights and the receiving facility come from the
   execution evidence, as they do now.
7. **Invoicing stays with the collector.** WASTR provides a **billing basis** per agreement and period: the
   completed orders, items, quantities, weights, receiving facility, customer reference and any agreed price, as a
   CSV file and an API, for the collector's own accounting system. WASTR does not issue invoices, hold credit
   risk, or calculate tax. This matches the practice quoted above, where the operator invoices the customer.
8. **Audit.** Agreement changes and billing-status changes are recorded with user ids, never names (ADR-0008).

## Alternatives Considered

1. **WASTR invoices on the collector's behalf.** Rejected: it makes WASTR a billing system with credit risk and
   per-market tax rules (the 30-day cash cycle named in ADR-0010), which is the opposite of the neutral platform.
2. **Treat these orders as ordinary orders with a price of zero.** Rejected: reports would mix them with paid
   orders, and nothing would link the order to its terms.
3. **A separate B2B order type.** Rejected: the lifecycle, the Collector and Driver flows and the compliance
   documents (ADR-0022) are identical; only the money side differs, so only the money side gets its own fields.
4. **Use the Project as the agreement.** Rejected as the whole answer: a project is a site (ADR-0016); an
   agreement is a standing relationship between two companies and can cover several projects and markets.
   The project stays the way an order finds its customer company.
5. **Reuse `Order.CompanyId` for both companies.** Rejected: it already means two things, and an agreement needs
   both at the same time.
6. **Identify the customer by the QR code and a free-text customer reference.** Rejected: anyone at the site could
   create a debt for the builder company.
7. **Let the agreement and ADR-0025's channel each own routing and prices.** Rejected: it gives two sources of
   routing and prices with no rule for which wins.

## Consequences

### Positive
- Enterprise customers can order without paying at order time, and the collector sees the order only in its own
  queue.
- The collector keeps the customer relationship and the invoice, which is what the operators describe.
- The company fields become unambiguous for the orders that use them.

### Negative
- A new entity, new order fields and a new export to build and secure; agreement data is company-scoped (ADR-0007)
  and a missing `companyId` predicate is a data leak.
- Orders without a price need every report and screen that sums money to handle null (to be checked screen by
  screen; the Customer, Collector and Driver apps show prices today).
- Until an accounting integration exists, the collector imports the billing basis by hand.
- On-account ordering needs a signed-in customer user linked to the company. Guest ordering stays prepaid, so a
  builder with an agreement must have users set up before the first on-account order.
- A customer with agreements at several collectors sees a choice at order time, which adds a step.

### Not decided here
- Credit notes, price disputes and corrections after the basis is exported.
- Price-list versioning and who edits an agreed price list.
- VAT and invoice formats per market (for example Brazil's electronic invoice); this ADR assumes the collector
  handles them in its own system.
- Which accounting systems to integrate first.
- How a customer company links its users, and who administers that list.
- Two Active agreements for the same company, market and fraction: for now the customer chooses; a precedence
  rule can follow if collectors object.

## Revisit Trigger

- A collector asks WASTR to issue the invoice itself.
- Orders under agreements are the majority of a collector's volume and the manual import becomes the bottleneck.
- Customers complain about choosing between agreements at order time.

## Definition of Done

- [ ] Confirmed (Status set to Accepted).
- [x] `[DECISION]` issue filed and linked in the index (#131).
- [ ] Phase 2 of the delivery plan scoped as a SPEC: agreement entity and admin UI, order fields, routing,
      billing basis export.
- [ ] At least one collector interview recorded as a `[SIGNAL]` that asks for orders on agreement (the quotes above
      are from competitor and partner analyses, not from a collector asking WASTR for this).
