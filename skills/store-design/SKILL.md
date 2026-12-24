---
name: store-design
description: "Change how a ShopEx360 store looks: theme, home page, banners, texts, header, menu, logo, pages, landing pages and forms. Use when the user wants to edit or redesign the site or add a page. Дизайн магазину, тема, банер, шапка, меню, сторінка, лендинг."
---

# Store design

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Steps

All changes go to a draft. Buyers see nothing until `publish_design`.

## Small changes

1. `get_design` gives text ids, sections, the header and `draft_version`. Pass `draft_version` when saving. On `draft_changed` someone edited the draft meanwhile: read it again and apply only your change.
2. Use the narrowest tool: `update_design_texts` for wording, `update_section` for one section, `set_block_style` for its look, `add_block` for a ready block from `list_block_templates`, `update_header` for the header and footer, `update_menu` for menu items, `set_theme_logo` for the logo.
3. Replace a whole layout with `update_home_layout` or `update_page_layout` only when the task needs it. Check it with `validate_layout` first.
4. Pages: `create_page`, then `update_page_settings`; `hide=["header","footer"]` makes a landing page. A blog or news section is `create_infosystem` and `add_info_item`. Replace every "[Замініть: …]" placeholder with facts from the user.
5. Forms: `list_forms`, `create_form`, `place_form`.

## A new look

1. Read `get_design_skills` and `get_theme_requirements`.
2. Ask about the business, buyers, and two or three sites the user likes and what exactly they like there. Describe two or three different directions in words and let the user choose.
3. `create_theme` on the Universal base, then `create_design_brief` with `theme` set to the new id. Pass the same `theme` in every design call. The cart, filters, forms and other functions stay; change the look through styles, texts, sections and settings.
4. Run `audit_design_originality` and `validate_theme` and fix the errors.

## Show and publish

Give the user the `preview_design` link; it works for 30 minutes. Say what changed and what still needs their facts or photos. You have not seen the page in a browser unless you really opened it, so do not claim how it looks. Call `publish_design` only when the user asks to publish. Mention that it publishes the whole draft, including changes made by others.
