---
name: stock
description: "Check and update stock in ShopEx360 warehouses. Use for stocktaking, goods received, low or zero stock, or a stock list from a supplier. Залишки, склад, інвентаризація, прихід товару."
---

# Stock

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. `list_warehouses` shows the warehouses the store sells from and the default one. With `mode=store` the store keeps its own stock without warehouses.
2. Decide what the numbers mean before writing:
   - a count of what is on the shelf: `mode=set`;
   - goods received or written off: `mode=add`, negative to subtract.
   If the message does not make this clear, ask. Confusing the two corrupts stock.
3. One product: `set_stock` with `quantity` or `delta`. A list: `update_stock` with rows of `sku`, `quantity`, `warehouse`, up to 500 per call.
4. Stock of a product with variants is kept per variant: use the variant SKU. Weighed goods are in kg.
5. For a long list show how columns map, the unknown SKUs and unusual jumps before writing.
6. Give every separate receipt its own `operation_id`. After a timeout repeat the call with the same one, so that goods are not added twice.
7. Stock belongs to the warehouse, so stores of one business that share it all see the change. Say so when it matters.

For "what is running out", read stock with `search_products` and `get_product` and take sales from `store_stats`. Say how many products you checked if it was not all of them. Finish with rows changed, rows rejected and why.
