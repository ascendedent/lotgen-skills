---
name: lotgen-models
description: >
  Choose which provider and model a LOTGEN shot renders on, and what each will change
  about the shot. "Which model should I use", "can this do twelve seconds", "why is the
  face missing". Choosing is free. For what it will cost use lotgen-cost. Use when the
  user says "which model should I use", "what should this render on", "is fal cheaper than
  going direct", "compare the providers", "can this do twelve seconds", "which one makes
  audio", "why did it come back 16:9", "why is the face missing from my render", "why was
  that quote unknown", or names a model and you need to know what it will change about the
  shot. Choosing costs nothing. Read this before pointing a lot at a provider, and long
  before rendering one.
---

# Choosing a model

**Nothing in this document spends money.** Listing providers, listing models,
quoting a shot and reading the workspace are all free and all read-only. Money
moves at `render_scene`, at `render_project`, and at the paid post passes —
nowhere else. So there is never a reason to guess: quote the two candidates and
read the answer.

Every number below is an **illustration of an axis**, not a lookup. Rates,
limits and shelves change; the tools answer at runtime. What is worth carrying
in your head is which axis decides, and what a mismatch does to a shot you have
already paid for.

---

## THE FOUR QUESTIONS, AND THE THREE TOOLS PEOPLE MERGE

| question | call |
|--|--|
| what CAN this provider do, and is there a working key? | `list_providers` |
| which models can this key run, and which are switched on? | `list_provider_models` |
| what does it CHARGE for this shot, and what will it change? | `estimate_render` |
| how has it behaved **for us**? | `get_provider_health` |

**`list_providers` reports capability, not price.** That is the confusion this
section exists for. A provider being able to make a ten-second 1080p clip with
audio says nothing about whether it is the cheapest, the dearest or the only
one that can. Price is a separate question with a separate call, and the answer
depends on the shot.

`get_provider_health` is success rate and p50/p90 latency **from this
workspace's own jobs**. A provider the workspace has never used is absent from
it — which means unknown, not bad. Do not report an empty health row as a
warning.

---

## A MARKETPLACE ROW'S CAPABILITY IS A UNION

The single most expensive misreading here.

fal, EvoLink and Runway are **gateways**: one stored key runs many labs' models,
and each model is a row of data describing how to spell one request rather than
an adapter of its own. When `list_providers` reports what such a provider
supports, it reports the **union across the whole shelf** — the longest
duration any row reaches, every resolution tier anything publishes, the highest
reference count on the list. **Nothing you can actually run does all of it.**

So a marketplace's headline capability is a promise no single model keeps. Ask
per model instead: `list_provider_models` for the rows, and `estimate_render`
with `model` set, which narrows to that row's own limits before it prices
anything.

A direct provider does not have this problem in the same way, but two of them
have a smaller version of it: one vendor key can run more than one model family
— BytePlus ARK runs two Seedance generations off a single key, and they differ
by a factor in price and by a spread of seconds and resolution tiers in what
they accept. **One lab is not one model.** `list_provider_models` returns an
empty list only where the provider genuinely runs one thing.

---

## DIRECT FIRST, GATEWAYS AS THE FALLBACK

**Render a model on its own direct provider.** That is the product's default,
and the owner's (2026-10-26):

| the model | its direct provider |
|--|--|
| Gemini Omni | omni |
| Kling | kling |
| Seedance | seedance (BytePlus ARK) |
| MiniMax Hailuo | minimax |
| Wan 2.7 and 3.0, HappyHorse, HappyWan | alibaba |
| Grok Imagine | xai |
| FLUX video | bfl_video |
| OmniHuman 2.0 (a still that talks, through lipsync_take) | byteplus_vision |
| Runway's own Gen-4.5 and Aleph | runway |
| Nano Banana, GPT Image, Seedream, FLUX stills | nano, openai, seedream, bfl |

**Veo is legacy: new work renders on omni.** Google shut down every Veo 3.1
model on the Gemini API on 2026-10-22 and named Gemini Omni Flash as the
replacement, so the veo provider refuses by name; Google's pricing page lists
no Veo, and fal's Veo 3.1 Fast says it retires on 2026-11-17. The omni provider
renders Gemini Omni 1.2 Flash since 2026-11-12 (Google moves every 1.1 request
to 1.2 on 2026-12-03), about $0.07 a second at 720p. Reach for Veo 3.1 (fal's
Lite and Fast rows, or Runway) only when the user names it or Omni cannot do
the shot (Omni renders 720p only, 3 to 15 seconds, up to three reference
pictures, and cannot end on a frame), and say which.

