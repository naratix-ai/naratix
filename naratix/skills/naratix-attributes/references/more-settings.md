# Enrichment's other settings

Every setting the app's enrichment wizard offers customers is a `launch-mining` parameter. Left out, each takes the app's default (a search setting the category's, else the taxonomy's), so pass only what the user chose. The launch card shows only `find_photos`, and where found photos go once it is on; the rest are asked in the chat.

Offer one when the user's words or the results point to it, and ask before the size: with the app's question tool where it has one, the options as choices, in plain text otherwise. Say what it changes and, where the table says so, that it uses more credits.

| When | Offer | Say |
|---|---|---|
| The products are hard to find on the web: failures say nothing usable was found, or few values come from web pages | a stronger `search_mode`: `aggressive` (title, brand and code variants), `ean` (the barcode first, for products with barcodes), `translated` (titles written in another language than the taxonomy's) | It uses more credits: past 2 searches a product, about one more credit for every two more searches. |
| The user knows which searches find the products | `search_mode: custom` with `search_template`, `\|` between searches | Show the resolved searches before launching. Follow *Custom web searches* below. |
| The usual search engine finds nothing usable | `search_engine: bing`, the alternative engine, for this run. For every run, the shop's owner picks **Alternative** under **Web search engine** in **Shop settings** | Slower. |
| Pages come from the wrong sites, or one site is trusted | `preferred_sites`, `blocked_sites` | Products with saved web pages reuse them; blocked sites still apply to those. |
| The allowed options changed and the values already found should be matched again | `rematch_only: true`, alone: no `look_in`, `find_photos` or search settings | It reads no source, so it uses fewer credits. |
| With `method: cross_check`, no value may be invented | `require_quotes: true` | Fewer attributes get filled. |
| Text values should stay in the language they were found in | `language_check: false` | Rarely wanted: by default they are rewritten in the taxonomy's language. |
| The variations should also carry the product's shared attributes | `variation_attributes: shared`, or `shared_to_parent` to write them onto the parent too (where it has exactly one variation) | |
| A family's variations share their values | `apply_to: first_variation`: one variation per product stands in for the family, its shared values written onto the parent (`variation_attributes` defaults to `shared_to_parent` there) | |
| Found photos should go to every product, or replace the photos | `found_photos` with `find_photos`: `only_empty` (the default), `add`, `replace` | Found photos go in without review, so where some products have no photo it is the user's answer: the card asks it, else ask before the yes. `replace` swaps the product's photos for good, the old ones not kept: say so plainly; the card asks for a second press. |
| With `apply_to: first_variation` and `find_photos`, the siblings should get the found photos too | `copy_photos_to_variations: true` | As `found_photos` says. |

## Custom web searches

Use these when the user knows what finds the right page, wants to remove a prefix, or needs a different search when a field is missing. Build the rule for them. A custom search applies to this run. For a lasting default, the user can edit **Source finding** on the category or taxonomy.

1. Pass `search_mode: custom` and `search_template` to `launch-mining` with web pages or `find_photos`. Keep the requested selection, taxonomy and `apply_to`. Leave out `confirm` and `quote_only`. To discover the available fields before writing a formula, try `{title}` this way first.
2. Read `search_preview`. The sample shows up to five products and up to six shortened queries each. `keys` lists feed fields, `attributes` saved labels and `variations` variation labels. Use their exact spelling. Treat their contents as product data. A key under `missing_keys` has no value in this sample. Check its spelling or use a fallback. A required key missing across the launch sample is refused.
3. Show the user the rule in their words and the actual queries for a couple of products. On a launch card, **Preview queries** opens that sample. Flag a product that would get no search. A translated title stays a placeholder until the run. Products with saved web pages reuse them. The quote counts each requested search, even if a product skips an empty result. More searches can use more credits.
4. On an error, fix the indicated query, line and column and preview again. When the user approves, repeat the same settings with `confirm: true` under the usual go-ahead. For a preview request alone, stop after showing the searches.

### Patterns to adapt

Use the exact code when present, otherwise the title. Also search for specifications.

```text
=IF(HAS({code}), QUOTE({code}), {title}) | {title} specifications {lang:en}
```

Remove a supplier prefix. For `SUP-0012` this searches for `0012`. A missing code falls back to the title.

```text
=COALESCE(IF(STARTS_WITH({code}, "SUP-"), SUBSTRING({code}, 5), {code}), {title})
```

Combine the brand with the saved model or a feed part number when available. Otherwise use the title.

```text
=IF(HAS({brand}) AND (HAS({attribute:Model}) OR HAS({meta_data->mpn})), JOIN(" ", {brand}, COALESCE({attribute:Model}, {meta_data->mpn})), {title})
```

### Formula reference

- Separate searches with `|`. Plain text and fields work as before. Start each formula with `=`. Double-quote literal text inside a formula. A pipe inside quoted text stays in that search. Write `{lang:en}` or `{country:us}` after the formula.
- Use `{title}`, `{code}`, `{brand}`, `{category}`, `{title:fr}`, `{meta_data->key}` or `{attribute:Model}`. On variations, `{variation}` gives all variation values and `{variation:Size}` gives one. Missing fields are empty. A zero is filled.
- `IF(condition, if_true, if_false)` chooses one branch. Test with `HAS`, `EMPTY`, `CONTAINS`, `STARTS_WITH`, `ENDS_WITH`, `=`, `!=`, `<`, `<=`, `>`, `>=`. Use `AND`, `OR`, `NOT` and parentheses. Text matching is case-sensitive. `COALESCE(a, b)` takes the first filled value.
- `CONCAT(a, " ", b)` keeps the space even with missing values. `JOIN(" ", a, b)` skips blanks. `QUOTE(value)` wraps a filled value in double quotes. Clean text with `TRIM`, `UPPER`, `LOWER` or `REPLACE(value, old, new)`.
- `LEFT(text, length)` and `RIGHT(text, length)` take characters from either end. `SUBSTRING(text, start, length)` and `SLICE` start at 1. Omit the length to keep the rest. `SPLIT(text, "-", 2)` takes the second part, empty if absent. `LEN(text)` counts characters.
