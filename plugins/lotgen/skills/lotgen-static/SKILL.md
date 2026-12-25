---
name: lotgen-static
description: >
  Static ads in LOTGEN: single images with the copy printed on them, in batches of template
  x angle x size, from 40 proven layouts or one you copy from a competitor's ad. "Make
  static ads for this product", "ten Meta image ads", "copy this ad's layout". For video
  ads use lotgen-lot. Use when the user wants image ads, Meta statics, testimonial cards,
  us-vs-them or offer graphics, a layout made from a swipe, a competitor's ad kept in the
  swipe file ("save this ad", "add to our swipes", a Foreplay ad), or a hand-off sheet of
  finished images for a media buyer. Every review, number, rating and outlet on the image comes from
  what the product can prove, or the lot is refused. Planning and building are free; only
  render_scene spends.
---

# Static ads

A static ad is one picture with its words baked in: a headline, a review, an
offer, a comparison. LOTGEN keeps a library of layouts (templates), keeps what
the product can honestly print (its ad proof), checks every prompt against
that proof, and renders the batch as an ordinary lot of image shots.

**LOTGEN writes no copy.** It hands you the template, the product's facts and
the rules; you write one prompt per ad. It then refuses any prompt that prints
something the product cannot prove.

The run, in order:

1. **Product, proof and angles**: `get_product`, then `set_product_ad_proof`
   if the templates you want need proof the product does not have yet, or
   the product has no numbered angles and triggers.
2. **Pick layouts**: `list_static_templates`, `view_static_template`.
3. **Plan**: `plan_static_ads` with your rows. Free.
4. **Write the prompts**, one per row and angle, and check them by passing
   them back to `plan_static_ads` as each row's `prompt`.
5. **Build**: `create_static_ad_lot`. Free. Nothing renders.
6. **Render**: `render_scene` per shot with its `variants`, after a
   `dry_run` the person has seen.
7. **Keep**: `show_takes`, `select_variant`, `edit_still` for small fixes.
8. **Hand off**: `static_ad_handoff`, then `export_to_drive`.

---

## 1. The product, and what it can prove

`list_products` or `get_product`. A static ad needs a saved product with photos:
the product photos (and the brand kit's logo) go on every shot as references.
No product yet: `lotgen-product` makes one from a page or photos.

`get_product` shows two fields this skill lives on:

- **`look_lock`**: one or two sentences of the item's exact appearance (shape,
  colours, label, finish). LOTGEN sends it with every static ad of the
  product, so you do not restate the look in your prompts.
- **`ad_proof`**: the evidence an ad may print.
  - `reviews`: real customer reviews, word for word, with `name`, `source`,
    `url` and `rating` where known.
  - `offers`: a live offer (`claim`) and its `terms`.
  - `counts`: `review_count`, `average_rating`, `customer_count`.
  - `press`: `outlet`, the article `url`, and a `quote` if there is one.

Fill them with `set_product_ad_proof`, only from what the person gave you or
what the product page actually shows. **It replaces the whole `ad_proof`**:
read `get_product` first and send back everything that was there plus your
additions, or you delete the reviews someone else stored.

### Never invent proof

This is the rule the whole studio is built around:

- Never invent a review, a reviewer's name, a star rating, a review count, a
  customer count, a press outlet, a statistic, a price or a discount.
- Never "tidy" a review. A quote is printed word for word, or it is not a
  quote. Trim to a shorter stretch of the same words if it is too long.
- A count that is "about" true is not true. "Over 10,000 customers" needs a
  `customer_count` of 10,000 or more stored on the product.
- If the person asks you to make up reviews or numbers "for now" or "as
  placeholders", say no and say why: a placeholder that renders is an ad that
  can ship. Offer a template that needs no proof instead.

The server holds part of this (section 5), but not all of it. The rest is on you.

---

## 2. Choosing layouts

`list_static_templates` returns the picture library (pass `format` video for
video ad templates: `references/video-templates.md`): `t1` to `t40` built in,
the workspace's own templates, and templates other workspaces made from other
brands' ads (`source: shared`). Filter with `category`: `direct`,
`social-proof`, `editorial`, `ugc`.

Each template lists its slots, its aspects (4:5, 9:16, 1:1), whether it needs
product photos, a person or a scene, and **`requires`**: the proof it prints.
Pick from what the product has. A template whose `requires` the product
cannot meet is refused at build, so do not plan around it.

`view_static_template` shows one template's example picture with its full
prompt template. Use it to choose, and to show the person what a layout looks
like before you commit to it.