**Several references (a person AND a product):** Kling 4.0 takes up to ten,
on the direct Kling key (`kling-4.0`), on fal (`kling/v4`), on EvoLink and on
Runway; Seedance 2.5 US on fal takes thirty. Kling 4.5 Preview on fal takes nine,
but never beside an opening frame. Kling 3.0 on fal and direct takes
one, so a two-picture pack on it sends only the first.

**HappyWan (Alibaba, 2026-12-07) renders 2 to 45 seconds in one take,** with
sound, a first and a last frame, and up to fifty reference pictures: direct as
`happywan` on the alibaba key, or `happywan-1.0` on EvoLink. Both quote from
the published per-second rate; neither has been measured against a bill. It is
slow: 20 to 52 minutes for a 30 or 45 second take on EvoLink (2026-12-08).
**HappyWan Prime** is the fast tier at about 1.4 to 1.5x the price, `happywan-prime` direct
or `happywan-1.0-prime` on EvoLink; reach for it when the take is long or the
user is waiting. Wan 3.0 has the same tier: `wan3.0-video-prime` direct, or
`wan3.0-prime` on EvoLink (text to video only there, like standard Wan 3.0).

**FLUX.3.1 (BFL) is on the bfl key only;** EvoLink carries no
FLUX. Stills: `flux-3.1-image` and `flux-3.1-image-fast` on provider `bfl`,
up to ten pictures in, $0.03 / $0.06 / $0.28 at 1K / 2K / 4K (fast $0.015 /
$0.04 / $0.11). Video: `flux-3.1-video` and `flux-3.1-video-fast` on
provider bfl_video, 5 to 20 seconds, always with sound, up to eight references
(pictures, one clip, audio tracks); a start frame rides as the first of them
(lotgen-refs). BFL refuses some requests as "Request Moderated", and that is
not a fault in the shot: measured 2026-12-15, a realistic photo of a person
beside a second picture was refused every time, while the person alone,
or two pictures with no person, rendered. For a person beside a product or a
room on FLUX, put both into one still first, or render the shot on another
model. It
bills $0.12 a second at 720p from text or a frame and $0.13 with references
(fast $0.10 / $0.11). Those are list prices: BFL takes 50% off until
2026-12-23 and 25% off until 2027-01-06, so the take's actual cost comes in
under the quote. MEASURED 2026-12-15: a 5-second 720p quality take with
references was quoted $0.65 and BFL charged 32.5 credits ($0.325), the
discount at work; a take's actual cost now shows in `get_usage`. When the
BFL balance is spent, a submit is refused "Insufficient credits" and nothing
is charged. The balance BFL shows lags its charges (it read the same before
and after a take), so it is no measure of one take's cost; the take's
actual in `get_usage` is.

**Stills on the OpenAI and fal keys: read `references/stills.md`** before
naming one. It has GPT Image 2.6 (Sunburst and Flare), Qwen Image 3.5, Nano
Banana 3 and Krea 2, with prices, how many pictures each takes, and which ones
redraw a label. `openai` with no model is GPT Image 2.6 Sunburst. **`gpt-image-2`
is switched off on 2027-02-10**; from then a shot naming it renders on Sunburst.

**fal, EvoLink and Runway's third-party shelf are the fallback,** taken only
for one of these reasons, and the user is told which one:

- the direct provider has no key, or its key has `key_error` set
  (`list_providers` says both);
- the direct route refuses the input: ARK refuses a person it did not make
  (the next section), and ARK is not available in the US;
- the direct route lacks the model, the feature or the limit the shot needs:
  MiniMax H3, a 4K tier, or a length or reference count past the direct cap
  (Wan 3.0 and HappyWan are on Alibaba direct with the same frames,
  references and reference audio as on EvoLink);
- the direct route cannot be quoted while the workspace's `unpriced_policy`
  blocks it (Alibaba, until its international billing has been opened once).

**A cheaper gateway quote is not, on its own, a reason to leave the direct
route.** Among the gateways that carry the model, choose by the quote. The
three consequences below are how that choice goes wrong.

**1. The same model sits on several shelves at different prices, and the
ordering is not consistent.** One gateway carries a video model at roughly
three times the direct rate on the vendor's own key; the same gateway carries
another at about half what the vendor charges directly. Both are true at once.
This is why some catalogue rows ship **switched off** with the price comparison
that decided it attached to the row — never a bare flag, because "off" with no
reason is a decision nobody can audit. It stays a default and never a gate: an
override turns it back on, and naming the model explicitly always works.
**Compare with `estimate_render` on the same shot, never by reputation.**

