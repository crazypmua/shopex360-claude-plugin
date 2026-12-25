---
name: store-design
description: "Change how a ShopEx360 store looks: theme, texts, banner wording and logo. Use when the user wants to change the wording or the logo, switch the theme, see a preview or publish the draft. Дизайн магазину, тема, тексти, банер, логотип."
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

1. `get_design` gives text ids, sections and `draft_version`. Pass `draft_version` when saving. On `draft_changed` someone edited the draft meanwhile: read it again and apply only your change.
2. Wording: `update_design_texts`. Logo: `set_theme_logo` with an image from `list_media` or `upload_image`.
3. Another theme: show the choice from `list_themes`, agree on one, then `install_theme`.
4. Layout, header, menu, new pages and forms are edited in ShopEx Studio in the workspace. Say so, and offer to prepare the texts for them.

## Show and publish

Give the user the `preview_design` link; it works for 30 minutes. Say what changed and what still needs their facts or photos. You have not seen the page in a browser unless you really opened it, so do not claim how it looks. Call `publish_design` only when the user asks to publish. Mention that it publishes the whole draft, including changes made by others.
