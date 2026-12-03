# Investigating a shop's numbers

For a why-question the shop's analysis leaves open, or a number the user doubts. Each question goes to one source with `ask-shop-data`; `source: sources` lists what this shop can be asked and how each question is written. Read it once before the first question.

## The method

1. **Buyers first.** A store's visit counters include visitors who never buy: crawlers, countries the store does not sell to, machine visits that copy the labels of real channels. Before trusting a rate, find which visitors buy and compute it on them. Orders, units, revenue, carts, checkouts and Google's own clicks are the numbers a counter cannot inflate.
2. **Compare.** A number means nothing alone. Set it beside what is similar in the same shop: the same category last year, sibling categories, the brand's other products, the channel next to it.
3. **Find where the gap sits.** Split a difference by step of the purchase (view, cart, checkout, order), by source of the visit, brand, seller and stock until one split holds most of it. Where it sits says what kind of problem it is.
4. **Winners against losers.** Inside one category, read what the products that sell have that the others lack: `source: products` answers what the catalogue holds on each.
5. **Open the real thing.** Read the store's own pages for the strongest claims (`source: pages`). An explanation that fails on five real pages is wrong.
6. **Connect the sources.** The same product in Google Analytics, in Google's listings, in search and in the catalogue at once is where the findings nobody else has are. `stored_data` joins them by product.
7. **Test the rival.** Name the strongest other explanation of the same number, then ask the question whose answer differs between the two. A number that comes out the same twice proves the arithmetic, not the cause.

## What to say

- **Checked** when the number held and the rival explanation was tested and failed. **A hypothesis** when only a change to the store can prove the cause. Say which, every time.
- A searched word belongs in a product's text only when it is true of that product. A claim about it (that it is original, a brand, what it fits, a material) needs the product's own data to confirm it; without that, report it as demand the shop does not serve.
- Every number with what it measures and over which dates, in the user's words.
- Where the action is: work in Naratix (product data, content, categories, the feed), or the owner's own (advertising, delivery, stock, the store's pages).

**Completion:** the question has an answer with its numbers, the rival explanation named and tested, and how far it is proven said plainly; or the user knows which missing data would settle it.