**2. An uncatalogued model still submits, and cannot be quoted.** Paste a slug
the catalogue has no row for and a gateway will send it with a generic body —
prompt, duration, aspect, and the first reference as an opening frame — but the
estimate comes back **unknown** rather than invented. That is deliberate: a
wrong price corrupts the dry run, the kept-versus-discarded meter and the spend
cap all at once. What happens next is the workspace's `unpriced_policy`, on
`get_workspace`: `block` refuses it, `allow` runs it and it spends against a cap
it could not be counted against in advance. Decide that deliberately with
`update_workspace` before pointing anything at a slug the product does not know
— and note that one direct provider quotes unknown for **everything** until its
international billing has been opened once, so it needs `allow` to render at
all.

**3. Whether the bill is ever measured is a property of the provider.** Some
report what a job actually cost and the workspace's spend is reconciled against
it; one large gateway returns no per-request cost at all, so every row on it is
billed on our estimate forever. That is not a failure to reconcile, and it is
the reason a total from `get_usage` can be part measured and part estimated.

---

## A PERSON ON SEEDANCE 2.x: ARK REFUSES A FACE IT DID NOT MAKE

Seedance 2.5 and 2.0 on the direct ARK key (provider `seedance`) refuse any picture that looks like a real person, generated people included: the job fails in seconds, nothing is charged, and rewording does not change it. **Before putting a person on a Seedance shot, or when a job says the image "may contain real person", read `references/seedance-people.md`**: ARK's three exceptions, the routes that do take a face, and what to do with a lot already built.

---

## THE TWO BYTEPLUS ROWS TO KNOW: SEEDREAM 5.5 AND SEEDANCE 2.5 FLASH

Both run on the direct ARK key. Each was rendered once here at its cheapest
setting on 2026-11-24 and billed what it quoted; the other tiers are
published figures. Quote before you render.

**Which model an ordinary still gets when nothing names one: Nano Banana**
(provider `nano`, `gemini-3.1-flash-image`). The lot's own default provider is
not used for stills, because it is a video choice. A provider named without a
model gets that provider's default. Some tools choose for themselves (maps,
character sheets, faceless episodes); the dry run names the model either way.

**Seedream 5.5 is the default of the `seedream` provider.** `seedream` with no model
named renders `dola-seedream-5-5-261028` (since 2026-11-24): $0.020 a picture
up to about 2.6 megapixels, $0.035 above, plus $0.008 for every input
picture. Seedream 5.0 Pro (`dola-seedream-5-0-pro-260628`) is $0.045 and
$0.09 with its first reference free, and is chosen by naming it. A person made on 5.5 from words alone
holds on direct ARK Seedance: one such still was accepted as an opening
frame on 2026-11-24 (one face, on Seedance 2.5 Flash), the same exception
the section above describes for 5.0. A character map does not take the
default: it is drawn on 5.0 Pro unless another model is named (2026-12-15).

**Seedance 2.5 Flash is what the direct key renders when no model is
named** (since 2026-11-24; it was 2.0 Fast). Provider `seedance`, model
`dreamina-seedance-2-5-flash-261115`: $7.00 per million tokens against
Seedance 2.5's $10.70, so a 5-second 720p clip is about $0.76 against $1.16.
What it gives up: 480p and 720p only (no 1080p, no 4K), no draft mode, ten
reference pictures where 2.5 takes thirty. Lengths are the same 4 to 30
seconds. **A shot that must deliver at 1080p or 4K, or needs a draft, names
Seedance 2.5** (`dreamina-seedance-2-5-260628`): on the default, a 1080p ask
is rendered and quoted at 720p. On EvoLink the same
model is `seedance-2.5-flash` ($0.091 a second at 480p, $0.195 at 720p,
published), with reference pictures or one reference clip.
`list_provider_models` shows which default this deployment runs.

---

## MAGI-2 AND MAGI-2.5: 1080P AT A TENTH OF THE PRICE, AND HOW TO WRITE FOR IT

Sand AI's models: `magi-2` on the EvoLink key, or on the workspace's own Sand AI key (provider `sand`); `magi-2.5` on the EvoLink key only, with up to fifty reference pictures. 1080p at a fraction of the usual price, references only, and it wants its prompt written its own way. **Before pointing a shot at MAGI-2, read `references/magi-2.md`**: the routes and their prices, what was measured, what it garbles, and how to write for it.

