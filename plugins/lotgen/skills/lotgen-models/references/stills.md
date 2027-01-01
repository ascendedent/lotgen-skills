# STILLS: GPT IMAGE 2.6, AND THE FOUR MODELS ON THE FAL KEY

Written 2027-01-01. What a still gets when nothing names a model (Nano
Banana), and Seedream, are in the body of lotgen-models. Quote before you render; rates move.

| Model | Provider | Price | Pictures it takes | What it is good for, as seen here |
|--|--|--|--|--|
| `gpt-image-2.6-sunburst`, `gpt-image-2.6-flare` | `openai` | 9:16: $0.019 at 1K, $0.055 at 2K, $0.40 at 4K, and about a cent for each reference | up to 10 | Sunburst draws the location and product maps (`lotgen-map`). Flare drew no clean map in 8, so never use it for one |
| `gpt-image-2` | `openai` | 9:16: about half a cent at 1K, $0.06 at 2K, $0.40 at 4K, plus references | up to 10 | **OpenAI switches it off on 2027-02-10.** From that day a shot that names it is quoted and rendered on Sunburst; nothing has to be renamed by hand, but a 1K still then costs about four times as much |
| `alibaba/qwen-image-3.5` | fal_image | $0.012 at 1K, $0.024 at 2K, plus $0.008 for each reference. No 4K | up to 10 | Held a label word for word in one test with one reference (2027-01-01) |
| `google/nano-banana-3` | fal_image | about $0.04 at 1K, $0.06 at 2K, $0.13 at 4K. The quote is a floor: one 1K still quoted $0.0395 and billed $0.0458 | up to 10 | The same model is about 15% cheaper on a Google key |
| Krea 2: `krea/v2/large`, `krea/v2/medium`, `krea/v2/medium/turbo` | fal_image | $0.06, $0.03, $0.015 a picture | one, as a starting picture | A look or a mood, never a product |

Provider fal_image runs on the same fal key as the video rows.

**Sunburst is what `openai` renders when no model is named,** at every size, since
2027-01-01. Flare costs the same and takes about half the time, and it was the
less exact of the two. Same prompts, January 2027, graded against what was
asked: at 2K Sunburst was right in 9 of 12 and Flare in 4 of 12; at 1K both in
8 of 12. So name Flare for speed on a simple picture, not for a product or a
count that has to be right.

**Against gpt-image-2:** about the same price and quality level at 2K and 4K
(4:3 and 3:4 run about 13% more). **At 1K it costs about four times as much,**
$0.019 against $0.0045 at 9:16, so quote a large lot of 1K stills again. A 2.6
still made before 2027-01-01 at 2K or 4K was rendered a quality level lower, so
it is no guide to what 2.6 makes now.

## Krea 2: words, or one picture it repaints

With no picture on the shot it works from words. With ONE picture, that
picture is where the render starts, and `image_dials` `strength` (5 to 100, 50
when left out) says how much of it is painted over. At 50 the composition
stayed and the label came back as nonsense; at 85 it was a different bottle
(2027-01-01). **So it restyles a scene and never holds a product or a label.**
Two or more pictures are refused.

The other dials are movement, intensity and complexity, each -100 to 100 with
0 neutral. Set them on `add_scene` or `update_scene`; null puts them all back.
Every other model ignores the dials.
