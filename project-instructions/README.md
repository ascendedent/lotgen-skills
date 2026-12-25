# Project instructions

Templates to paste into a project's instructions (a Claude project, a ChatGPT
project, or any agent's system prompt) so that every chat in it works one way.
They lean on the LOTGEN skills for the craft and add the house rules a team
would otherwise repeat in every chat.

| Template | For |
|--|--|
| [`ai-video-production.md`](ai-video-production.md) | Turning a storyboard into a finished voice-over-led AI video ad in LOTGEN: house defaults, references first, who renders, scene review, keeping the board current, filing finals |
| [`product-context.md`](product-context.md) | A product's facts for the project's knowledge, one file per product: positioning, specs, limits, allowed and forbidden claims, how it looks on screen, channels, buyer personas |

## Using one

`product-context.md` is not instructions: fill one per product and add it to
the project's knowledge. The instructions template points at it as
`[PRODUCT FACTS SOURCE]`.

1. Install the LOTGEN plugin and connect the LOTGEN connector in the same client.
2. Copy the template into the project's instructions.
3. Replace every `[BRACKETED]` placeholder with your own, and delete any rule
   your team does not hold. The ones in `ai-video-production.md`:

| Placeholder | What goes there |
|--|--|
| `[BRAND]` | Your brand or company name |
| `[PRODUCT]` | The product the ads sell, or "the product" if the project covers several |
| `[PRODUCT PROOF]` | The moment on screen that proves the product works |
| `[PRODUCT FACTS SOURCE]` | Where the agent reads how the product really works |
| `[DEFAULT MODEL]` | The model every shot renders on unless agreed otherwise |
| `[RENDER LESSONS]` | Where the team keeps what fixed a bad take (a doc in the project's knowledge works) |
| `[FILE NAMING]` | How a finished file is named |
| `[FINALS FOLDER]` | The Drive folder finished cuts go to |
