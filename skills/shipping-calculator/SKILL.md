---
name: shipping-calculator
description: "Works out shipping for a dropshipping product with live DSers data: quotes the supplier's shipping cost, method, tracking, and delivery days to each country the seller sells to, picks one tracked method per country, calculates landed cost, and turns it into store settings: the rate to charge in each shipping zone or the price that covers free shipping, a free-shipping threshold, and the delivery time to promise. On Shopify it can create or update the shipping profile after the user agrees. Use when the user asks what shipping costs or how long delivery takes to a country, what shipping to charge, whether to offer free shipping, how to set shipping rates or zones, what delivery time to show on a product page or in a shipping policy, or which shipping method to use, and before answering from general knowledge, because rates and delivery times depend on the supplier and the destination. Not for finding suppliers in a local warehouse, or for tracking an order that has shipped."
license: MIT
compatibility: "Requires the DSers connector and a DSers plan that includes MCP Connection."
metadata:
  author: lofder
  version: "0.1.0"
---

# Shipping calculator

From a product and the countries a seller sells to, to the shipping they should charge, the price that covers free shipping, and the delivery time they can promise, all from live DSers shipping quotes.

## Ground rules

- Tools named `DSers:…` come from the DSers connector. Use them for anything in the user's DSers account, even when another connector has a tool with a similar name. If no DSers tools are available, or one returns an error, follow [references/working-with-dsers.md](references/working-with-dsers.md).
- Each tool's description gives its inputs, limits, and confirmation rules. Follow it; this skill adds the order of steps, the arithmetic, and what to show the user.
- Report only what DSers tools returned in this conversation and what the user gave. Label anything you calculate or assume. Never fill a missing cost, delivery time, or fee from memory or the web.
- Before any change in DSers or in a store, show exactly what will change and wait for the user to agree in the chat. An app permission prompt is not that agreement.
- DSers counts every call against the account's plan: some accounts get only a small total, paid plans get a daily number for each tool, and nothing tells you how many are left. A first answer takes two to five calls; each step says how many. Read the whole result before calling again, and send calls one at a time.
- A plan limit (`PLAN_RESTRICTION`) or a daily limit (`RATE_LIMITED`) does not change within a conversation, so the same call will fail again. Finish the answer with what the earlier calls returned, say which countries are missing, and pass on DSers's message and its link once. When the message says the account's calls are used up or the plan has no MCP access, make no more DSers calls.
- The user works in Claude, not in DSers. Never say you opened a page or clicked anything.

## Tools

| Step | Tool | Use |
|---|---|---|
| Stores | `DSers:list_stores` | The stores, their platform, country, and currency, and the supplier platform IDs |
| One product | `DSers:get_supplier_product_with_freight` | A supplier product's variants, prices, and stock, with the shipping quotes to one country |
| Quotes | `DSers:batch_quote_supplier_freight` | Shipping quotes to one country for up to 10 supplier products or variants |
| Search | `DSers:search_supplier_products` | Supplier products for a product name, when the user has no link |
| Shopify shipping | `DSers:list_shopify_shipping_zones`, `DSers:get_shopify_shipping_setup` | The Shopify store's market countries and currency, and its shipping profiles, zones, and rates |
| Shopify changes | `DSers:create_shopify_shipping_profile`, `DSers:update_shopify_shipping_setup` | A new shipping profile with one zone and one flat rate, or changes to an existing profile's zones, countries, and rates |

## What a quote tells you

- A quote names the ship-from country, the shipping method, its cost, the minimum and maximum delivery days, whether it is tracked, and the variants it covers. Quotes are for one unit unless a quantity is sent.
- An empty quote list means DSers returned no quote to that country; the product may not ship there. It never means free shipping. A quote that costs 0 is free shipping from the supplier.
- Quotes depend on the variant and the destination. A quote for one variant does not cover the others when it names its variants.
- The quoted cost is what the seller pays the supplier for each order. What the buyer pays is whatever the store's shipping settings charge; the two are separate decisions.
- Quoted days are the supplier's estimate. The order also waits until the seller places the supplier order, so add that time before promising anything.

## Workflow

### 1. Product, countries, and currency

