# KLING 4.5 PREVIEW, SEEDANCE 2.6 FLASH, PIXVERSE V7 AND THE H3 MAX LOOP

Four video rows added 2026-12-25, on the fal and EvoLink keys. Each was
rendered once, from words alone, at 480p. **No opening frame, closing frame
or reference has been rendered on any of them yet**, so how well they hold a
face or a product is unknown: render one shot and look before a lot. Rates
marked published were read off the provider's page that day. Quote before you
render; these figures move.

| | Kling 4.5 Preview | Seedance 2.6 Flash | PixVerse V7 | MiniMax H3 Max Loop |
|--|--|--|--|--|
| Provider, model | `fal`, `kling/v4.5-preview`; `evolink`, `kling-v4.5-preview` | `evolink`, `seedance-2.6-flash` | `fal`, `pixverse/v7` | `fal`, `minimax/h3-max/loop` |
| Length | 3 to 45 s | 4 to 30 s | 3 to 60 s | 2.125, 4.25, 6.375, 8.5, 10.625 or 12.75 s |
| Size | 480p (a draft) or 1080p | 480p, 720p, 1080p | 480p, 720p, 1080p | 480p, 720p, 1080p |
| Opening frame | yes | yes | yes | yes, and the clip returns to it |
| Closing frame | yes | yes | no | no |
| Reference pictures | fal up to 9; EvoLink none | up to 10 | up to 30 | none |
| Opening frame beside references | references dropped | both go; the frame is a tagged first reference, redrawn rather than held | references dropped | no references |
| Reference tracks, clip | none | 5 tracks, one clip | 5 tracks, one clip | none |
| Sound | always on | a switch | a switch | always on |

**One reference picture alone is the opening frame** on all four, as on every
gateway model. For a likeness, send two or more, on a row that takes them.

## Kling 4.5 Preview

- **No 720p.** A 720p shot renders and bills as 1080p.
- **Every 480p render is a draft.** `render_scene` with `draft: true` on a
  480p shot, then `finalize_take` makes the take you keep natively at 1080p,
  billed again at the 1080p rate. **The deadline depends on the key: about
  one hour on fal, 7 days on EvoLink.** The take says when, as
  `draft_expires_at`. On fal, look at the draft and finalize it in the same
  sitting; a draft that has expired means a fresh 1080p render.
- fal: $0.066 a second at 480p, $0.246 at 1080p. A 3-second draft and its
  final were counted by fal at the quoted $0.198 and $0.738. EvoLink: $0.0594
  at 480p (3 s quoted and billed $0.179) and $0.2214 at 1080p (published).
- **Kling 4.0 still does what 4.5 does not:** it sends an opening frame and
  references together (`lotgen-refs`). On 4.5 the frame wins and the quote
  says "opening frame replaces references".
- No seed, so variants differ and none can be reproduced.

## Seedance 2.6 Flash

- On the EvoLink key only. **No draft mode**, although it has 480p: a 480p
  take here cannot be finalized, only upscaled or rendered again.
- $0.059 / $0.115 / $0.231 a second at 480p / 720p / 1080p, a discount
  EvoLink ends on 2027-01-31 at 16:00 UTC. After it, about $0.073 / $0.144 /
  $0.289, worked out from the discount because EvoLink prints no list price.
  Measured: 4 s at 480p quoted and billed $0.236. The rest is published.
- A reference clip is billed too, its seconds rounded up to a whole second
  and never fewer than the output's, at a lower rate for the whole render.
- A reference track turns the frames into references, as on Seedance 2.5.

## PixVerse V7

- $0.0355 / $0.071 / $0.142 a second at 480p / 720p / 1080p, published.
- A reference clip's seconds are billed beside the output's, and the total is
  rounded up to a whole second.
- Turning sound off works: the one take made here was silent, as asked.

## MiniMax H3 Max Loop

- For a clip that repeats with no seam: a background, a product turning, a
  screen that plays all day. The last frame flows into the first.
- **It makes six lengths and nothing between.** A 5-second shot renders and
  bills as 4.25. Set the shot to one of the six.
- It always carries a sound track. For a silent loop, drop the sound in the
  edit.
- $0.05 / $0.08 / $0.16 a second, published; fal reports no dollar charge.