---

## MUSE VIDEO 2: META'S MODEL, SOUND ALWAYS ON

Meta's model: `muse-video-2` on the EvoLink key (the only route that extends a take), `meta/muse-video-2` on the fal key, `muse-video-2.0` on the workspace's own Meta key (provider `meta`), or muse_video_2 on the Runway key (no opening-frame route). 720p only, 4 to 30 seconds, sound on every take whatever you ask. **Before pointing a shot at Muse Video 2, read `references/muse-video-2.md`**: the four routes and their prices, what was measured, and Meta's own advice on writing for it (silence, dialogue, on-screen words, long takes).

---

## SEEDANCE 2.6 OR 2.5: 2.6 AT 720P AND UP, 2.5 FOR 480P AND DRAFTS

Seedance 2.6 (released 2026-12-18) is a separate model beside 2.5, not a
rename: `seedance-2.6` on the EvoLink key, `dreamina-seedance-2-6-261215`
on the direct ARK key, `bytedance/seedance-2.6` on the fal key. 720p, 1080p and 4K; **no 480p and no draft mode**.
The same reference and frame rules as 2.5: beside references, the opening
frame travels as a tagged first reference and is redrawn rather than held
(`lotgen-refs`), so an exact opening means no references; and ARK refuses an
uploaded real face as it does on 2.5 (`references/seedance-people.md`). EvoLink's published rate
(2026-12-21): about $0.29 a second at 720p, $0.72 at 1080p, $1.16 at 4K. fal's (2026-12-28) is about $0.51, $1.26 and
$2.04, the dearest of the three, and it has not been rendered there yet.
Measured 2026-12-21 at 720p: on EvoLink the charge EvoLink reported matched
the quote ($1.464 for 5 s, $1.171 for 4 s, five takes); on ARK the token
count matched (5 s $1.2741), but the per-token rate is BytePlus's published
one, unchecked against an invoice. 1080p and 4K are unmeasured on both.

- **First and last frame: it crossfades.** Given an opening and a closing
  frame (`continuity_mode: native_flf`), 2.6 dissolved into the closing
  frame with a ghosted product instead of moving the camera between them,
  on EvoLink and on ARK (2026-12-21). For a move between two stills, use a
  model that travels (Mischief 2 did, below) or one frame and a described
  move.

- **720p and above: use 2.6** in place of 2.5.
- **480p, and so drafts, stay on 2.5.** Say that 2.6 has no 480p whenever
  a cheap draft comes up.
- **A 2.5 draft cannot be finished on 2.6**: `finalize_take` re-renders the
  same task on the model that made it. From a 2.5 draft there are two ways
  up: upscale the keeper (`upscale_to` on the shot or `upscale_take`), and
  tell the person plainly it is an upscale of a 2.5 draft, not a native 2.6
  render; or render it fresh on 2.6, which is native and a different take.

## KLING 4.5, SEEDANCE 2.6 FLASH, PIXVERSE V7, MINIMAX H3, AND A LOOP

Added 2026-12-25. **Before pointing a shot at one, read
`references/new-video-rows.md`**: lengths, sizes, frames, references and prices.

- **Kling 4.5 Preview** (fal, EvoLink): 3 to 45 seconds, 480p drafts that
  finish at 1080p, no 720p. A fal draft lasts about an hour.
- **Seedance 2.6 Flash** (EvoLink, fal): up to 1080p, 480p on EvoLink only, frames and references
  together, no draft mode. A separate model from 2.6.
- **PixVerse V7** (fal): 3 to 60 seconds, up to thirty references.
- **MiniMax H3** (fal): always has sound; cites references without the @.
- **MiniMax H3 Max Loop** (fal): a clip that repeats with no seam.

## MISCHIEF 2: CHEAP, FRAMES ONLY

TBC's Mischief 2 on the fal key (`tbc/mischief/mischief-2`): $0.02 a second
as published, 768p only, 5, 10 or 15 seconds, sound, an opening and a
closing frame, and **no references at all**. The product and the person
must already be in the opening still (`set_start_frame`), since nothing
else carries them. Seen on 2026-12-21 test renders:
- It travels between an opening and a closing frame (a real move, where
  Seedance 2.6 crossfaded).
- It adds music even when told "no music": plan to replace the sound in the
  edit.
- A material can change under moving light: check the product on every
  take.

## SEEDANCE 2.5: WHAT IT ADDS, AND THE WORDS THAT HELD

