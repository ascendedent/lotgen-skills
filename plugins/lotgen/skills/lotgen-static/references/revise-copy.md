# Revising one static ad's copy after the lot exists

The person wants different words on one ad that is already built: a new
headline, another review, a softer offer line. There is no tool for this, and
there does not need to be: the copy is part of the shot's prompt. What matters
is that the new words pass the same proof checks the build ran, and **nothing
on the server checks them when you save a shot**. `update_scene` takes any
prompt. This procedure is the guard.

## 1. Read the shot

`get_project` on the lot. For the shot you are changing, take its prompt, its
aspect, its `updated_at` and its `static_ad`: the template it was built from
(`template`, the id `plan_static_ads` takes), the angle and trigger, and the
`headline` and `primary_text` on the hand-off sheet. A shot whose `static_ad`
is null is not a static ad, and this procedure does not apply to it.

The prompt has two parts:

- **The frame**: the first paragraph, up to the first blank line. LOTGEN wrote
  it at build time: "Images 1 and 2 show the exact ...", the product's look
  lock, "The last image is a LAYOUT reference only ...", "Print only the
  text written in double quotes ...". Never edit it; it is what tells the
  model which picture is the product and which is the layout.

This procedure is for a baked ad. On an editable ad the words are layers:
change them with `set_text_overlay` (`references/text-layers.md`), with no
new render.
- **The copy**: everything after that blank line. This is the part you wrote,
  and the only part you change.

Lots built since 2026-12-18 always have a one-paragraph frame. In an older
lot the frame can run past the first blank line when the product's look lock
had one: there, split where the "Print only the text written in double
quotes" sentence ends.

## 2. Check the new copy

Write the new copy under the same rules as the first time (SKILL.md, section
4): printed words in straight double quotes, every slot filled, nothing the
product cannot prove.

Then `plan_static_ads` with the product's `product_id` and one row: the
template (the shot's `static_ad` template), the shot's aspect, and `prompt`
set to **the new copy only**, without the frame. The brief must come back with an empty `prompt_problems` list.
These are the same checks `create_static_ad_lot` runs, so an empty list here
means the build would have accepted it.

If the new copy needs proof the product lacks (a review, a count, an outlet),
the fix is `set_product_ad_proof` with real proof from the person, then check
again. Never loosen the copy's meaning to slip past a check while keeping the
claim.

## 3. Save

`update_scene` with:

- `prompt`: the frame paragraph, unchanged, then a blank line, then the new
  copy (frame + `\n\n` + copy);
- `if_unmodified_since`: the `updated_at` you read in step 1, so a peer's edit
  in between is refused rather than overwritten.

## 4. Render

`render_scene` on the shot, with `dry_run` first if the person has not seen the
price, then `show_takes`, `view_take` to read every word on the new take,
and `select_variant` to keep it. The old takes stay on the shot.

## What this cannot change

The `headline` and `primary_text` that go on the hand-off sheet (the Meta copy
beside the image) are set when the lot is built, and no tool changes them
afterwards. If the person wants those changed, say so plainly and give them
the new lines to paste into the ad manager themselves; do not claim the sheet
was updated, and do not invent a field to pass.
