---
name: catalog
description: "Add, import and edit products, categories, variants, photos and prices in a ShopEx360 store. Use when the user sends a price list, spreadsheet, product feed or product photos, or asks to change prices or descriptions. Додати товари, імпорт прайсу, категорії, фото, ціни."
---

# Catalog

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. Look before writing: `list_categories` for the tree, `search_products` for existing names and SKUs. SKUs are shared across the stores of one business.
2. Choose the way in:
   - one product: `create_product`; without a category it stays a draft;
   - spreadsheet, CSV or a list in the chat: turn the rows into `products` and send them with `upsert_products`, up to 50 per call. First show how columns map to fields, three sample rows, duplicates and doubtful values, and get a yes;
   - XML feed (Rozetka, Prom, Hotline format): `import_feed` with `preview=true`, show the counts and categories, then go on with `next_offset` until `done` is true.
3. Colour, size and volume are variants of one product: `upsert_variant`, not separate products.
4. Goods sold by weight, length or volume, services, files, licence keys and gift certificates need `set_product_type` or `sale_type`. For weighed goods the price is per 1 kg and stock is in kg (12.5).
5. Photos: `upload_image` takes a direct https link. For files you can reach on disk use `create_upload_link`, for a small file `upload_image_data`. Assign with `set_product_images`; `mode=append` keeps the current photos. If you cannot reach the file itself, ask the user to put it in the media library, then find it with `list_media`.
6. Prices of many products: `bulk_update_prices` for a percentage, `upsert_products` for exact values. State how many products change and show examples.
7. Move products with `move_products`. Before `delete_products` name what will go; products with stock history are archived, not erased.

## Descriptions

Write from the facts in the product card, the user's words and what is visible in the photo. Do not state material, size, composition or certificates that nobody gave you: ask, or leave them out. First what it is and who it suits, then the details. No empty praise.

Finish with the numbers: created, updated, skipped, failed and why, and photos still pending.
