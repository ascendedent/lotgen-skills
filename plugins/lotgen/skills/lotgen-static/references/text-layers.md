# Editable text: words as layers over a clean picture

By default a static ad is **baked**: the image model paints the words into the
picture. **Editable** asks the image model for the picture with no words, and
the words become layers (boxes of text with a font, size and colour) that
LOTGEN draws over it and bakes into the delivered file. A layer can change at
any time without a new render, and the change costs nothing.

## Which to use

- **Editable** when the words must be exactly right, will change (a price, an
  offer, a test of three headlines), or must go to several sizes: the
  picture renders once and every word is typeset, never misspelt.
- **Baked** when the words are part of the scene (a sign, a sticky note, a
  handwritten card, packaging in a hand) or the template's look depends on
  painted lettering. Baked is the default.

## Building an editable batch

1. `plan_static_ads` with `text_mode` editable. Write every prompt exactly as
   for a baked ad (SKILL.md section 4): the copy in straight double quotes,
   checked until `prompt_problems` is empty. Each brief also shows the
   picture prompt the image model will get: every sentence that quotes copy
   or talks about words or type is taken out, and those areas are named as
   plain and empty. The image model also gets the template's clean layout
   (no words, logos or labels; the product a grey block to fill), where one
   ships. A workspace template, t23 and t33 have none, so there the picture
   prompt alone is the layout: make sure it says where the product sits and
   which parts of the frame stay empty.
2. `create_static_ad_lot` with `text_mode` editable and an `overlay_writer`:
   - `model` (the default): after each still lands, a text model on the
     workspace's own Anthropic, OpenAI or Gemini key looks at it, beside the
     template's example (to set the words the way the template does: places,
     sizes, case, a condensed face where it uses one, moved to clear space
     when the product sits in a text zone), and lays out
     the layers from the planned copy and the product's facts. Cents per ad
     (a draft quoted about $0.036 and billed $0.014 to $0.023 on Claude
     Sonnet, measured 2026-12); it needs one of those keys.
   - `agent`: no text model; you write the layers yourself (below).
3. Render as usual (SKILL.md section 6). Then `view_take` with the shot's
   `scene_id` shows the ad baked, words and all.

## The words in the layers are checked too

`set_text_overlay` runs the same proof checks as the prompt (SKILL.md section
5) on a static ad's printed words: each layer's text, or the visible text of
your html. A layer that prints a number, review, rating, count or price the
product cannot back is refused with "the words were refused" and the reason;
nothing changes. A text model draft that breaks a rule after its one retry
fails the same way: the cents are spent and the old layers stay.

On a refusal, add the fact to the product (`set_product_ad_proof`, or its
price, features and facts, from what the person gives you) or change the
words. Never reword to slip past the check while keeping the claim.

What the check cannot see is the same as for a prompt: a claim with no digit
in it ("doctor recommended", "the brightest on the market"), an invented
name. Keep those honest yourself, and read every word
on the baked ad after a model draft (`view_take` with `scene_id`). Never put
words in your css (`content:`): the check does not read them.

## Writing or changing the layers

`set_text_overlay` with the shot's `scene_id` and `layers`, the whole set each
time (it replaces the last). Each layer:

- an `id`, a `role` (headline, subhead, body, review, rating, price, cta,
  badge, legal, other) and its `text`;
- a `box` `{x, y, w, h}` as shares of the frame from the top left; place it
  over an empty part of the picture, which `view_take` on the clean take
  shows;
- a `font` `{family, weight}` from the shipped set (below), a `size` as a
  share of the frame's height (the largest it is drawn; it shrinks toward
  `min_size` to fit `max_lines`), `color`, `align`, `valign`, `case`,
  `letter_spacing`, `line_height`;
- optionally a `background` (pill, box or bar), a `shadow`, a `stroke`.

`scrims` darken an edge of the picture behind the words when the picture is
too busy to read over.

To have the text model rewrite instead: `set_text_overlay` with `draft` true
and an `instruction` ("shorter headline", "CTA says Shop now", "move the
words to the bottom"); `dry_run` prices it first. Then read the result as
above.

The text model sizes its boxes for their lines; whatever still overflows
after its one retry is mended by machine (smaller text, one more line, a
taller box), never by changing the words.

**After every bake, read `overflow`** on the answer's overlay: a role listed
there did not fit its box. Shorten the words or enlarge the box. Do not set
`min_size` lower to force it in; text that small does not read on a phone.

## Design rules (the text model follows them; so should you)

- At most two families on an ad: one display face for the headline, one text
  face for everything else.
- Contrast at least 4.5 to 1 against what is behind the words. When in doubt,
  white or #111111, or a background or scrim behind the text.
- `letter_spacing` in em, between -0.05 and 0.15. Tight for big display
  headlines, a little open for small caps and badges.
- On 9:16, keep words between about 14 % and 75 % of the frame's height:
  Reels and Stories cover the top and the bottom.

## Other sizes

Get one size right (usually 4:5), then `set_text_overlay` on that shot with
`copy_to` and the other sizes' scene ids (the 9:16 and 1:1 rows of the same
ad), and nothing else. Each word keeps its size against the frame's width,
boxes stay in the frame and out of the Reels bars, and each copy bakes for
free. Check each copy's `overflow` and look at it with `view_take`.

## On a video clip

The same `layers` work on a clip shot, with `start` and `end` in seconds on
each layer (default: the whole clip; a still ignores them). `scrims` run the
whole clip. The worker bakes the words into a copy of the take in one free
encode, sound untouched; `view_take` with `scene_id` shows it as a contact
sheet. `draft` and `copy_to` are still-only, and the proof check applies to
static ad shots only, so a clip's words are yours to keep true. The flow
for a video ad is in `lotgen-lot` (words on a clip).

## Fonts

Only the shipped set draws (about a hundred open-licence families, grouped by
kind). Reach for these first; they are a judgement call on widely used
marketing faces, not a measured ranking:

| Family | Use it for |
|---|---|
| Inter | body copy, prices, legal, reviews |
| Montserrat | bold geometric headline |
| Poppins | friendly headline and buttons |
| Plus Jakarta Sans | modern headline, apps and wellness |
| Bebas Neue | condensed sale or offer headline |
| Anton | heavy price or percent off |
| Oswald | versatile condensed, fitness and outdoor |
| Archivo Black | punchy headline and badge |
| Playfair Display | editorial: beauty, jewellery, food |
| DM Serif Display | premium and gift |
| Lora | testimonials |
| Caveat | handwritten UGC note |
| Permanent Marker | marker callout |
| Dancing Script | script accent, a word or two |

Pairings that hold (display face for the headline, Inter for the rest unless
noted): Montserrat or Poppins with Inter for most products; Bebas Neue or
Anton with Inter for a sale; Oswald with Inter for fitness and outdoor;
Playfair Display or DM Serif Display with Inter, or with Lora for a review,
for beauty, food and gifts; Caveat or Permanent Marker as the one accent on a
UGC-style ad, never for the price or the legal line. A script face carries a
word or two, not a sentence.

**The brand's own faces:** `save_brand_kit` with `fonts` `{heading, body}`,
exact family names from the shipped set (others are refused). The text
model uses them when they are set; use them yourself when you write layers.