**The 40 built-in examples are real brands' ads.** They are layout
references, nothing else: never copy their words, products, logos, colours or
claims. On a baked ad LOTGEN sends the example as the last reference on each
shot and tells the model to take only its composition and type hierarchy. An
editable ad sends a **clean** copy instead: the example with every word, mark,
logo and label removed and each product a plain grey block for the real one
(the full example put its brand on the product's own label in two FLUX.2
runs, 2026-12-20). 38 built-ins have one; t23 and t33 are words by design
and send none, and so do the workspace's own templates.

### Which built-ins need proof

| Needs | Templates |
|---|---|
| Nothing stored (facts, price, features are enough) | t1, t2, t4, t5, t7, t8, t12, t13, t14, t18, t20, t21, t22, t23, t25, t26, t28, t30, t31, t32, t34, t35, t36, t37, t39, t40 |
| A real review | t3, t6, t9, t11, t15, t17, t19, t24, t29, t38 |
| A review and a review count | t16 |
| An average rating and a review count | t27 |
| A press mention with its URL | t10, t33 |

The table is the library as of the day this was written. `list_static_templates`
is the live answer, and the workspace's own templates are only there.

### Layouts that need extra care

Some layout names describe a format, not a permission:

- **"Faux" social proof and press (t24, t33), comment screenshots (t15, t29).**
  The *look* is a comment or a news clipping. The *words* must still be a
  stored review or a stored press mention. Never invent a username, a handle,
  a like count or a headline from a real outlet. A reviewer's name comes from
  the review's `name` or is left off.
- **Us vs them (t7, t25, t31).** Say what is true of this product; keep "them"
  generic ("the usual kind", "most lights"). Never name a competitor or give
  it a number the person cannot source.
- **Before and after (t8, t36).** Meta restricts before-and-after pictures
  for health, weight and appearance products. Ask before using them there.
- **Advertorial (t20).** It must not pass for a real publication's page: no
  real masthead, no outlet's name unless it is stored press.
- **Offer layouts (t2, t37).** The discount and terms come from
  `ad_proof.offers` or the product's price. An offer that has ended is removed
  from `ad_proof`, not left on the product to be printed.

---

## 3. Plan the batch

`plan_static_ads` takes the product and up to 40 rows. A row is:

- `template`: `t5` (or `5`), or a workspace template's id.
- `aspect`: 4:5 (the default), 9:16 or 1:1.
- `variants`: 1 to 4 takes per ad.
- `angles`: up to 8 reasons to buy, each `{n, text}` from the product's
  stored angles (below). One ad per angle.
- `trigger`: an optional psychological lever (`{n, text}`): a situation, a
  feeling, a social pressure.
- `direction`: free notes for that row ("dark kitchen, night", "for dads").

Also `provider` and `model`. With none, the default is Nano Banana. The model
must take at least two references, a product photo and the layout (one, when
no row of an editable batch has a clean layout to send), or the build is
refused with that reason; Nano Banana and GPT Image take enough.
When room is short the layout always goes, then product photos, and the logo
only if a photo still fits beside it.

The plan returns, free: the product's facts, look lock and ad proof; the
brand's name, tone and colours and whether it has a logo; each row's full
template and slots; the writing rules; per angle, `missing_proof` (what this
template needs that the product lacks); and the price (`estimate_usd`, or
unknown for a model with no published rate).

A row with `missing_proof` is either fixed now (`set_product_ad_proof` with
real proof the person gives you) or dropped. Do not write around it.

### Angles and triggers live on the product

An **angle** is a reason to buy ("never caught in the dark again"). A
**trigger** is the moment or feeling that makes the product relevant (the
power going out during a storm). They are reasons, not claims: "9 out of 10
users" is a claim and needs proof.

Number them once, on the product, and every lot uses the same numbers: A3
means the same thing in every lot and in every file name.

1. `get_product` and read what `ad_angles` already holds.
2. Research, or take what the person gives you: reviews, forum threads,
   search results, the product page. LOTGEN generates no angles; you write
   them. Each angle gets its `text`, an `awareness` stage if you can tell
   (unaware, problem aware, solution aware, product aware, most aware, written
   with underscores in the field) and its `sources` (`url`, and the `quote`
   that made you write it). Each trigger gets its `text` and a `kind`
   (situational, biological, emotional, social).
3. Save with `set_product_ad_proof` and `ad_angles` (`angles`, `triggers`).
   It replaces the whole value and every number must be unique: send back
   everything that was there plus the new ones.
