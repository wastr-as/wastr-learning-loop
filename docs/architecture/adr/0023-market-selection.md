# ADR-0023: Market Selection — Language, Market and Pickup Address Are Three Settings; the Server Checks and Prices the Order

- **Status:** Accepted
- **Date:** 2026-12-09
- **Deciders:** Siarhei (CTO)
- **Related:** ADR-0021 (market model), ADR-0010 (Vipps), ADR-0016 (project ownership), ADR-0024 (agreements and billing), ADR-0025 (channels and white label), SPEC #119, #115

## Context

ADR-0021 decided that the **market of an order comes from its pickup address**. It did not say how a customer
chooses which market's products and prices to see before there is an address. Checked on `main`, 2026-12-09:

- The Customer app derived the market from the **language**: `pt` meant Brazil, `no` meant Norway
  (`LOCALE_TO_COUNTRY` in `src/store/products.js`). Any other language, English included, sent no country and
  the app listed the products of every market together.
- Vipps availability followed the language (`no`), and the Brazilian address fields (CEP, responsible person)
  followed `pt`. A customer who reads English in Brazil got neither.
- The Ordering service computed the collection fee and the market of the address on the server, but took each
  item's **price and product details from the browser**. Nothing compared the products in the basket with the
  market of the address.
- The service area (`Geolocation`, `Data/*.geojson`) covers Norway, Brazil and Lithuania; products exist for
  Norway and Brazil only.

Two needs follow from this. A customer must be able to read the app in one language and shop in another market
(English text, Brazilian products). And the founder, who sits in Lithuania, must see both markets from the same
place, so neither the language nor the physical location can decide the market on its own.

## Decision

1. **Three settings, never derived from each other.**

   | Setting | Decides | Source |
   |---|---|---|
   | Language | Text on screen | The customer's choice; until then the browser's |
   | Market | Products, prices, currency, payment methods, form fields | The rules below |
   | Pickup address | The market the order belongs to (ADR-0021) | Map pin or typed address |

2. **The market is resolved once per visit, in this order:** a link (`?market=BR-RJ`, saved), the customer's
   saved choice, the country of the visitor's IP address, the browser time zone, otherwise the **market
   selector** straight away. The selector is also what the header's market chip opens.
   - An IP or time zone result is a **suggestion**: it is applied, shown in the header, and looked up again on
     the next visit. Only a link or an explicit choice is saved.
   - If the detected country is one nobody sells in (Lithuania), the customer lands on the selector with a note
     saying where we think they are, instead of being given a default.
   - The market is **never** guessed from the language: Portuguese is also Portugal, English is spoken everywhere.
3. **The list of markets is data.** The Product service lists the markets that have active products
   (`GET /api/market`): a country, or a region of one (`BR-RJ`). A market with no products is not offered. A new
   market needs products and a profile (ADR-0021), not an app release. Country names are shown in the customer's
   language by the browser (`Intl.DisplayNames`).
4. **Country-wide and region products.** A request for `BR` returns the products of Brazil that are not limited
   to a region; a request for `BR-RJ` returns those plus the ones limited to Rio de Janeiro. No region-limited
   product exists in the data today.
5. **The address has the final say, and the server enforces it.**
   - The Customer app checks the pin's country and region (from the reverse geocode) against the market. In
     another market it offers to switch (the basket is emptied, after a confirmation); in a country nobody sells
     in it says so. Next is disabled until the address fits. An address the geocoder cannot place goes through.
   - The Ordering service rejects an order whose product is not sold in the pickup address's market (HTTP 422,
     code `market_mismatch`) or does not exist (`unknown_product`). When the address market is unknown, all
     products in the order must belong to one country.
6. **Prices come from the server.** Ordering rebuilds each order line from the Product service's public product
   list: price, name, fraction, unit and image come from the catalogue, and the browser's values are ignored. The
   list is kept for 60 seconds. If the Product service cannot be reached the order is refused with HTTP 503
   (`catalogue_unavailable`) and the customer retries; the order id the app already sends makes the retry safe.
   The service fails closed rather than trusting the browser.
