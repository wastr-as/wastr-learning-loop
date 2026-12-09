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
- The marketplace (Matching) offers an order to collectors through the marketplace. An order under an agreement
  must go to one collector only.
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
3. **Explicit company fields on the order**, added next to the existing `CompanyId` without changing it:
   `CustomerCompanyId`, `CollectorCompanyId`, `AgreementId`. `CompanyId` stays for the queries that use it and is
   retired in a later, separate change.
4. **How an order finds its agreement.** A project (ADR-0016) names the builder company; the Ordering service
   looks for an Active agreement between that company and a collector that covers the order's market (ADR-0023).
   The Customer app is told the result ("Billed on your agreement with <collector>"), asks for the customer
   reference when the agreement requires one, and skips payment. The client only shows the result; Ordering
   decides, and rejects an order that claims an agreement it does not qualify for.
5. **Routing.** An order under an agreement is created with `CollectorCompanyId` set and is **not** offered in
   the marketplace. It appears in that company's queue, where the company accepts or reassigns it.
6. **Pricing.** With an agreed price list, Ordering prices the lines from it (the same server-side rule as
   ADR-0023). Without one, the lines carry quantity only and the collector sets the price when invoicing; the
   actual weights and the receiving facility come from the execution evidence, as they do now.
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

### Not decided here
- Credit notes, price disputes and corrections after the basis is exported.
- Price-list versioning and who edits an agreed price list.
- VAT and invoice formats per market (for example Brazil's electronic invoice); this ADR assumes the collector
  handles them in its own system.
- Which accounting systems to integrate first.
- Whether a customer user can belong to several agreements.

## Revisit Trigger

- A collector asks WASTR to issue the invoice itself.
- Orders under agreements are the majority of a collector's volume and the manual import becomes the bottleneck.
- Two agreements for the same customer company and market need a precedence rule.

## Definition of Done

- [ ] Confirmed (Status set to Accepted).
- [ ] `[DECISION]` issue filed and linked in the index.
- [ ] Phase 2 of the delivery plan scoped as a SPEC: agreement entity and admin UI, order fields, routing,
      billing basis export.
- [ ] At least one collector interview recorded as a `[SIGNAL]` that asks for orders on agreement (the quotes above
      are from competitor and partner analyses, not from a collector asking WASTR for this).
