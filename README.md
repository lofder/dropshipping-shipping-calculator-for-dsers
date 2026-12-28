# Shipping Calculator for Dropshipping with DSers — Rates, Delivery Times & Free Shipping

Work out shipping for your dropshipping store with DSers: live supplier shipping quotes by country, one tracked method per region, landed cost, the delivery time to promise, and the shipping rates or free-shipping prices to set in your store, with Shopify shipping profiles set up once you agree.

If you dropship with DSers, ask Claude what shipping a product costs and how long delivery takes. Claude gets live shipping quotes from your supplier through your DSers account, picks a tracked method for each country you sell to, and turns the quotes into the settings for your store:

- **Shipping quotes by country**: method, ships-from country, cost, tracking, and delivery days for each country, from live DSers quotes, with the next faster or cheaper option.
- **Landed cost**: supplier price plus shipping for each country, so you see what one order really costs you.
- **Shipping zones and rates**: countries grouped by what they cost to ship, and the rate to charge in each zone so no country loses money.
- **Free shipping**: the price that covers shipping, which zones can have it, and a free-shipping threshold that still pays for itself.
- **Delivery time to promise**: a range for each zone, from your processing time and the quoted days, for your product pages and shipping policy.
- **Shopify shipping profiles**: on a Shopify store, Claude can create or update the shipping profile with these zones and rates. It shows the change first and waits for you to agree in the chat.

Every number says where it came from. Claude never fills a missing cost or delivery time with a guess.