What follows was seen on one product ad run
(2026-10-27, Seedance 2.5 at 1080p in Higgsfield, with Seedream 5.0 Pro
references), not through LOTGEN's own adapters. Treat each line as measured
there and unmeasured here.

- **It scores the clip.** A clip with no sound described comes back with
  music. The closed sound list held (*"There is no music at all, no score
  and no soundtrack, only these sound effects, in order: ..."*, lotgen-craft
  has the form), and still failed now and then; `isolate_voice` keeps the
  picture and returns the speech alone.
- **It voices whoever is on screen.** A person in frame with no line gets
  one. *"Her lips stay closed throughout"* held, for a performance under a
  voice-over added in the edit.
- **It cuts inside a clip when told where.** *"N setups joined by hard
  cuts"* in the header and `Shot N (a–b s): ... Hard cut.` per setup gave
  three to eight setups in 5 to 12 seconds, each on its window. That is the
  multi-shot mode in lotgen-craft, and it is a Seedance mode: on Omni, Wan
  and Runway LOTGEN leads every clip with the vendor's single-shot words.
- **A reference outweighs the text.** An object in a reference comes back
  however the prompt removes it; drop the reference (lotgen-product's
  failure table).
- **A clip can be extended backward from its first frame.** Too short for
  its line, a clip was lengthened in Higgsfield by generating the seconds
  BEFORE its first frame rather than regenerating it, which kept the take
  that had landed. LOTGEN has no one-call extend; the nearest move is a
  lead-in shot that opens on a still you choose and ends on that take's
  opening frame (`set_start_frame`, `set_end_frame` with a still of the
  frame, `continuity_mode: native_flf`; a closing frame alone is refused),
  which Seedance 2.5 renders on ARK and on EvoLink (lotgen-continuity's
  keyframes). Not yet tried as an extend.

---

## ONE KEY, SEVERAL PROVIDERS — AND A KEY THAT LAST FAILED

Keys belong to a **platform**, not to a model. One Google key pays for three
providers here; one ARK key pays for a video provider and a stills one; one
Runway key pays for its video shelf and its stills shelf. So "we have no key for
that" is often wrong, and the provider row says where a borrowed credential
comes from rather than leaving it a surprise.

Two fields decide whether a render can happen at all:

- `key_configured` — a key is stored.
- `key_error` — that key **last failed to render**, in the provider's own
  words: an empty prepaid pack, a rejected credential.

**A stored key with `key_error` set cannot render.** A prepaid Kling pack at
zero is still a configured key, and treating it as ready is how a submit gets
spent on nothing. Pick another provider rather than queueing a job that fails
after it is enqueued.

Read the row's `note` too. It carries the vendor fact that decides the choice
and lives nowhere else — prepaid packs with a high floor, a cheap direct
provider that is **not available in the US** so the gateways are the only route,
a stills model that must be switched on in the vendor's own console first.

---

## THE AXES THAT ACTUALLY DECIDE

A model changes a shot it cannot make as asked. `estimate_render` names every
change before you spend, and the rule behind it is absolute: **no degradation is
ever applied that was not named in a quote.**

| axis | what a mismatch does to your shot |
|--|--|
| **references** | a model that takes none **drops them all** — the creator's face is not in the render, and it succeeds anyway. Over the cap: the first N are sent and the rest stay on the pack. Some rows use a reference as the **literal opening frame**, so a plate in the wrong shape ships letterboxed. A clip-only model refuses the stills and says so, which is different from taking no references at all. A few rows **require** a picture and cannot render without one |
| **duration** | a fixed set snaps to the nearest and is **billed at the nearest** — one provider accepts 4, 6 or 8 seconds and refuses 5, quoting a range that includes it. Over the ceiling comes back short; under the floor is delivered and billed at the floor |
| **resolution** | a tier the model does not offer is quietly **downgraded and billed at the tier that ran** |
| **aspect** | an unsupported shape becomes the nearest of the same orientation. One provider has no aspect parameter at all: text-to-video is 16:9 and image-to-video follows the frame it was given |
| **audio** | some models **always score and cannot be silenced** — the track arrives and is billed whether the shot asked for one or not. Others make none, so a line written for the shot goes unspoken |
| **first frame** | a shot chained to the one before it cannot render on a model that will not start from another shot's last frame |

### Degrade or block

| severity | meaning | what to do |
|--|--|--|
| `degrades` | still the shot, differently | decide, **tell the user**, and pass `accept_degradations` if they agree |
| `blocks` | the reason the shot exists is gone | pick another model. There is no override and there will not be one |

