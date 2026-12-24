---
name: orders
description: "Process orders and customers in a ShopEx360 store. Use when the user asks about new or unshipped orders, a particular order or buyer, a Nova Poshta shipping label, a return, or a task for a manager. Замовлення, клієнти, ТТН, повернення, задачі."
---

# Orders and customers

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. Find the order with `list_orders` (filter by `state`, page with `cursor`) or `get_order`. For "today" check the dates and keep paging until older orders appear.
2. There are two kinds of status. `set_order_stage` moves an order along the store's own CRM stages from `list_order_stages`; the buyer gets no letter from the stage itself, but automations of that stage may run. `change_order_status` changes what the buyer sees and sends them a letter. If "mark as shipped" could mean either, explain the difference in one line and ask.
3. Shipping label: `get_ttn` shows an existing label or prepared data, `search_np_warehouses` finds the branch, `create_ttn` makes the label. Before creating it, read back the recipient, branch, weight, declared value, who pays and cash on delivery.
4. Returns: `list_returns` shows what can still be returned, `open_return` opens one that is agreed. Receiving the goods and refunding money are done in the workspace.
5. Team: `assign_order` with a person from `list_managers`; `add_task`, `list_tasks`, `update_task` for reminders; `add_note` for comments buyers do not see.
6. Buyers: `search_customers`, `get_customer`, `update_customer`. These need the customer data permission. Without it names and phones are hidden: explain how to allow it when reconnecting, and do not guess. Show only the contacts the task needs.

Never change an order the user did not name or clearly describe. For several orders list the numbers and the action first, then act.
