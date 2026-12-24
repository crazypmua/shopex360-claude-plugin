---
name: store-report
description: "Summarise how a ShopEx360 store is doing. Use for sales results, a morning overview, a comparison of periods, best sellers, manager speed, or what needs attention today. Звіт про продажі, підсумки дня, що сьогодні в магазині."
---

# Store report

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Today

Collect in parallel, then answer in a few lines:
- `crm_report` with `report=sales` for today and yesterday;
- `list_orders` with `state=new`: how many wait and how old the oldest is;
- `list_tasks`: overdue and due today, if customer data is allowed;
- `list_reviews` with `status=pending`.

Start with what needs action, then the figures. Leave out sections with nothing in them.

## A period

1. `crm_report` with `report=sales` gives revenue without cancellations and returns, average order, channels, managers, best sellers, margin and traffic sources. `report=speed` shows how fast orders are taken and shipped. `store_stats` covers the last N days.
2. Compare equal periods. Today is not over, so do not call it a fall against a full day.
3. Keep currencies apart. Never add them up or convert at a rate of your own.
4. With few orders give counts, not percentages.
5. Separate what the data shows from what you suppose. If a metric such as conversion or profit is not in the report, say that it is not there.

End with one to three actions tied to the figures, and offer to do those the tools allow.
