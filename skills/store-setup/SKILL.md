---
name: store-setup
description: "Create a ShopEx360 online store and make it ready to sell. Use when the user wants to open or launch a store, fill it with the first products, or asks what is left before launch. Створити або запустити інтернет-магазин, що лишилося до запуску."
---

# Store setup

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools it lists for that store. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the user's role, plan or the access chosen when connecting does not include them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. Check `list_stores`: `businesses` and `creatable_company_ids` show where a store can be created. With no eligible business, the user registers one on the ShopEx360 website first.
2. Ask in one message for what is missing: name, address in Latin letters, what they sell, language (uk or en), currency (UAH, USD or EUR), country. Suggest an address from the name. Create it with `create_store`.
3. Fill it: products (skill `catalog`), stock (skill `stock`), theme, texts and logo (skill `store-design`).
4. Contacts, delivery, payment, pickup points and returns are set up in the ShopEx360 workspace. Say which of them the store needs. Access details of payment and delivery services are entered only there: never ask for them in the chat, and if the user pastes any, do not use them and advise replacing them.

## Ready to sell

Check with the tools: at least one active product with a price, photo and stock, and the design published. You cannot see delivery, payment, contacts and returns here, so ask the user to check them in the workspace. Answer with a short list of done, missing and to check, and the one next step that matters most.
