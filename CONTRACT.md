# Shop — Pricing consumer target facet

**Status:** focused additive target contract derived from the [approved Shop conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/compositions/shop/compositions-record.md). This covers the Pricing integration only, not complete Shop implementation or the full Shop public contract. Other Shop functions remain governed by the conceptual record.

Shop owns storefront composition, display and enquiry; Product owns catalogue identity, Pricing owns price, tax, promotions and quotes, Checkout/Order own commitment. No direct Pricing storage, price recomputation, shared cross-seller data, or mandatory reverse dependency.

```ts
export type ShopPricingBinding = Pick<import('@nuxt-layers/pricing/contracts').PricingService,'queryPrices'|'calculatePrice'>
```

For each independently resolved seller and currency, use Pricing queryPrices (POST /api/pricing/v1/price-queries) with exact offer, quantity, unit, channel, market, price instant and permitted evidence. Guest use is only the Pricing public query path with server-selected seller scope; no private book, pin, unauthorised buyer claim or confidential price rules. For protected calls calculatePrice requires pricing.prices:calculate and qualified exact context. Map buyer-safe DisplayResult by line ID and currency, preserve complete/partial/unavailable certainty, tax/gross null, mandatory fee breakdown, restrictions, observed time and freshness. Do not sum pricing across currencies or claim an unavailable result as zero. Shop shows indicative/current display only; Checkout owns confirmation and re-verifies firm quote. If stale, absent or unavailable, render clear unknown price and disable affected purchase action; enquiry-only mode remains available where approved. A current price is not availability, entitlement or acceptance. No new Shop or Pricing route, role or state. Test substitutes implement Pricing's same contract and failure semantics. A full Shop contract is still required for independent Shop implementation, but not for Pricing's consumer boundary.
