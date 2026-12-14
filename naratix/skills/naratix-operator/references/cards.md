# Cards

What a card says or does reaches you as its context: when a card is in the conversation, read its context before you answer (with the app's own tool for a widget's context, where it has one). Its context lines are timed: carry on from those after your last answer.

- **A launch card** shows a launch's preview: what goes in and comes out, the steps, a Start button. Once started, it follows what it started and its context says when it ends, with its id. A next step that opens a review asks in the chat, its context naming the tool and ids; a launch step redraws the card as its preview.
- **Preview queries** on a custom attribute enrichment opens the sample in `search_preview` without starting a search. Where no card shows, give the user examples from that sample. Follow the [custom web search steps](../../naratix-attributes/references/more-settings.md) before asking to start.
- **The Enrichments card** (`show-enrichments`, and `control-enrichment` on its Enrichment) follows running Enrichments and acts on them in place: before you answer it, read [controlling-work.md](controlling-work.md).
- **A card's question is asked once.** Where only the user decides (whether a new taxonomy becomes the shop's default), an answer they already gave in the chat goes with your call and the card shows it picked, still theirs to change; without one, the card asks with nothing picked. Never ask again what they answered, and never answer for them.
- **A press in a card is already done** ("The user retried the 3 failed products of Enrichment 1842 in the card."). Carry on from it: after Start the launch is running and its `confirm` is used, and an action the card did needs no second call. A press arrives in English: answer in the user's language.