4. In rows, pass the stored `{n, text}` as each row's angle and trigger,
   exactly as stored.

Never renumber or rewrite an angle that ads were already made from: its
number is in their file names and hand-off rows. A new idea gets the next
free number.

---

## 4. Write the prompts

One prompt per row and angle. Start from the template's prompt and fill every
`[SLOT]`: a bracket in capitals left in the prompt is refused. Drop the
template's closing "Aspect ratios: 4:5, 9:16, 1:1." sentence, because the row
sets the aspect.

**The printed words go inside straight double quotes (`"`), spelled exactly.**
The model is told to print only the text in straight double quotes and nothing
else, and the server finds the printed text the same way. So:

- Words outside quotes are direction, not copy: they never appear on the ad.
- Curly double quotes (`“ ”`) anywhere in a prompt are refused: the checks
  read straight quotes only. Use `"` only.
- Dashes and headline length are the person's call. As craft, a headline
  that reads at a glance (often under about 10 words) and a comma or period
  where a dash would go tend to read better on a feed; follow the person's
  style when they have one.
- Do not describe the product's look. LOTGEN's frame already names the
  product photos and the look lock, and a second description competes with
  the photos.
- Keep the template's composition sentences. They are what makes the layout
  come back.
- A slot with nothing true behind it gets rewritten into something true, or
  you use another template.

