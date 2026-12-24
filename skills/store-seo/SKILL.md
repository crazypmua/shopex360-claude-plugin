---
name: store-seo
description: "Check and improve how a ShopEx360 store is found in Google and in AI answers: titles, descriptions, structured data, translations. Use for SEO, GEO, an indexing or site audit, or missing translations. SEO магазину, аудит сайту, метатеги, переклад."
---

# SEO and AI search

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

1. `audit_site` checks every page type in every language and returns scores with problems. `source=content` is store data, `source=template` is theme code.
2. `fix_site_issues` with `dry_run=true` shows the plan. Tell the user what will change, then run it. It fills descriptions from store data and returns questions for the owner.
3. Ask those questions in one message and save the answers with `update_store_profile`. Trust pages, the FAQ and structured data come from it.
4. Titles and descriptions: the home page with `update_seo_settings`, patterns for products and categories with `update_site_seo`, a single product with `update_product`, a category with `update_category`. Edit by hand the pages that matter; let patterns cover the rest.
5. Translations: `get_translation_tasks`, translate, `save_translations`. Use `status=auto`; `reviewed` is only for texts the owner has read.
6. Analytics and search console take only an ID, through `update_site_seo`.
7. Run `audit_site` again and show the scores before and after.

The audit reads the draft and does not measure real speed or positions. Do not promise rankings or dates. Design fixes reach buyers after `publish_design`, which needs the user's agreement.
