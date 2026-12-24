# ShopEx360

Run your ShopEx360 online store from a conversation with Claude. The plugin connects Claude to your store and teaches it how to do the everyday work: fill the catalog, keep stock in order, process orders, change the storefront, prepare the site for search and read the sales figures.

## What you can ask

- "Create a store for my ceramics workshop"
- "Add the products from this spreadsheet and put them in categories"
- "Set the stock from this list for the main warehouse"
- "What came in today and what is still not shipped?"
- "Change the banner on the home page and show me a preview"
- "Check the whole site for SEO and fix what you can"
- "Make a promo code for 10% until Sunday"
- "Plan posts for next week"

Claude replies in your language.

## Connect

1. Add the plugin. On claude.ai: **Customize → Plugins → Add → Add marketplace**, enter `crazypmua/shopex360-claude-plugin` and add ShopEx360. In Claude Code: `/plugin install shopex360 --marketplace crazypmua/shopex360-claude-plugin`.
2. Open its **Connectors** tab, add ShopEx360 and sign in to your ShopEx360 account.
3. Choose the stores Claude may work with, reading only or reading and changing, and whether it may see customer data.

You need a ShopEx360 account. What Claude can do follows your role in the store and your plan. Creating stores is for the owner or an administrator of the business.

## What stays under your control

- Design changes go to a draft. Buyers see them after you agree to publish.
- Cancelling orders, deleting products, mass price changes, shipping labels and publishing the design each ask for your confirmation first.
- API keys of payment and delivery services are entered only in the ShopEx360 workspace, never in the chat.

## Data

The plugin contains text instructions only: no scripts, hooks or programs. Requests go to your ShopEx360 account through `mcp.shopex360.com` over an encrypted connection with OAuth sign-in. Depending on the request they carry product, order, stock, design and content data. Customer names, phones and addresses are returned only if you allowed customer data when connecting. The plugin itself stores nothing. Every call is written to the action log in your workspace, under **Settings → MCP server**, where you can also disconnect Claude at any time.

Privacy policy: https://shopex360.com/privacy/
Terms: https://shopex360.com/terms/
Support: https://shopex360.com/en/support.html
