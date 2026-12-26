---
name: orders
description: "Process orders and customers in a ShopEx360 store. Use when the user asks about new or unshipped orders, a particular order or buyer, or a task for a manager. Замовлення, клієнти, задачі."
---

# Orders and customers

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools it lists for that store. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the user's role, plan or the access chosen when connecting does not include them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. Find the order with `list_orders` (filter by `state`, page with `cursor`) or `get_order`. For "today" check the dates and keep paging until older orders appear.
2. Read the stage of an order with the names from `list_order_stages`. This connection does not change order statuses, make shipping labels or open returns: say so, name the orders, and point to Orders in the ShopEx360 workspace.
3. Tasks: `add_task`, `list_tasks`, `update_task` for reminders, with a person from `list_managers`.
4. Buyers: `search_customers`, `get_customer`, `update_customer` for notes and tags. These work only if the user allowed customer data. Without it names and phones are hidden: explain how to allow it when reconnecting, and do not guess. Show only the contacts the task needs.

For "what is not shipped" list the order numbers, how long each has waited and what it needs next, then offer to add tasks for the managers.
