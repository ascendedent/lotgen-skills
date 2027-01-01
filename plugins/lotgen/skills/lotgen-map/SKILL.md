---
name: lotgen-map
description: >
  Maps in LOTGEN: one still that holds a room, a product or a person as numbered views so
  it stays the same from shot to shot. "Make a location map", "a character sheet", "the
  room keeps changing". For a single reference picture use lotgen-refs. Use when the user
  says "make a location map", "make a product map", "make a character map", "a character
  sheet", "an avatar map", "a turnaround of the product", "a turnaround of her", "a sheet
  of every angle", "the room keeps changing", "the product looks different in every shot",
  "the label moved", "her outfit changed", "the back of his head is wrong", "she never
  makes the face the script asks for", "use our product sheet", "use this character
  sheet", "number the angles", "show it open in this shot", or has several shots in one
  room, of one item or with one person. Planning is free; a map costs one still per try.
---

# Maps: the room and the product, numbered

A video model is handed a few pictures and a sentence. If the pictures are
three unrelated photos, it averages them, and the room or the product drifts
from shot to shot: the window moves, the cabinets change, the label slides to
the other side, the bag comes back a different green. Editors fix this by
hand with a **map**: one picture holding every view of one thing, each view
numbered, so a shot can say "this is view 4".

LOTGEN makes three kinds:

| | Location map | Product map | Character map |
|---|---|---|---|
| What it holds | One room | One saved product | One person |
| Drawn from | Your words (`room`) | The product's own photos, plus your words | Your words (`person`, `wardrobe`), plus a creator's face if you give one |
| Bands | Lighting (`lighting_states`: "lights on", "lights off") | State (`states`: "closed", "open", "in use") | Two fixed rows: full-length `views` on top, `expressions` below |
| Where it lives | The workspace, cast with `cast_location` | The product, filed with `save_product_map` | The workspace, as the creator, cast with `save_character_map` |
| How a lot gets it | `location_asset_id` on the pack | Automatically, from the product, first in the pack | `creator_asset_id`, exactly as any creator |
| How a shot names its view | `location_angle`, `lighting_state` | `product_angle`, `product_state` | It does not: the sheet has no numbers. The shot says the expression in words |
| The sentence the model reads | That the map is the layout to build the room from, never a picture behind the person, then "The closest panel to this shot's view is angle 4 of the location map, lights off" | "The product is angle 3 of the product map, open." | "1. the person: character sheet", then that the sheet is one person who appears once |

The location and product maps are a single still: title across the top
("BEDROOM LOCATION MAP", "TRAIL PACK PRODUCT MAP"), a grid of numbered
panels with a short label under each number, up to 16 views, up to 3 bands
with the same numbers in each band, and at most 24 panels in all. Ask for
more and the plan refuses with the arithmetic before anything is made. The
character map is different on purpose, and has its own section below.

---

## THE ONE RULE: A NUMBER ONLY MEANS SOMETHING BESIDE ITS MAP

The angle sentence is written into a shot's prompt ONLY when that map is
among the pictures actually sent. If it isn't, the prompt doesn't say "angle
4", because the model would go looking for a picture it never got. So:

- A shot that opens on a frame (a chained clip, `set_start_frame`) drops its
  references on most models, and the map with them. Do the map's work on the
  STILLS (the opening frames, the keyframes), then animate the stills.
- A model's reference cap counts the map. Nano Banana takes three: the person,
  the product map and the room, in that order. That is why both maps rank
  high: person, product map, location map, packshot, the rest, the logo last.
- Read the dry run's `composed_prompt` (or `get_project`'s) before rendering.
  If the angle sentence is not at the end, the map is not on the shot.

## A MAP IS SHOWN, APPROVED, THEN LEFT ALONE

A map is the one picture every later shot copies, so a person decides it,
not a loop. One ad once made 40 map lots in 19 hours: the same endcap five
times, each person's sheet three or four times, and maps edited into other
states. Every retry cost a still and an editor's time, and none of it was
asked for.