With each prompt write the Meta copy that goes beside the ad: `headline` (the
ad's headline field) and `primary_text` (the text above the image). These go
on the hand-off sheet. They are not printed on the image unless your prompt
quotes them. The same honesty rules apply to them, and nothing checks them.

**Check before you build.** Put each draft in its row's `prompt` and call
`plan_static_ads` again. Each brief comes back with `prompt_problems`: the
exact reasons that prompt would be refused. Fix until every list is empty.
Show the person the prompts and headlines before building; they usually want
to change words.

---

## 5. What the server refuses

`create_static_ad_lot` is refused whole, nothing written, when any row:

- uses a template whose `requires` the product cannot meet;
- prints a number (inside the quotes) that is in none of the product's facts,
  price, features, look lock or ad proof (a clock time is not a claim; commas
  are ignored, so "10,000" matches 10000);
- is a review template that does not quote at least five consecutive words of
  a stored review, in quotes, as written;
- still has a template slot in it (`[YOUR HEADLINE]`, `[BENEFIT 1-5]`);
- has curly double quotes anywhere in its prompt.

`plan_static_ads` runs the same checks.

The refusal names each row and its reason. Fix those rows and send the whole
call again.

What the server cannot check, and you must: invented names, outlets named in
words without a number, a made-up claim with no digit in it ("doctor
recommended", "the brightest on the market"), and the `primary_text` beside
the image.

---

## 6. Build and render

**Baked or editable.** By default the image model paints the words (baked).
With `text_mode` editable it paints a clean picture and the words become
layers you can change for free, in the brand's fonts, and carry to other
sizes. For an editable batch, the fonts, and the layer rules, read
`references/text-layers.md` before building. The layers' words go through
the same proof checks as the prompt.

`create_static_ad_lot{product_id, name?, rows, provider?, model?,
resolution?, product_asset_ids?, client_tag?}`. One row is one ad: one
template with ONE `angle`. A template used for three angles is three rows.
Each row takes the `prompt`, `headline` and `primary_text` you wrote.

`product_asset_ids` picks which library photos go in. Without it LOTGEN takes
the best ones the model has room for after the logo and the layout.

It answers with the lot, its shots, how many product photos went in, a
`render` list of each shot and its variants, and `estimate_usd`. **Nothing
has rendered.**

Then, with the person's OK on the number:

- Set a cap on the lot with `update_lot` (`spend_cap_usd`) if the batch is
  large. The server enforces it on every render.
- Price each shot first: `render_scene` with `dry_run`.
- Render: `render_scene` per shot with that shot's `variants`. (`render_project`
  renders one take per shot and ignores the variants.)
- `show_takes` with the returned `job_ids` so the person sees the takes, then
  `wait_for_jobs`.

`lotgen-cost` covers quoting, caps and stopping a render.

---

## 7. Keep, fix, other sizes

- **Look at every take** (`view_take`) before calling it done. Check the
  printed words letter by letter against your quotes: image models misspell,
  drop a word or add one. Check the product against its photos.
- **Keep one per ad**: `select_variant`. The hand-off lists only kept takes.
- **Small fixes** (a misspelt word, a stray mark, a colour): `edit_still`
  with a retoucher's sentence. It lands as a new take on the same shot.
- **New copy on one ad** (another headline, review or offer line): read
  `references/revise-copy.md` first. The shot's prompt is LOTGEN's frame plus
  your copy; only the copy changes, it is re-checked with `plan_static_ads`
  because `update_scene` checks nothing, and then the shot renders again.
- **Another size**: add a row at that aspect and render it. Baked copy is laid
  out for its frame, so a crop cuts it. `reframe_project` crops stills for
  free, but only use it when the layout has empty margin where the crop
  falls. `reframe_take` works on clips only.

- **A finished ad taken apart**, to move it into a design tool or reuse its
  background: `edit_still` with `tier: layerize`, or `tier: layerize_text` to
  get the words back as text.

`lotgen-post` covers `edit_still` and the other passes.

---

## 8. Hand off

`static_ad_handoff{project_id, code?}` returns one row per kept ad: the file
name in the Static Ad Studio pattern
(`CODE_static_T05-bullet-points_A2_TR1_4x5_nano_<run>-3.png`), template,
angle, trigger, aspect, model, headline and primary text, as rows, a CSV and a
markdown table. `code` is the brand or product code at the front of each name
(default: the lot name). The number at the end is the shot's place in the lot
and the extension is the real file's, so a PNG take is `.png`. Ads with no
kept take are counted, not listed: say how many.

The files, two ways:

- **`export_project`**: the lot's export names each kept static ad with that
  same upload name and adds `static-ads.csv` (the hand-off's CSV) when any ad
  is kept. Use this when the files go to an ad manager's bulk upload.
- **`export_to_drive`**: sends the kept files to the workspace's Drive
  (`lotgen-assets` covers Drive) under the same upload names, with
  `static-ads.csv` at the lot folder's root. That holds for the default
  (mounted) and all-takes modes; if you pass your own file names, yours win
  and no CSV is added.

Give the person the markdown table in the chat as well.

LOTGEN stops here: it does not upload to Meta or launch anything.

---

## 9. Copying a layout (Mimic)

The person drops in an ad they like, theirs or a competitor's, and wants that
layout. You do the Mimic:

1. Look at the ad (`view_take` if it is already an asset, `list_swipes`
   with its `swipe_id` if it is in the swipe file, or the picture in the
   chat).
2. Write its layout as a prompt template: composition, where each text block
   sits, type sizes and weights relative to each other, background, product
   placement. Every word, product, colour and claim that will change becomes a
   `[SLOT NAME]`. **Keep none of the source ad's brand, product, words,
   claims or logo.**
3. `save_static_template` with `name`, `category`, `purpose`,
   `prompt_template`, `placeholders` (the slot names), `aspect_ratios`, the
   flags (`needs_product_images`, `supports_avatar`, `supports_scenery`),
   `requires` if it prints reviews, a rating, a count or press, and the ad
   itself as `image_url` (a web address), `asset_id` (a file already in
   LOTGEN; a file on the person's machine goes up with `upload_references`
   first) or `swipe_id` (a picture in the swipe file, section 10). It becomes
   the template's example and the layout reference on every baked ad made
   from it. An editable ad from it sends no layout picture: only the
   built-ins ship a clean copy.
   A stored swipe is copied, so the template outlives the swipe; a linked
   swipe makes a linked template. A clip swipe cannot be an example.

   **From a swipe-file service.** Saving normally stores the picture in
   LOTGEN, and Foreplay's terms keep its media at Foreplay's own URLs. So
   for an ad found in **Foreplay** (through Foreplay's own MCP server,
   connected beside LOTGEN's), keep it as a link: `save_swipe` with
   `link_only` true, the ad's image URL as `media_url`, `origin` foreplay and
   Foreplay's ad id as `vendor_id`, then `save_static_template` with that
   `swipe_id`. The ad stays in the swipe file for later too. (Passing the
   image URL straight to `save_static_template` with `link_only` true also
   works, without the swipe.) LOTGEN checks the picture once, keeps only the
   link, reads it whenever it is shown or an ad renders, and never stores it.
   A linked template is never shared with other workspaces. Never download a
   Foreplay picture and pass it as `asset_id`, and never save one without
   `link_only`.

   Links expire. If a render fails saying the template's linked layout could
   not be read, nothing was sent to the model: get a fresh image URL for the
   same ad from Foreplay and save the swipe and the template again.

   **Gethookd has no path yet.** Do not save a Gethookd ad as a swipe or a
   template, linked or copied, unless the person confirms the picture is
   their own upload of the ad.
4. **`origin` is required, and it decides sharing:**
   - `other`: another brand's ad (a competitor's, a swipe). Shown to every
     LOTGEN workspace in the shared library while this workspace's
     `share_imported_templates` setting is on, which it is by default.
     A linked (`link_only`) template is the exception: never shared.
   - `own`: made from this workspace's own brand or product. Never leaves
     the workspace.

   Ask the person which it is when you cannot tell, and tell them when an
   `other` template will be shared. To stop sharing all of them at once:
   `update_workspace` with `share_imported_templates` false.
5. `view_static_template` on the new id to check it, then use it in a row
   like any template.

**Editing a template.** `save_static_template` with the template's
`template_id` and only the fields that change: `prompt_template` and
`placeholders` together, `name`, `purpose`, `category`, `origin`,
`aspect_ratios`. Only this workspace's own templates can be edited; a
built-in, another workspace's or a retired one comes back as not found. The
example picture, `image_url`, `asset_id`, `swipe_id`, `source_url` and
`link_only` cannot change: a different ad is a new template (so an expired
Foreplay link means a new template, as above). Changing `origin` changes
whether it is shared: say so.

`retire_static_template` removes one of this workspace's templates from its
library and from the shared one. Ads already made from a template keep their
shots after an edit or a retire.

---

## 10. The swipe file

A swipe is a competitor's ad kept as raw material: a picture or a clip, with
what was seen around it. It stays in this workspace and is never shown to
another one, whatever the sharing setting. A swipe is not a template; section
9 turns a picture swipe into one.

- **Keep one**: `save_swipe` with `media_url` (the ad's picture or clip
  itself, not the page; up to 64 MB), and what you saw around it:
  `source_url` (the page or ad library entry), `advertiser`, `platform`,
  `ad_copy` (the post's words exactly as shown), and when known `ad_status`,
  `started_running`, `ad_platforms`, `landing_url`, `headline`. `origin`
  says where it came from: url, upload, extension, foreplay. Foreplay swipes
  are always `link_only` (section 9). File it into boards with `board_names`
  (a new name makes the board) or `board_ids`.
- **Browse**: `list_swipes`, newest first, filtered by `kind` (image or
  clip) or `board` (an id from the list's `boards`). With `swipe_id` it
  shows that picture, or a clip's frames as a contact sheet, so you can read
  the layout.
- **The community library**: `list_swipes` with `community` true reads ads
  people saved with the Ad Swipe browser extension, shared with every LOTGEN
  workspace (`query`, `ads_only`, `before` for the next page). Keep one with
  `save_swipe` and only its `community_swipe_id`: the file is copied into
  this workspace's swipe file.
- **Remove**: `delete_swipe`. Templates made from a stored swipe keep their
  own copy.
- **Breakdowns**: `draft_lines` with a `swipe_id` (instead of a lot) breaks a
  saved ad down on the workspace's Google key: the evidence word for word
  (what is said, the on-screen text, a shot log), then an analysis (audience,
  awareness, hook, why it works, what can be adapted and what will not
  translate) and a draft template: `beats` for a clip, a `layout` for a
  picture, already in `save_static_template`'s shape. It spends (cents; a
  clip takes up to five minutes; `dry_run` for the quote, and ask first). It
  comes back as the swipe's `breakdown` on `list_swipes` with its
  `swipe_id`. The draft template is a start: read its beats against the
  contact sheet, or its layout against the picture, and take out anything of
  the source brand before saving it. `update_workspace` with
  `auto_breakdown` true breaks down every new swipe, about $0.02 an ad, held
  to the spend cap; it is off by default and it spends, so ask the person
  before turning it on.

A clip swipe cannot be a still template's example. It can be the example of
a **video** template: `references/video-templates.md` covers finding, saving
and building from video templates.

The ad copy in a swipe is someone else's words. Never print it, or a close
paraphrase, on this workspace's ads.

---

## Before you say it is done

- [ ] Every review, count, rating, outlet, price and offer on every image is
      in the product's stored data, and the person supplied or approved it.
- [ ] Every brief's `prompt_problems` came back empty before the build.
- [ ] Printed text is in straight double quotes.
- [ ] Each take was looked at, its words read letter by letter.
- [ ] One take kept per ad; the hand-off names how many have none.
- [ ] A template saved from another brand's ad: the person knows it is shared.
