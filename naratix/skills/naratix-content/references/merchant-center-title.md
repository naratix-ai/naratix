# Merchant Center title branch

A **Merchant Center title** is a product's title for Google Merchant Center listings: a text of its own, at most 150 characters, written from a template of its own kind, `product-merchant-center-title`. The product's own title stays as it is, and so does everything that reads it (descriptions, marketplaces, the store).

Every template tool treats the kind as separate from `product-title`: its own rows in `list-templates`, its own shop default, its own side of a category mapping. A title template's id is refused where a Merchant Center title template's is asked, and the other way round.

1. **Ask** what the listing title should lead with (brand, product type, the attributes shoppers search and filter by), and its language as its own question, proposing the taxonomy's (`list-taxonomies`). Voice and audience come from the Generation Profile when there is one.
2. **Compose** the prompt by **Title prompts** in [companion-prompt.md](companion-prompt.md), with the cap at 150 characters and one text only: a Merchant Center title has no second, longer title. Check it by [Writing instructions](../../naratix-operator/references/writing-instructions.md).
3. **Deliver.**
   - **Connected:** `create-template` with `template_type: product-merchant-center-title` and `prompt`; `long_title_prompt` is refused. `from_template_id` revises one, the original untouched.
   - **Standalone:** the prompt as a copy block plus *Templates → New template → Merchant Center title → paste into Prompt*.
4. **Try it** on a few real products. No single-product tool writes a Merchant Center title, so the trial is a small launch: `list-test-products`, then `launch-content` with `content: merchant_center_title`, their `product_ids` and the new `template_id`, sized and started as the `naratix-operator` skill's *The go-ahead* says. Read the texts back with `show-content` and measure them against the cap with the customer.
5. **Apply it**, by [branch-mapping.md](branch-mapping.md): `set-default-template` with `template_type: product-merchant-center-title`, or `map-template-to-category` with `merchant_center_title_template_id`. `get-template-mapping` shows the side as `merchant_center_title_template`; `clear: merchant_center_title` removes it alone, and `clear: all` removes all three sides (`both` is still the title and the description).
6. **Write many**, by [bulk.md](bulk.md) with `content: merchant_center_title`. It reads the product's category, attributes and title, so it comes after the attributes are enriched. With no Merchant Center title template the default or mapped, the launch refuses and says what to set up.
7. **Review**, by [review.md](review.md): each new Merchant Center title waits In review; `content_type: merchant_center_title` narrows the list to them.

One product's Merchant Center title typed by hand is `edit-product` with `merchant_center_title` (`""` clears it); `show-product` returns it as `content.merchant_center_title`.

To take the Merchant Center titles out of Naratix, `export-products` with `channel: file` and `merchant_center_title` among `columns` adds a `merchant_center_title` column to the file; it is off unless asked for.

**Completion:** the template is delivered as `product-merchant-center-title` with a 150-character cap in its prompt; the customer has read real Merchant Center titles from the trial or declined it, and chose where the template applies.
