---
name: store-setup
description: "Create a ShopEx360 online store and make it ready to sell. Use when the user wants to open or launch a store, set up contacts, delivery, payment or pickup, or asks what is left before launch. Створити або запустити інтернет-магазин, налаштувати доставку й оплату."
---

# Store setup

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. Check `list_stores`: `businesses` and `creatable_company_ids` show where a store can be created. With no eligible business, the user registers one at https://shopex360.com first.
2. Ask in one message for what is missing: name, address in Latin letters, what they sell, language (uk or en), currency (UAH, USD or EUR), country. Suggest an address from the name. Create it with `create_store`.
3. Collect facts for `update_store_profile`: city, phone, email, messengers, hours, delivery, payment, returns, warranty. Trust pages, the FAQ and structured data are built from them, so skip what the user did not say.
4. Delivery and payment: `list_integrations` shows what is installed and what is missing. `switch_integration` turns methods on, `configure_integration` changes ordinary settings, `add_pickup_point` adds a pickup address. API keys and tokens are entered only in the workspace: never ask for them in the chat, and if the user pastes one, do not use it and advise replacing it.
5. Continue with products (skill `catalog`) and the look of the site (skill `store-design`).

## Ready to sell

Check with the tools and answer with a short list of done and missing: at least one active product with a price, photo and stock; a delivery method and a payment method switched on; contacts and returns filled in; the design published. End with the one next step that matters most.