`accept_degradations` answers `degrades` only. A talking head whose creator
reference would be dropped is the wrong model, not a shot somebody consents to.
On `render_project` the refusal applies to the **whole batch** — one degrading
shot stops the other nine — which is why the flag exists on that door too.

**Pass `refs` and `continuity_mode` when you quote.** `estimate_render` prices a
hypothetical shot rather than reading one, so without them the single
incompatibility that costs a real take — a face silently dropped — cannot be
reported, and you get a clean quote for a render that will not contain what you
asked for. Where the shot is driven by a clip, pass `input_video_sec` and
`input_video_fps`: three rows bill in **frames**, so the same clip costs twice
as much at 60fps as at 30, and without the rate they quote unknown rather than
guessing.

### Seeds, and why variants can fail on a working key

Variants are the same shot rendered N times differing only by seed. One provider
**refuses a seed outright**, which fails every variant batch on it; another
drops it silently, so the takes differ but none can be reproduced. If the user
wants a reproducible re-roll, that alone decides the provider — check before
queueing four jobs.

---

## CHOOSING, BY WHAT THE JOB IS

| the job | the axis that decides | how to check |
|--|--|--|
| a talking head, or any shot carrying a creator plate | takes reference images at all | `estimate_render` with `refs` set to the real count |
| a shot that continues the previous one | last-frame chaining | quote it with `continuity_mode` |
| a person on Seedance 2.5 | who made the face: ARK refuses one it did not make | the section above |
| a product across several angles | the reference cap **on that model**, not on the marketplace | `list_provider_models` |
| dialogue or sound inside the clip | makes audio, and whether it can be turned off | `list_providers`, then quote with `with_audio` |
| a clip that follows a voice, a song or a sound you have | takes reference audio: Seedance 2.x, MAGI-2, Wan 3.0, HappyWan, FLUX.3.1 Video, Muse Video 2, PixVerse V7, MAGI-2.5 | attach the track, then `estimate_render` or a dry run |
| a clip that copies the motion of footage you have | takes a reference clip, and bills its seconds on Seedance | attach the clip, then quote with `mode: v2v` and `input_video_sec` |
| a strict 9:16 or 4:5 delivery | the aspect list — several providers refuse 4:3, 3:4 and 4:5 outright | `estimate_render` with `aspect_ratio` |
| anything longer than about ten seconds | the ceiling on the chosen row | `list_provider_models` |
| fixing a clip you already have | this is not a render at all | `list_video_edit_tiers`, and `lotgen-post` |
| a still | the provider's modality — stills are sized by token budget, not pixel height | `list_providers` |
| a spoken line | the speech provider, billed per character | `list_providers` |
| "the cheapest one" | nothing, until you quote it | `estimate_render` on each candidate, same shot |

**A model that fixes a take is a different shelf from a model that makes one.**
`list_video_edit_tiers` rows name a `provider` of their own, and a workspace can
hold a key for one tier and not another. Do not assume the provider a lot
renders on can also edit it.

---

## THE ORDER

```
list_providers          can it, is there a key, did that key last fail
       ↓
list_provider_models    which row — the marketplace union is not a model
       ↓
estimate_render         per candidate, with the REAL shot: refs, continuity_mode
       ↓                read incompatibilities, not just the number
get_workspace           the cap, and the unpriced_policy
       ↓
render_scene            ONE shot first  ← money
       ↓
get_job                 cancel_job if it is wrong
       ↓
render_project          the rest, once the choice is proven
```

**Render one shot before rendering the lot.** The expensive mistake in this
product is not a bad model, it is a bad model applied to six shots at once. One
take on the candidate answers what no capability list can: whether it looks
right.

---

## CHECKLIST

Before you point a lot at a provider:

1. Did you quote the **model**, or only the provider? A marketplace's
   capabilities are a union nothing runs.
2. Did the quote carry the real shot — references, continuity, and the clip's
   length and frame rate where there is one?
3. Did you read the incompatibilities, and is anything `blocks`?
4. Have you told the user what will be degraded, in the provider's own words,
   before asking them to accept it?
5. Does the workspace hold a key that has not just failed, and do you know which
   platform it comes from?
6. Was the model quotable at all — and if not, is `unpriced_policy` set the way
   the user would want?
7. Is this the model's direct provider? If not, which of the four fallback
   reasons forced the gateway, and did you tell the user? Among gateways,
   did you quote each one that carries the model?
8. Is one shot rendered and looked at before the other five are queued?