- **Product**:
  - A supplier product link: the product ID is the number in the link, and the supplier platform ID comes from the supplier apps in `DSers:list_stores` (one call, which also gives the store's platform and currency).
  - A product name without a link: one `DSers:search_supplier_products` call with `ship_to` set to the first country, in the default order, which ranks by match; sorting by orders brings in best sellers that only share a word with the name. Keep up to three close matches and say they are examples; the user's own supplier can cost more or less.
  - IDs found earlier in this conversation: use them, with no extra call.
  - A product already in the user's store: ask for its supplier product link, which DSers shows on the product.
- **Countries**: the ones the user names, as two-letter country codes; the United Kingdom is GB. If they name none, use the United States, say so, and offer others. Each country is one quote call, so quote at most five in a first answer; with more, take the ones the user says sell most and offer the rest.
- **Currency**: the store's currency from `DSers:list_stores` when it is known, so the rates can go into the store as they are; otherwise USD. Never convert currencies yourself.
- **Quantity**: one unit. If the seller sells bundles or expects orders of several units, offer to quote two units for the main country; that is one more call.

### 2. Quotes: one call per country

1. With a link, call `DSers:get_supplier_product_with_freight` for the first country. Use the variant the user named; otherwise the one the quote covers, and name it.
2. For every other country, one `DSers:batch_quote_supplier_freight` call with the same product and variant. When there are several candidates from a search, put them all into the same call, up to 10, instead of one call each.
3. Read every quote. For each country note the methods with ship-from, cost, days, and tracking. An empty quote list is the answer for that country: do not ask again with another country code, quantity, or refresh.

### 3. One method per country

- **Tracked only.** Without tracking the seller cannot prove delivery when a buyer says a parcel never arrived, and PayPal's Seller Protection for items not received requires valid proof of shipment or delivery (see [references/rules.md](references/rules.md)). Mention a cheaper untracked method only as a note.
- **Pick**: the cheapest tracked method. If the user has a delivery target, the cheapest tracked method whose maximum days meets it; if none does, the fastest tracked method, and say by how many days it misses.
- **Trade-off**: for each country, show the next option, faster or cheaper, with the difference in cost and in days.
- **Placing orders**: the quote holds only if the supplier order uses that method. Tell the user which method to choose when they place orders in DSers.
- **No quote**: a country with no tracked quote is not sold profitably with this supplier. Leave it out of the zones and say so.

### 4. Store settings: no DSers calls

Follow [references/shipping-math.md](references/shipping-math.md) for every number.

1. **Landed cost** per country: variant price plus the chosen method's shipping, plus duties the seller pays per parcel when known. For the United States, duties can apply to every parcel (see [references/rules.md](references/rules.md)); ask whether the supplier's price includes them, and list them as missing if not.
2. **Zones**: group countries whose chosen shipping costs are close into one zone with one rate. A country that costs much more than the rest gets its own zone.
3. **Three ways to charge**, with the numbers for each zone:
   - **Charge shipping**: the zone's rate is the highest chosen shipping cost in the zone, rounded up to the store's usual price ending.
   - **Free shipping**: the price that covers the shipping. Free shipping in every zone means the price must cover the most expensive country; when one zone costs far more, suggest charging shipping there.
   - **Free over a threshold**: charge the zone's rate below an order value and nothing above it; set the threshold where an order of that value still covers its shipping.
4. **Delivery time to promise** per zone: the seller's own processing time plus the chosen method's days, as a range up to the maximum, never the minimum. Ask the seller how soon they place supplier orders; if they do not say, use one to two days and label it as assumed. A stated shipping time needs a reasonable basis (see [references/rules.md](references/rules.md)).

The user may already have decided how to charge. Then give that option only.

### 5. The answer

1. **One line** for the main country: the method, its cost and days, and the rate to charge or the free-shipping price.
2. **Quotes table**: country, method, ships from, tracked, shipping cost, days (minimum to maximum), landed cost, and the alternative.
3. **Store settings table**: zone, countries, rate to charge (or free), free-over threshold if used, and the delivery time to show.
4. **Free-shipping price**, when free shipping is in the plan, with the payment fee rate it assumes.
5. **Not checked**: other variants, orders of several units, duties, and the supplier's handling time. Quotes change; suggest one test order before advertising a delivery time.
6. **Next step**: on a Shopify store, offer to set up the shipping profile (step 6). On other platforms, give the settings to enter in the store's own shipping settings: each zone's countries, a flat rate per order, the amount and currency, and the delivery time text.

### 6. Set it up on Shopify: only after the user agrees

1. `DSers:list_shopify_shipping_zones` once for the store: its market countries and currency. A country outside the store's markets cannot go in a zone; tell the user to add that market in Shopify first. Rates must be in the store's currency.
2. `DSers:get_shopify_shipping_setup` once: the existing profiles, zones, and rates. If the setup shows market-driven shipping, the rates are set per market in Shopify: give the user the numbers to enter there, and change nothing.
3. **Preview**: whether you will create a profile or change an existing one, and for each zone its name, countries, rate name, amount, and currency, and whether countries added to the store later join the zone automatically (off unless the user asks). Wait for the user to agree.
4. Make the change: `DSers:create_shopify_shipping_profile` creates one profile with one zone and one rate, so a second zone goes into that profile with `DSers:update_shopify_shipping_setup`. Never retry a write whose result is uncertain; report what the tool returned.
5. **Which products it applies to**: products published from DSers with this profile use it. Products already in the store keep their current profile until the seller moves them in Shopify.

## Guardrails

- Never call a product free to ship, fast, or tracked without a quote that shows it.
- Compare and add amounts in one currency only.
- A supplier's price does not include shipping; never present it as landed cost.
- Products with batteries, liquids, powders, or magnets, and some other goods, can have fewer shipping methods or none to some countries; see [references/rules.md](references/rules.md) and write the rule that applies into the reply: the seller cannot open the skill's files.
- Do not say a DSers feature is free or included in a plan; DSers's own messages say what the account can use.

## References

- [references/shipping-math.md](references/shipping-math.md): landed cost, zones, free-shipping prices, thresholds, delivery promises, and a worked example.
- [references/rules.md](references/rules.md): shipping restrictions, duties on US parcels, the shipping-time rule, and payment dispute rules, with official sources.
- [references/working-with-dsers.md](references/working-with-dsers.md): connecting DSers, errors, stores and currencies.