7. **Currency belongs to the market.** Product accepts a price only in the market's currency (NO in NOK, BR in
   BRL); a market with no rule is left open until one is added.
8. **The IP lookup is a small, bounded service.** `GET /api/geolocation/ip-country` returns only a country code.
   It stores and logs no address, caches a result for 10 minutes in memory, allows 30 calls a minute per caller,
   and reads the caller's address from the **last** `X-Forwarded-For` entry (earlier entries are supplied by the
   caller and can be forged). If a CDN is placed in front of App Service, the choice of entry must be revisited.
9. **Market-dependent behaviour keys off the market.** Vipps is offered in the Norwegian market; the CEP and
   responsible-person fields appear in the Brazilian one; the phone dial code and the map's starting city follow
   the market. Channels (ADR-0025) can later narrow this further per sales channel.

## Alternatives Considered

1. **Market from the language (the status quo).** Rejected: it cannot express English text in the Brazilian
   market, and it silently mixed markets for every other language.
2. **Browser geolocation (GPS) to pick the market.** Rejected for this purpose: it needs a permission prompt
   before the customer has seen anything, fails with a VPN or abroad, and the Location step already asks for the
   position when it matters.
3. **Market from the company's home country.** Rejected in ADR-0021 (a company can work in another country).
4. **Always show the selector.** Rejected for now: two markets, and most visitors are in one of them. The
   selector stays one tap away in the header.
5. **One address per market (`/no`, `/br`).** Compatible, and useful for links and QR posters, but not
   needed for the first step; `?market=` covers links. Per-channel domains are handled in ADR-0025.
6. **Keep trusting the browser's prices.** Rejected: anyone can change the price of an order, and the price
   becomes the base for the collection fee and, later, billing (ADR-0024).

## Consequences

### Positive
- English text in the Brazilian market works, and the founder can see both markets from Lithuania.
- A customer cannot place an order for products of one market at an address in another.
- A price change reaches new orders within a minute, and a tampered price is ignored.
- Adding a market is data, not an app release.

### Negative
- **IP location is approximate** (VPN, mobile carriers, travel). It is a suggestion, always visible and
  changeable, but some customers will see the wrong market first.
- **Ordering now depends on the Product service at order time.** The cache and the retry limit the effect; an
  outage of Product stops new orders.
- IP addresses are personal data. The lookup is transient and unstored, but the privacy notice should say that
  the customer app looks up the country of the visitor's IP address (to be confirmed by whoever owns that text;
  this is not legal advice).
- Region markets have no data yet; the first one (a Rio-only product) needs a product created in Admin.
- The market is read from `?market=` but not written back to the URL, so a shared link carries it only if it
  was put there on purpose.

## Revisit Trigger

- The share of customers who change the suggested market is high (measure it first; the selector choice is
  the signal).
- A CDN or Front Door is put in front of the apps or services (the forwarded-address rule).
- The first white-label channel (ADR-0025) is live: its domain then fixes the market list, and this order of
  resolution applies only to the marketplace channel.

## Definition of Done

- [x] Confirmed (Status set to Accepted).
- [x] Phase 1 implemented in review: Product [#5](https://github.com/wastr-as/Wastr.Services.Product/pull/5)
      (`/api/market`, region semantics, currency per market), Geolocation
      [#4](https://github.com/wastr-as/Wastr.Services.Geolocation/pull/4) (`ip-country`), Ordering
      [#11](https://github.com/wastr-as/Wastr.Services.Ordering/pull/11) (market check and server prices),
      Customer [#9](https://github.com/wastr-as/Wastr.Apps.Web.Customer/pull/9) (resolution, selector, address check),
      global-infra [#31](https://github.com/wastr-as/global-infra/pull/31) (`PRODUCT__BASEURL` for Ordering).
- [x] `[DECISION]` issue filed and linked in the index (#130).
- [ ] Privacy notice mentions the IP-country lookup.