- **Show, then ask.** After each render, `view_take` it, say what holds and
  what drifted panel by panel, and ask the person: file it, try again, or
  change the brief. Never re-roll, edit or rebuild a map without their yes,
  and name the price of a retry when you ask.
- **Never edit a map into a different state.** A map relit (a power cut,
  night), an outfit changed, a prop removed or a style changed is not the
  same map any more. Do not run `edit_still` or a new prompt over a filed or
  approved map to get there. Either it is a NEW map (its own brief, its own
  approval; the same room in a power cut is two maps) or it is the shot's
  job: say it in that shot's prompt ("the lights are out", "she has taken
  her gloves off") and keep the map as it is.
- **One style per map, and per ad.** A photoreal sheet stays photoreal. A
  switch midway ("a painterly 3D animated turnaround") is a different map
  for a different ad, and the person decides it before anything renders.
- **Small fixes are words, not renders.** A drifted panel the shots do not
  use, a label a shot never shows: note it and use the panels that hold.
  Re-render only when a panel the shots need is wrong, and only on a yes.

---

## A PRODUCT MAP

Use it when the same item appears in more than one shot, or when one shot
has to show a particular side, the label or the item open.

1. **The product, with photos.** `list_products` or `save_product`. The map
   is drawn FROM its photos, so it needs at least one: `add_product_images`
   for public URLs, `upload_product_assets` for files on your machine or
   attached to the chat (`lotgen-assets`, FILES ON THIS MACHINE).
   `get_product` lists what is there. A product with no photos is refused,
   because the model would draw a plausible item that isn't theirs.
