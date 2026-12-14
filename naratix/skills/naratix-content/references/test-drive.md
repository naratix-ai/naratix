# Test drive — try a template on real products

Offer this after authoring a template, and after a re-mapping puts a different template in front of a category. It needs a connection; standalone, say a test drive needs one rather than attempting it.

A template reads differently on a product with five facts than on one with fifty, and the same product can come out differently twice. So a template that will write a whole category earns a **test batch**: three products — one `thin`, one `ready` with few product details, one `ready` with many — each written twice, six texts. A quick look at one product is fine when the customer only wants a feel for it; say what it cannot show.

1. `list-test-products` (pass the taxonomy the template serves) returns candidates best-first, each with a verdict and a reason. **The customer picks: show every candidate with its reason, even when the ranking makes the answer look obvious, since they know which products they trust.** For a test batch, ask for those three: the row's `attributes` count tells the two `ready` ones apart, and when no row is `thin`, the `ready` one with the fewest stands as the thin end: say so. Repeat each reason in their words: a `bare` product makes any template look worse than it is, so leave it out and say why.
2. Before asking for the yes, say the products, the texts (which kind, and how many: six for a test batch) and, in a shop on credits, what they use: a single text has no preview, so take each text's credits from `dashboard-summary`'s `credits.actions` and multiply. Then wait for an explicit yes to *those products*.
3. `generate-description` (`subject_type: product`, `subject_id`, the template, the taxonomy) returns a link and a `run_id` immediately, once per product and run. Hand the links over right away and say they fill themselves in. In apps that show views, each call draws a card that fills in by itself, the text beside the product facts it was written from, and its context tells you when it lands. A test replaces nothing live: the text joins the product's history and its current text stays. Without a taxonomy it reads the shop's default taxonomy. A product still being enriched is refused: offer another, or the same one once that enrichment has finished.
4. Where no card shows, `list-runs` (`kind: generation`, each `run_id`): `completed` comes with an excerpt of the text — report it ready; `failed` comes with the reason — say plainly that it failed and nothing on the product changed.
5. Read the results with the customer, in their language, judging the texts as written in the shop's language, against the checks below. Read them yourself as well; a second opinion from another model is not a reading.

For a title template, run the same shape but end in `generate-title`. For SEO, `generate-seo` shows the requested fields alongside the facts. Without a card, read `list-runs` using the returned `run_id`. **Preview for the whole category** asks for a separate preview for each field. Check the taxonomy language, carry forward the field’s template id and agreed instructions, and wait for approval before starting. See [branch-title.md](branch-title.md).

## Comparing two versions

With the customer's go-ahead for both samples, use the same products, taxonomy, fields and language. Change one thing at a time. Try a sparse listing and two similar variants. Judge the texts before revealing the template names. When asked to judge, give your pick and the sentence that earned it. Allow a tie or neither. Keep the existing default until a replacement is approved.

## What to check

- **Length** against the template's sections and total. Models run long; a result well past the target means the numbers in the template do not add up, or the target was padded.
- **Usefulness.** Say what a buyer can decide or do after reading the prose. If the full answer is already a row of specifications, check the [field guidance](companion-prompt.md#when-copy-feels-mechanical).
- **Repetition.** Keep facts consistent across the prose, specification table and standalone FAQ. Check for paragraphs that repeat each other or follow the same feature and benefit formula.
- **Sentences about the data** — "as mentioned in the data", "the listing describes it as" — instead of about the product.
- **The opening.** A first sentence that restates the title, or several products opening the same way.
- **Grounding.** Check every claim and suggestion against the source, particularly compatibility, fit limits, included items and exclusions. Reject a polished answer that changes the facts.
- **Markup** the template did not ask for: stray tags, bold inside lists.
- **Titles:** the cap on the longest product, the order, and what a missing element did.

Each finding points to one line of the template to change. Change that line, then run the same products again.

**Completion:** the customer has the links, knows which checks passed and which line a failure points to — or declined the offer.

## When several products come back thin

Check whether the facts needed to answer the buyer's question are present. If they are missing across the category, offer a quality check with the `naratix-quality` skill. If they are present, review the field guidance and length.
