# Common blocks

A common block is a rule the shop writes once and its templates use: tone of voice, forbidden words, how to word environmental claims, an output format. A template refers to it by a reference line, `{{block:12 Allégations environnementales}}`: the number is the block, the words after it a label for people. Naratix puts the block's text in place of the reference each time a template writes, so changing a block changes what every template using it writes from then on. Texts already written stay as they are.

## Reading them

- `list-templates` with `template_type: common-block` lists the shop's blocks. Each row carries its `reference` and `used_by`, how many templates use it.
- `get-template` with `template_type: common-block` reads one: its text in `prompt`, the templates using it in `used_by_templates`, and its earlier `versions`.
- Any template read with `get-template` names the blocks its instructions use in `common_blocks`; `missing` marks a reference to a block the shop no longer has.

## Using them in a template

- A reference goes only in instructions: a description template's `companion_prompt`, a title template's `prompt` and `long_title_prompt`, a Merchant Center or SEO template's `prompt`. Put it on its own line where the rule belongs. A `dsl_body` is never the place.
- Copy the `reference` exactly as `list-templates` gives it. A template can only use the shop's live blocks: `create-template` refuses any other reference and saves nothing.
- Revising a template that uses blocks (`from_template_id`), keep each reference line as it is. Writing the block's text out in its place cuts that template off from later changes to the block.
- When the user wants the same rule in several templates, or the templates you read already repeat it, offer to make it a block, on their yes: `create-template` with `template_type: common-block`, a `name` and the rule in `prompt`. Then use its `reference` in the templates.

## Changing and removing them

- A block's text changes in the app, on the Templates page under Common blocks: one save there changes every template using it, after the app shows the user which. In the chat, `create-template` with `from_template_id` makes a new block; the templates keep the original until their reference is changed.
- `archive-template` archives a block only once no template uses it.
- A block is never a default and is never mapped to a category.
