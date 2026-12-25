# Video ad templates

The template library holds video ads too. A video template is a shot list
rather than a layout: a few **beats**, each one shot of the ad (a hook, the
product, a demo, a call to action), each with its own length. A lot made from
one is an ordinary video lot with one shot per beat, so everything in
`lotgen-lot` applies once it is built. Nothing here is a static ad: no proof
checks, no baked copy, no hand-off sheet.

## Finding them

`list_static_templates` with `format` video (or all; the default is still
pictures only). Two kinds come back:

- **Built-ins** (`source` lotgen, id `<studio>:<id>`, for example
  `marketing:ugc` or `ugc:testimonial`): every Marketing Studio ad format, UGC
  script structure, faceless and explainer structure. These are not saved
  templates. Start one in its own studio with the part after the colon:
  `marketing:ugc` is `format` ugc on `plan_ad`, `create_ad_lot` or
  `run_marketing_recipe`; a `ugc:` id is a structure for `plan_ugc` or
  `run_ugc_recipe`; faceless and explainer ids are structures for their own
  planners. Never pass a built-in id as `template_id`.
- **Saved video templates** (`source` workspace or shared): each lists its
  `beats`, its running time (`runtime_sec`), whether it needs a person on
  camera (`needs_avatar`), whether any beat speaks (`wants_audio`) and its
  aspects.

`view_static_template` shows a saved video template's example when it has a
picture, and its facts alone when it has none or the example is a clip.

## Making a lot from a saved one

`plan_ad` to see the plan first, or `create_ad_lot` / `run_marketing_recipe`
to build it, with the template's id as `template_id` **instead of** `format`
(both together is refused). `run_recipe_batch` takes it too, for a range of
products. The lot gets one shot per beat at that beat's seconds;
`target_duration_sec` is ignored, and the aspect defaults to the template's
first. `plan_static_ads` refuses a video template by name.

A template whose beats include `to_camera` needs a person: pass one the way
`lotgen-lot` describes for a UGC lot. A beat that `speaks` needs lines and a
voice (`lotgen-script`, `lotgen-voice`).

## Copying a video ad (Mimic for video)

Same job as for a still, and also yours: LOTGEN has no writer for it.

1. **Watch the ad.** A clip in the swipe file: start with `list_swipes`,
   its `swipe_id` and `by` shots. LOTGEN finds where the clip cuts and
   returns one frame per beat with the seconds of each shot and each beat
   (shots grouped to 4 s or more, at most 12): your draft of the beats.
   Without `by`, it returns a contact sheet of frames and the second each one
   shows. Any other clip (an asset, or a take): `view_take`. Both take
   `frames` (1 to 9) for a denser sheet and `at_sec` for one exact frame, so
   look again around every cut you are unsure of rather than guessing. Note
   each cut: what the shot shows, how long it holds, whether someone talks to
   camera, whether it is a still.
2. **Write one beat per shot**, at most 12:
   - `role`: hook, product, demo, detail, lifestyle, testimonial or cta.
   - `prompt`: what the shot shows, with these slots for what changes:
     `{product}`, `{summary}`, `{feature}`, `{avatar}`, `{tone}`, `{price}`.
     No other braces, and no `[BRACKETS]`: a bracket would reach the model as
     written.
   - `seconds`: 4 to 15. `kind`: video, or image for a held still.
   - `speaks` for a beat with lines, `to_camera` when the person addresses the
     viewer, `continuity` none to cut clean instead of continuing from the
     previous shot's last frame (the default).
   - **Keep none of the source ad's brand, product, words or claims.** The
     beat says what kind of shot it is, not what that brand said.
3. **Save**: `save_static_template` with `format` video, `name`, `category`,
   `purpose`, `beats`, `aspect_ratios` (9:16, 1:1 or 16:9; default 9:16),
   `origin`, and optionally the ad as its example: `swipe_id` of a clip swipe,
   `asset_id` of a clip, or `image_url`, with `link_only` for a Foreplay ad
   as in SKILL.md section 9.
4. **Sharing follows the still rule.** `origin` other is shown to every
   workspace while `share_imported_templates` is on; own never leaves; a
   linked template is never shared. Tell the person when it will be shared.
5. **Check it**: `list_static_templates` with `format` video, then `plan_ad`
   with its `template_id` and read the shots back before building.

To change a saved video template, `save_static_template` with its
`template_id` and the whole new `beats` list (plus any of `name`, `purpose`,
`category`, `origin`, `aspect_ratios`); the example and the format cannot
change. `retire_static_template` retires it. Lots already made from it keep
their shots either way.
