# Shipping math

Every number comes from a DSers quote in this conversation, or from the user. Name the variant, the country, and the shipping method next to each cost, and keep one currency.

## Landed cost

- Landed cost per order = the variant's supplier price + the chosen method's shipping to that country + duties and import fees the seller pays per parcel, when known.
- A quote is for one unit unless a quantity was sent. For orders of two or more units, quote that quantity: shipping often does not double, so the landed cost per unit falls.

## Zones and the rate to charge

- A shipping zone is a group of countries that share one rate. Put countries whose chosen shipping costs are within about 15% of each other into one zone; give a country that costs much more its own zone.
- Rate to charge in a zone = the highest chosen shipping cost among its countries, rounded up to the store's usual price ending. Charging the highest means no country in the zone costs more to ship than the buyer pays.
- Charging less than the cost: the difference has to come out of the price. Price increase = (shipping cost − rate charged) ÷ (1 − payment fee rate).

## Free shipping

- Price that covers free shipping = the price before + shipping cost ÷ (1 − payment fee rate). If the store already charged a shipping rate, add that rate to the price instead: revenue per order stays the same.
- The payment provider's fixed fee per order does not change when shipping moves into the price; only its percentage does.
- Free shipping to every zone means the price must cover the most expensive country. When one zone costs far more than the rest, charge shipping in that zone, or leave that country out.
- Use the seller's own payment fee rate. If they do not give one, show the example rate below and label it as assumed.

## Free over a threshold

- Below the threshold the buyer pays the zone's rate; at or above it shipping is free.
- Set the threshold where the profit on an order of that value still covers the shipping of that order. When the store's average order value is known, set it above that, so free shipping makes buyers add to their order.
- Quote the number of units an order at the threshold usually has, so the shipping cost used is the real one.

## Delivery time to promise

- Delivery time = the seller's processing time (from the buyer's order until the supplier order is placed) + the quoted days of the chosen method.
- State it as a range ending at processing time plus the maximum quoted days. Never promise the minimum.
- Use the same range on the product page, at checkout, and in the shipping policy, for each zone.
- Quoted days are the supplier's estimate and can slip, especially around holidays. A test order to the main country shows the real time.

## Worked example

Payment rate assumed at 2.9% + $0.30, to be replaced by the user's own. Variant supplier price $6.40; product sold at $24.99 with no shipping charged; seller places supplier orders within 2 days. Cheapest tracked quotes:

| Country | Method | Shipping | Days | Landed cost |
|---|---|---|---|---|
| United States | Method A | $2.10 | 7–12 | $8.50 |
| United Kingdom | Method A | $3.40 | 8–14 | $9.80 |
| Canada | Method B | $5.90 | 10–18 | $12.30 |
| Australia | Method B | $6.20 | 10–20 | $12.60 |

- Zones: United States alone at $2.99; United Kingdom alone at $3.99, since $3.40 is more than 15% above $2.10; Canada and Australia together at $6.99, since $5.90 and $6.20 are within 15%, and the rate follows the higher, $6.20.
- Free shipping to the United States only: price = $24.99 + $2.10 ÷ 0.971 = $24.99 + $2.16 = $27.15, so $27.99 with the store's price ending. Free shipping to Australia as well would need $24.99 + $6.20 ÷ 0.971 = $31.38, so charging $6.99 there keeps the price lower for everyone else.
- Delivery time to show: United States 9–14 days, United Kingdom 10–16 days, Canada and Australia 12–22 days.