2. **Plan it, free.** `plan_product_map` with the `product_id`. It returns the
   sheet's prompt, its numbered panels, which photos it would be drawn from
   (`drawn_from`) and the price.
   - `product`: the item in full, the way a person describing it over the
     phone would: kind and size, materials and colours, the label and where
     it sits, the parts that move. It defaults to the product's saved name
     and summary; write your own when the summary is sales copy ("the last
     bag you'll ever need") rather than a description. Name the features
     that tell THIS design from an older one or a look-alike ("the logo
     top left, not centred; one square button under it"): those are what
     you check the render against.
   - `angles`: the views your shots need, in order. Omit them for an
     eight-view turnaround: front, back, left, right, top down,
     three-quarter, the label close up, held in a hand for scale. List only
     the views you'll use: fewer panels are bigger panels. **In a view where
     something opens, folds or hangs, say where each moving part sits** (a
     label holds 160 characters): *"Top flap open and folded back, both side
     straps hanging down in front, inner pocket showing"*. A moving part in
     one view is what the default model gets wrong.
   - `states`: bands for an item that changes ("closed", "open", "in use").
     One state describes the whole sheet.
   - `product_asset_ids`: which photos to draw from. The default model
     (GPT Image 2.6 Sunburst) takes ten; Nano Banana takes three, so there it gets the
     existing product map, then packshots, then the rest. Pick the clearest
     and most different views (front, back, each edge, a detail) over
     near-identical packshots, and no photo under 256 pixels on a side.
     Only photos of the current design: never an older map sheet, a
     comparison board or a picture of an earlier version, which the new map
     would copy.
3. **Build and render it.** `create_product_map` with the same fields, then
   `render_project`. Then LOOK at it with `view_take`: is every panel the
   same item as the photos (shape, colour, label text, logo position), and
   are the numbers legible? **Count the parts in every view:** the slip to
   expect from the default model is one moving part missing or misplaced in
   one view (a strap, a flap, a clip). Check each distinguishing feature you named in
   `product`, panel by panel, and show the person the map before filing it.
   A map that redesigns the product is worse than no map: once filed, every
   lot built from the product copies it (`lotgen-troubleshoot`, THE WRONG
   DESIGN ON EVERY LOT). If a panel the shots need is wrong, say which and
   ask before a retry, or narrow `angles` (A MAP IS SHOWN, APPROVED, THEN
   LEFT ALONE, above).
4. **File the winner on the product, once.** Only the render the person
   approved: each filing adds a new picture to the product, so never file
   drafts or the same render twice. `save_product_map` with the take's
   `asset_id` and the `product_id`, and `replace: true` when it is better than
   the product's old map, so the new one leads alone on a model that takes a
   single reference. It answers with the `product_asset_id` of the copy now in the
   product's library; deleting the map lot does not take it away. With
   `replace`, the old maps come off the product and are listed in `removed`
   (the files stay, and so do lots that carry them). Without it, the old maps
   stay tagged and are listed in `other_product_maps`.
5. **Use it.** Every lot built from the product AFTER this carries the map
   first (after a person): `create_ugc_lot`, `create_ad_lot` and the recipes
   pick it by default. Lots already built keep their packs; to add the map
   to one, `create_ref_pack` with the map's id in `asset_ids` and
   `apply_ref_pack`.
6. **Name each shot's view.** `update_scene` with `product_angle: 3` and,
   for a banded sheet, `product_state: "open"`. Only on a NUMBERED sheet:
   an uploaded product map with no numbers gives the sentence nothing to
   point at, so leave the angle off and let the picture do the work.

An existing product sheet (a photographer's turnaround, a manufacturer's
spec sheet) is a product map too. Upload it with `upload_product_assets`
with its `role` set to product map (a role is required on every file) (an attached sheet is already at
`/mnt/user-data/uploads/`), or tag one already there with
`set_product_asset_tags`, or file any still with `save_product_map`.

---

## A LOCATION MAP

Use it when several shots happen in one room.

1. **Plan it, free.** `plan_location_map`. Describe the room in full in
   `room`: walls, floor, where each piece of furniture stands, windows and
   doors, era. Every panel has to be that room, so vague words give sixteen
   different rooms. Then write the `layout` **wall by wall**: what each wall
   holds, what it does not, which side is open, each fixture's mount and
   height, and the surface the product touches. *"The left end wall is the
   plumbing wall: the shower head on a short chrome arm at head height, the
   valve below it, the spout below that, the drain in the tub floor at that
   end, all in one line; the drain sits in the porcelain, no tile near it.
   The back wall holds only a frosted window and a ledge with the bottles;
   no plumbing on it. The right end wall is plain tile. The front has no
   wall: the tub's long side is open, a curtain on a rod across it. Flat
   ceiling, no rain head, no skylight."* Without it the model places them:
   a tub-shower map with only its materials described came back walled in
   on four sides in its top-down panel, and a shot cut from it put the head
   on the ceiling (2026-11-20). Saying where the head was but not that the
   back wall had no plumbing still moved the valve onto the back wall in
   the one panel facing it; the wall-by-wall layout held in every panel.
   **In a room with four walls, name walls, corners and sides by compass,
   never left or right.** Left changes sides between facing a wall and
   looking down at the plan: "the left corner" put a fridge in one corner of
   the photo and the opposite one on the plan in 12 maps of 12, and "the
   SOUTH-EAST corner" was right in 8 of 8 (2027-01-01). *"North wall: steel
   range centred under a white hood, a red kettle on the worktop east of the
   range. East wall, in order from north to south: a steel dishwasher, a
   white sink centred under one sash window, a base cabinet, then a tall
   white fridge standing in the SOUTH-EAST corner. South wall: the fridge in
   its south-east corner, one round black clock centred on the wall, and
   nothing else. West wall: one white door, centred, and nothing else. The
   south-west corner is empty."*
   **Leave loose furniture out of the map.** Tables and chairs turned or
   changed number between views in most takes; add them in the shot's prompt.
   **No people in any panel, and no product drawn from words.** A
   person in the map arrives in every shot cut from it. A product named
   only in the map's words is invented: its label and shape fight the
   product map in every shot. So a fixture that will hold the product
   (a shelf, an endcap, a counter, a socket) is either drawn empty and
   ready, with each shot bringing the product in from its product map and
   saying where it stands ("stacked on the top two shelves of the endcap,
   labels out"), or, when the person wants it stocked, stocked from the
   real packaging: before render_project, attach the product's packshot
   or product map to the map's own shot (get_asset_url on the saved
   product picture, then set_scene_refs on the scene create_location_map
   returned) and say in the prompt that the boxes are exact copies of
   Image 1. create_location_map takes no pictures itself; its shot does.
   Never tell the person a map cannot take their packaging, and never draw
   a stocked fixture without it. An empty fixture on a map nobody asked to
   stock is right, not a failed render: do not re-roll it. **The same place
   by day and in a power cut, or at night, is two maps**, each approved
   before a still or a clip is made in it.
   The plan's `advice` says when the layout is missing or says left or right.
   List the `angles` your shots need, or omit them for eight a recce would
   shoot. `lighting_states` adds bands.
   **Name every fixture each angle shows,** left to right, including what can
   be seen of the next wall; here left and right are the words to use. A
   label holds 160 characters. *"Facing north: range, kettle right; right
   wall: dishwasher far, then sink, window"*, *"Facing south: fridge far left,
   clock centred, empty floor and right corner"*, *"Plan, north up: range top;
   right side down: dishwasher, sink, fridge; door left"*. The fixture a label
   leaves out is the one that moves or vanishes in that view.
2. **Build, render, look.** `create_location_map`, `render_project`,
   `view_take`: one room in every panel, the open side open and each
   fixture on its wall in every panel (a top-down panel shows the same
   walls, no more), numbers legible and running 1 to N once each. Walk each
   fixture through every view AND the floor plan: a map that disagrees with
   itself anywhere teaches the shots both versions. **Take a door's swing and
   handle from the photo of its wall, never from the plan**, which drew them
   wrong in 4 maps of 4.
   Show the person and ask before any retry. A numbered photo sheet of a
   real room works too: upload it and go straight to the cast.
3. **Cast it.** `cast_location` on the winning still returns a
   `location_asset_id` that serves every later lot. `list_locations` finds
   it again.
4. **Put it on the pack.** `create_ref_pack` with `location_asset_id`, or
   the same field on `create_ugc_lot` and `create_ad_lot`.
5. **Name each shot's panel and write its view.** `update_scene` with
   `location_angle: 4` and `lighting_state: "lights off"` on every shot,
   still or clip, and the view in the prompt: where the camera is, what it
   faces, what is behind the subject. The map is the layout the model
   builds the room from, and LOTGEN says so; a shot with no panel and no
   view in words got a panel pasted in as a flat backdrop on Seedance
   (2026-11-20).

---

## A CHARACTER MAP

Use it whenever one person appears in more than one shot, and above all
when the ad is a performance: reactions, comedy beats, a face that has to
change on cue. A plate holds the front of a face. A character map holds the
whole person: the body and how they stand, the wardrobe from the back as
well as the front, the back of the head, and the face already moving
through the expressions the script needs. It is the sheet behind the best
ad made with this stack so far (one product ad, 2026-10-27,
Seedream 5.0 Pro sheets as references into Seedance 2.5 in Higgsfield).

What it looks like: one 16:9 still on a plain light grey seamless. Across
the top, the person full length, head to shoes, in five views (front,
three-quarter left, left profile, back, three-quarter right). Across the
bottom, four head-and-shoulders close-ups, each a different expression.
**No title, no numbers, no labels.** The sheets that worked were clean, and
lettering on a face sheet is lettering a model can carry into a frame.

**A second layout, for a part with little facial performance.** `layout:
heads_and_bodies` draws three fixed panels instead: a head-and-shoulders
portrait from the front, the body headless from the front and from the back
in one wide middle panel (no head on purpose), and the head in profile.
Two large faces are fewer to hold than nine small ones. Offer it for a
background person, a voice-over lead, or someone whose reactions stay
small; keep the default `turnaround` when the script needs the face to move
(a smirk, a laugh, an eye-roll on cue), because only the turnaround carries
an expressions row. It takes no `views` or `expressions` (passing them is
refused). It has not been rendered against a turnaround yet (2026-12-15), so
say it is the steadier layout by its design, not by a measurement, and
show the sheet and ask before any retry, as with every map.

1. **Cast the expressions from the script, not from a list of moods.**
   Before planning, read the script's beats and write down the four faces
   this person actually makes in it. The daughter's sheet in that ad was
   a smirk, deadpan, an eye-roll and a laugh because those were her four
   beats; the mother's had an open-palmed shrug because her line needed
   one. Write each as what the face does (lotgen-casting has why): *"a
   smirk, one corner of the mouth up, eyes narrowed"*, not *"amused"*. A
   gesture may ride along with a face (*"palms up at shoulder height, a
   shrug"*). Up to six. Omitted, you get four generic faces, which is a
   plate with extra steps.
2. **Plan it, free.** `plan_character_map` with:
   - `person`: in lotgen-casting's order (the age as it reads, build,
     skin, hair, then two or three anchors a camera sees from any side:
     glasses, earrings, a hair part, a watch). Every panel must be this
     person, and the back view is drawn from these words alone.
   - `wardrobe`: head to foot, shoes included, one outfit. The turnaround
     is where a robe grows a second belt and trainers turn into slippers,
     so say every item and where it sits.
   - `expressions` from step 1; `views` only if a shot needs one the
     default lacks (a seated view, the left three-quarter only).
   - `creator_asset_id` to draw the sheet from a face already cast. Omit
     it to make the person from words.
   - `name`: what they are called. It names the lot and the creator, never
     the sheet.
3. **Build, render, look.** `create_character_map`, `render_project`, then
   `view_take` and crop each panel. Check: one person in every panel (face,
   skin, hair, build); every item of wardrobe in the same place, front and
   back; the back of the head consistent with the front; the shoes in
   frame; each close-up the expression asked for, in order; and nothing
   lettered anywhere (the take's `lettering_detected` flag is the OCR's
   view of that). Show the person and ask before any retry: a sheet with a
   drifted panel teaches every later shot that drift, but the retry is
   theirs to call.
4. **Cast the winner.** `save_character_map` with the take's `asset_id`
   and a `name`. It returns a `creator_asset_id`, and that id is the person
   from now on: `create_ugc_lot`, `run_ugc_recipe`, `create_photodump_lot`,
   `create_ref_pack`, anywhere a creator goes. It lists on the Creators page
   with `character_sheet: true`. A sheet made elsewhere (Craig's, a costume
   department's turnaround) is cast the same way from any still the
   workspace holds.
5. **Write the shot to the sheet.** The legend tells the model the first
   picture is a character sheet of one person who appears once in the
   shot; your prompt says which of the sheet's faces this beat wants, in
   the same words the expression row used, and what the body does. On a
   clip, the expression is one beat of a performance (lotgen-casting), not
   a state held for eight seconds.

**Which model makes the sheet.** The default is `seedream` on the ARK key,
the owner's call on 2026-10-28 because the sheets that worked were Seedream
sheets. The model is Seedream 5.0 Pro: a sheet that names no model, or
names `seedream` with no model, is drawn on Pro (owner, 2026-12-15, after a
week of faces drifting on 5.5 sheets: a mustache on a grandmother, a mole
that moved between panels). Name `dola-seedream-5-5-261028` only when the
person asks for 5.5 (lotgen-models has the ids and the prices). It matters most for Seedance 2.x on the ARK key,
which refuses a face it did not make; a Seedream picture made **from text
alone** is one of its stated exceptions (lotgen-models). So for a lot that
will render on ARK Seedance, make the sheet from words, with no
`creator_asset_id` and no reference pictures of any kind. A Seedream still of
a person made WITH reference pictures (even only product photos) was refused
by ARK as an opening frame on 2026-11-12, so render that pairing on EvoLink's
`seedance-2.5` instead. Where the workspace has no ARK key, pass
`provider: "nano"`.

**Seedream is only required for direct BytePlus.** The rule above is one
route's face check, not a rule about sheets. When the clips render anywhere
else (MAGI-2 or Seedance on EvoLink, fal, Kling, Veo), the sheet may be drawn
on any image model, and it may be drawn from a photo of the person. GPT
Image 2 (`provider: "openai"`, 2K) came out the cleaner of the two tried on
2026-11-27 (every panel filled, no empty margin), but `openai` now draws on
GPT Image 2.6 Sunburst, which already draws the other two maps. One key still
draws all three. Check the sheet closely: a character sheet on Sunburst has
not been measured here. Decide by where the lot will render:

| The clips render on | Draw the sheet on | From |
|--|--|--|
| Direct BytePlus Seedance (provider `seedance`) | Seedream | Words alone, no reference pictures |
| MAGI-2 on EvoLink | GPT Image, or Seedream | Words, or a photo of the person |
| Seedance on EvoLink or fal, and every other model | GPT Image, or Seedream | Words, or a photo of the person |

A workspace that never renders on direct BytePlus can make this its default
once: `update_workspace` with `map_defaults` `character` set to `openai`.
Leave the default on Seedream if any lot might go to the direct key, because
a sheet cannot be converted afterwards; it has to be drawn again.

**What it costs a pack.** The sheet is one picture, sent first as the
person, so it takes the slot the plate took. On Nano Banana's three that
leaves the product map and the room, as before. A shot that opens on a
frame drops its references on most models, the sheet with them, so do the
sheet's work on the opening still and animate that, as with the other maps.

**Never mount the sheet as a shot's only reference.** On a gateway model a
single reference picture is sent as the clip's opening frame, so the clip
opens on the sheet itself, panels and all, and then cuts to the scene
(MAGI-2, 2026-11-27; the quote gives no warning). Mount it beside at least
one other reference: the product, the room, or a second picture of the
person.

**What has been measured** (2026-11-27, one invented person, a five-second
shot that needs their back, legs and shoes: walk away, turn, speak). With a
sheet and a product still, MAGI-2 took the back view, the trousers and the
shoes from the sheet and matched the face on the turn, in four takes of
four: two from a Seedream sheet and two from a GPT Image 2 sheet. Seedance
2.5 on EvoLink did the same in its one take, and held the face, where it
drifted from a single photo the day before. From one face photo instead of
a sheet, MAGI-2 kept the face and invented the rest: different trousers, a
tighter frame, no shoes. So the sheet earns its slot whenever a shot shows
more of the person than the photo does. One person and one shot: check every
panel of your own sheet before casting it.

---

## A CLIP THAT MUST MATCH THE MAP OPENS ON A STILL

Maps on a clip's pack get the room and the product close, not exact: a
second table, a moved window, a relabelled pack is what comes back when the
take has to invent the first frame. When the shot must show the exact room
(one table, that door) or a readable product, make the still first: an image
shot with the same maps on its pack and the views named, check it with
`view_take`, have the person approve it, then `set_start_frame` on the clip.
Do this before the first paid take, not after a miss. Rewording the prompt
between takes is not the fix (`lotgen-lot`, when a take comes back wrong).
Before blaming a map for something in a take, `view_take` the map: if it
shows what was wanted, the map is not the cause.

## BOTH MAPS IN ONE SHOT

A shot can carry both: the pack holds the person, the product map, then the
room, and the prompt ends "The product is angle 6 of the product map." then
the room's layout line and "The closest panel to this shot's view is angle 4
of the location map, lights off". Set both pairs of fields.
On Nano Banana that is all three slots, so a packshot on the same pack is
dropped; that is the right trade, since the product map already holds the
packshot's views.

For a continuous lot, make the keyframe STILLS with both maps on their pack
and each still's angles named, check them with `view_take`, then render the
clips between them (`keyframe_lot` wires every clip at once; the
lotgen-continuity skill has the method).

**From Premiere.** The LOTGEN panel for Premiere names views too. Its
Generate tab shows a room view and a product view under the reference pack
when the chosen pack holds that map, and its agent bridge takes the pack and
the views on quote_shot and generate_shot and lists each pack's maps in
get_lot (the premiere-editing skill has the details). A shot rendered there
reads the same sentence beside the same map as one rendered here.

---

## WHAT IT COSTS, AND WHAT HAS BEEN MEASURED

- A plan is free. A map is one still per try; quote it with the plan's
  `estimate_usd`.
- **Location maps and product maps default to GPT Image 2.6 Sunburst at 2K**
  since 2027-01-01 (provider `openai`, `gpt-image-2.6-sunburst`; Nano Banana
  where the workspace has no OpenAI key). Character maps stay on Seedream, the
  one face ARK's Seedance accepts. Measured 2027-01-01:
  - **A room** (a kitchen, four views and a plan), written as above: every
    fixture named was in its place in 4 maps of 4. Quotes $0.055 at 16:9 (those
    four were drawn a quality level lower, before the default was raised). **Every one still had a fault in the detail:** the plan drew the
    door's handle wrong or twice in all four, and three lost cabinets or
    showed a gap in one view. That was one kitchen with no table or chairs, so
    a person checks each map before it is used. Worded with "left corner", 0
    of 12 were usable on any GPT Image model.
  - **A real multi-part product** (eight views): right in 3 of 8. In the
    other 5 one moving part was missing or misplaced in one view, and the other
    seven views were right, so expect to draw it again. GPT Image 2 was right
    in 4 of 4, and is switched off on 2027-02-10. GPT Image 2.6 Flare was right in
    none: never use it for a map.
- **The other models, on the same sheets, 2026-11-26:**
  - **A room** (four angles, with a reverse angle and a floor plan):
    GPT Image 2 held the walls, the window and every fixture in 4 of 5
    takes, 3 of them clean, about $0.055 a take. Gemini 3.1 Flash (the
    default until then) held it in 0 of 10; Gemini 3 Pro, Nano Banana 2.1,
    Seedream 5.5 and FLUX 3 in 0 of 2 each. They move the window to another
    wall, add a doorway, or repeat a panel number. A room is the hard map.
  - **A real multi-part product** (eight views from eight photos): GPT
    Image 2 and both Gemini models drew 3 of 3 right: the part counts, a
    different front and back, the printed name spelled right. Seedream 5.5
    and FLUX 3 managed 1 of 3 (reference photos pasted in, states mixed,
    the wrong view in a panel). The slip that survived on the good models:
    a small side button on the wrong edge in an angled view, so say which
    edge it is on.
  - **A character sheet:** every model held one person across nine panels.
  Small samples, one subject each: still check every panel against the
  photos before filing a map, and show the person before any retry.
- **A workspace can set its own default for each of the three maps.**
  `get_workspace` returns `map_defaults` (`location`, `product`,
  `character`, each a provider and optionally a model; empty means the
  defaults above), and `update_workspace` sets them, null putting a map back.
  The order is: a provider named on the map, then the workspace's choice,
  then ours. So read the plan's `provider` before quoting; never assume
  the default. If a workspace moved character sheets off Seedream, say once
  that direct BytePlus Seedance will refuse that face, and leave the choice
  alone.
- A product with fine print (an ingredients panel, a serial plate) will not
  survive at panel size. Give the label its own close-up view, and expect
  the model to paraphrase small text; it is a reference for shape and
  placement, not a source of legible copy.