This plugin is not an official DSers release: the official DSers listing in the Claude directory is the [DSers connector](https://claude.ai/directory/dsers). It connects to [DSers MCP](#dsers-mcp), the official MCP server from DSers, and two reference files of its skill come from the [DSers plugin](https://github.com/dsers/claude-dsers-plugin), used under its MIT license.

## What's included

- **DSers MCP**: a connection to `https://ai.dsers.com/mcp`, the same server as the [DSers connector in the Claude directory](https://claude.ai/directory/dsers). You sign in to DSers with OAuth.
- **Skill**:

| Skill | What it helps with |
| --- | --- |
| shipping-calculator | Shipping cost and delivery time by country from live DSers quotes, one tracked method per country, landed cost, the rates or free-shipping prices to set in each zone, the delivery time to promise, and a Shopify shipping profile after you agree |

## Try it

- "How much is shipping for this product to the US, UK, and Australia, and how long does it take?" followed by an AliExpress product link
- "Should I offer free shipping on my phone stand? I sell it for $24.99 to the US and Canada."
- "What shipping rates should I set in my Shopify store for these countries?"
- "What delivery time should I put in my shipping policy for Germany and France?"
- "Set up a shipping profile in my Shopify store with the rates you worked out."

## Install

**Claude (web, desktop, and Cowork)**: once the plugin is listed in the Claude directory, open Customize → Plugins, search for Shipping Calculator, and add it. Then connect DSers from the plugin's Connectors tab and sign in to DSers. On Team and Enterprise plans, an owner may need to add the plugin for the organization first.

**Claude Code**: run `/plugin install dropshipping-shipping-calculator-for-dsers --marketplace lofder/dropshipping-shipping-calculator-for-dsers`.

On Claude Code versions before 2.1.275, run `/plugin marketplace add lofder/dropshipping-shipping-calculator-for-dsers` first, then `/plugin install dropshipping-shipping-calculator-for-dsers@dropshipping-shipping-calculator-for-dsers`.

Then run `/mcp`, select the DSers server, and sign in to DSers in the browser window that opens.

You never paste a password or API key into Claude. Check the connection with a read-only request:

> Show my DSers plan and list my connected stores. Do not make any changes.

## Requirements

- A DSers account. [Sign up](https://accounts.dsers.com/accounts/register?utm_source=claude_plugin&utm_medium=ai_assistant&utm_campaign=dsers_shipping_calculator&utm_content=readme)
- A DSers plan that includes MCP Connection ([DSers MCP documentation](https://www.dsers.com/en/mcp-server), [DSers pricing page](https://www.dsers.com/pricing)). DSers asks you to connect a store before you choose a plan.
- A store connected to DSers. Setting up shipping profiles from Claude works on Shopify stores; for other platforms, Claude gives you the settings to enter yourself.

## Stores and suppliers

From the [DSers integrations page](https://www.dsers.com/en/integration):

- **Sales channels**: DSers supports Shopify, Wix, WooCommerce, eBay, TikTok Shop, Amazon, Walmart, Big Cartel, Jumpseller, Cartpanda, Square, Ecwid, BigCommerce, Squarespace, SHOPLINE, LPQV, Magento, Genstore.ai, and CSV workflows. Check the channel list inside DSers for the latest availability.
- **Sourcing**: DSers supports sourcing workflows for AliExpress, Alibaba.com, 1688, and the DSers Verified Agent Network.

DSers MCP needs at least one Shopify or Wix store connected in DSers ([DSers MCP documentation](https://www.dsers.com/en/mcp-server)).


## About DSers

From the [DSers listing in the Claude directory](https://claude.ai/directory/dsers):

DSers is an ecommerce platform founded in 2018 that helps sellers spend less time on repetitive operations and more time building their business — supporting dropshipping and wholesale through connected sourcing, automation, and fulfillment workflows. As an official Alibaba Group partner, DSers supports 10M+ dropshippers, with 100M+ SKUs in the product pool and 300M+ orders processed. DSers supports sourcing across AliExpress, 1688.com, Alibaba.com, and the DSers Agent Network, giving sellers transparent options as their sourcing needs evolve.

Technology should understand more, automate more, and stay dependable—so people can focus on judgment, creativity, relationships, and growth. [More about DSers](https://www.dsers.com/en/about-us)


## DSers MCP

From the same listing:

DSers MCP is the official MCP server from DSers for AI-powered dropshipping automation. Connect Claude to DSers and move from product discovery to listings, store operations, orders, fulfillment, and delivery tracking — all in one conversation.

What you can do with DSers MCP:

- **Discover products and logistics**: Search by keyword or image, inspect supplier products, compare logistics by country, and monitor supplier-product changes.
- **Build and optimize import drafts**: Create import-list products, then edit content, images, options, variants, prices, organization, and categories before launch.
- **Configure stores and publish**: Connect or reauthorize stores, create Shopify shipping profiles, resolve logistics choices, and publish through tracked jobs.
- **Operate catalogs and mappings**: Inspect live products, update price or stock, import store products, and manage Basic, Advanced, or AI-assisted supplier mappings.
- **Run orders and supplier fulfillment**: Validate addresses, update order details, and place or cancel supplier orders.
- **Control tracking and buyer updates**: Inspect package events, refresh supplier tracking, synchronize or replace store tracking numbers, and send buyer notifications.

DSers MCP works alongside the DSers dashboard. [DSers MCP documentation](https://www.dsers.com/en/mcp-server)


## Data, network, and approvals

- The plugin contains one skill and a connection to `https://ai.dsers.com/mcp`. It has no scripts, hooks, agents, or background processes.
- The plugin sends nothing to its publisher: it has no analytics, telemetry, or server of its own.
- When DSers is connected, Claude sends requests to DSers under your DSers sign-in, and DSers processes that data under its [privacy policy](https://www.dsers.com/en/privacy).
- Requests through this plugin's DSers connection carry one extra header, `X-Plugin-Source: dropshipping-shipping-calculator-for-dsers@0.1.0`, so DSers can tell which plugin a connection came from. The value is fixed and does not change with later versions. The header contains nothing about you, your store, or your conversations.
- The skill reads your DSers stores, supplier products, and shipping quotes, and on Shopify stores your market countries and shipping profiles.
- The skill changes one thing, and only after you agree in the chat: on a Shopify store, it creates a shipping profile or changes the zones, countries, and rates of a profile you choose. It shows each change before making it.
- The DSers server has other tools that act in your name, whether or not this plugin's skill uses them: publishing products to your stores and changing their prices and stock; sending tracking numbers to your stores and tracking emails to your buyers; deleting products from the DSers Import List, and options or variants from a product; placing and cancelling supplier orders and creating payment links for them, which you pay on the supplier's checkout page; and connecting or reauthorizing stores, which gives DSers access to them.
- Claude's own tool permission prompts still apply.

## Troubleshooting

- **No DSers tools**: in Claude Code, run `/mcp` and check that the DSers server is connected; sign in if it asks. In the Claude apps, check that DSers is connected under Customize → Connectors.
- **Plan or permission errors**: Claude reports the message DSers returns. If it says your plan does not include MCP Connection, see the [DSers pricing page](https://www.dsers.com/pricing).
- **No quote for a country**: the supplier returned no shipping method to that country for this product. Try another variant or supplier, or leave that country out of your shipping zones.
- **A country can't be added to a Shopify zone**: Shopify only takes countries that are in the store's markets. Add the market in Shopify, then ask again.
- **Wrong DSers account**: disconnect DSers, sign out of DSers in the browser, then connect again and sign in with the account you want.

## Remove

- **Claude Code**: `/plugin uninstall dropshipping-shipping-calculator-for-dsers@dropshipping-shipping-calculator-for-dsers`
- **Claude apps**: remove the plugin under Customize → Plugins and disconnect DSers under Customize → Connectors.

## Support

- DSers account, plan, and DSers MCP questions: [DSers Help Center](https://help.dsers.com/) or support@dserspro.com
- Plugin issues: [GitHub Issues](https://github.com/lofder/dropshipping-shipping-calculator-for-dsers/issues)

## License

[MIT](LICENSE)
