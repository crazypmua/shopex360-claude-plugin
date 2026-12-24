---
name: store-marketing
description: "Run promotions, promo codes, reviews and social media posts for a ShopEx360 store. Use when the user asks for a sale, discount, promo code, product collection, answers to reviews, a post, Reels or a content plan. Акції, промокоди, відгуки, дописи, контент-план."
---

# Marketing

## Rules for every call

- Start with `list_stores`. Use only the `store_id` it returns and the tools in that store's `allowed_tools`. If the user has several stores and did not name one, ask which.
- If the ShopEx360 tools are missing, ask the user to connect ShopEx360 on the plugin's Connectors tab. If only some are missing, the role, the plan or the permissions chosen when connecting do not allow them: say so.
- When a tool returns `confirmation_required`, pass its question to the user. Repeat the same call with `confirmation` only after a clear yes.
- Fields ending in `_minor` are in minor units (12500 = 125.00). Prices you send are in the store currency (125.00).
- After an error or a timeout, read the current state before trying again. Report partial failures row by row.
- Take facts from the store or the user. Never make up prices, stock, reviews, terms or figures. Reply in the user's language.

## Promotions

1. `get_marketing` shows current promotions, codes, reviews and settings. Look for overlaps before adding another discount.
2. Agree on the discount, products, start, end and code, then `create_promotion`. Change or pause it with `update_promotion`. A sale price on particular products is `bulk_update_prices` with `apply_to=sale_price`.
3. Collections and widgets are in `update_marketing_settings`. `collections` and `pack_sizes` replace the whole set, so send the current ones together with the new.
4. Use real deadlines and real former prices only.

## Reviews

`list_reviews`, then `moderate_review` with a reply in the store's tone. Never change or write a buyer's review. Show replies to negative reviews to the user first. Reject for spam or abuse, not for criticism.

## Social media

1. Read `get_copywriting_skills` and `public_center_context`: text rules, brand voice, channels and the current plan.
2. Take facts and links from `public_center_products`. Do not add properties that are not there.
3. One post: `public_center_draft`. The same news for several channels: `public_center_variants`, with its own text for each. A period: `public_center_plan`, up to 50 posts. Vertical video from product photos: `public_center_reel`.
4. Instagram needs a photo or a video. Times need a time zone, for example `2027-01-15T18:00:00+02:00`.
5. Show the plan as a table (date, channel, product, first line) before saving it. Approval happens in the workspace. `public_center_schedule` moves or cancels posts.
