---
name: lotgen-refs
description: >
  Reference pictures in LOTGEN: images a shot follows, the frame a clip opens on, reusable
  packs, presets and the lot look. "Use this image as a reference", "start the shot on
  this frame", "match this style". All free. For a sheet of views use lotgen-map. Use when
  the user says "use this image as a reference", "start the shot on this frame", "make it
  all look the same", "match this style", "the shots do not look like one film", "use our
  photo of the product", "the room keeps changing", "make a location map", "copy the
  motion from this clip", "use this voice / song as a reference", "show it in its box",
  "put the packaging in the shot", "the box print is wrong", or asks why a look they set
  had no effect. Everything here is free and none of it edits a prompt.
---

# References and looks

Four different ways to point a render at something that already exists. They
are not interchangeable, and choosing the wrong one is the usual cause of "I
set it and nothing happened".

---

## THE RULE THAT BREAKS THE MOST CALLS

**Pass an asset id. Never a signed URL.**

`get_asset_url` hands back a signed, time-limited address, and it is tempting
to feed that into a reference field. Do not. Locally it is a loopback address
that the renderer cannot fetch, so the attachment appears to work on the
machine you built it on and reaches nothing anywhere else.

Every reference field here takes an **id**. `list_assets` is where ids live.
The one exception is `set_scene_refs`, which is explicitly for attaching a
reference by a public http(s) URL — an address on the open internet, not one of
ours.

---

## WHICH ONE YOU WANT

| you want | call |
|--|--|
| this shot should look like this picture | `set_scene_refs`, or a pack |
| this shot should **move like** this clip | `set_scene_refs` with the clip (a motion reference) |
| this shot should **sound like / follow** this track | `set_scene_refs` with an mp3 or wav (reference audio) |
| this clip should **begin** on this picture | `set_start_frame` |
| the same set of references on many shots | `create_ref_pack` then `apply_ref_pack` |
| the whole lot to read as one film | `set_lot_look` |
| a shot list already written | `create_from_preset` |

---

## THE OPENING FRAME IS NOT A REFERENCE

`set_start_frame` is categorically different from attaching a reference. The
shot renders **image-to-video from that frame** instead of from the prompt
alone — a still take, a creator plate, a product photograph.

Four things to know before using it:

1. **It OVERRIDES the continuity chain.** A lot set to chain each shot from the
   previous shot's last frame will use your supplied frame instead, on that
   shot. That is usually what you want and occasionally a surprise.
2. **One per shot, replaced rather than added to.** Setting a second does not
   give the shot two.
3. **The picture is copied.** Deleting the source later leaves the shot's
   opening frame alone.
4. **Only a clip has one.** A still is one picture and a spoken line has none,
   so the call has no meaning on either.
5. **An opening frame and a pack on one shot depends on the model.** On
   Seedance (2.0, 2.5, 2.5 Flash; ARK, EvoLink, fal) the two travel
   together: see the next section. On **Kling 4.0** (Kling direct, fal,
   EvoLink, standard and Flash) they travel together too, and the frame goes
   as the real first frame, not a tagged reference: the shot goes to the
   reference route with the frame in its own field (and the closing frame,
   on standard), and all of them count toward ten pictures, so a frame
   leaves room for nine references (the quote says so). Measured 2026-12-10
   (one 3 s take each, a can by a pool as the frame, a woman's portrait as
   the reference): on fal the clip opened on the exact picture and the woman
   who walked in was the reference; on EvoLink she was too, but the opening
   was a close redraw of the frame at a wider framing, even with the frame
   named in the prompt (`@frame_1`, which LOTGEN adds there). When the exact
   pixels of frame one matter, render Kling 4.0 on fal. Kling's own API is
   unmeasured. On every other model
   with one picture slot the frame wins: the shot renders image-to-video from the frame, the
   references are not sent, and the quote says "opening frame replaces
   references". There, put what the pack was for (the face, the product,
   the room) into the frame instead.

`clear_start_frame` takes it off, and the shot goes back to rendering from its
prompt — or from its continuity chain, if it has one.

---

## SEEDANCE'S TAGS: EVERY REFERENCE GETS A NAME AND A JOB

Seedance reads its references by tag, in the order they are sent: `@Image1`,
`@Image2`, `@Video1`, `@Audio1`. ByteDance's own prompt guide asks for each
one to be identified "by its upload order and intended purpose", and names
the bare "reference `@Image1`" with no stated job as the mistake. So a
reference is a sentence: which picture, what it is, what to take from it.

**LOTGEN writes those sentences for a pack on Seedance.** The legend it
appends there is one tagged line a picture, in send order:

```
@Image1 is the first frame of the clip, exactly as shown: ...
@Image2 is the person: take the face, hair and build from it.
@Image3 is the product map, numbered views of the one product: take the
        product's structure, material and colour from it.
@Image4 is the location map, numbered angles of the one room: take the
        room's layout, architecture and light from it.
```

followed by the map sentences as before (which angle, which state). Only a
picture with a role gets a real job; an Other one is "a reference
picture", so give the library its real tags. On other models the legend stays the numbered
line ("References, in order: 1. ...").

**An opening frame AND the maps, on one Seedance shot.** `set_start_frame`
plus a pack no longer costs the pack there. The frame is sent as the first
reference and tagged the first frame; the person, the product map and the
location map ride behind it. That is ByteDance's documented second way to
set a first frame ("the role can also be set as a reference image, with the
specific images designated in the prompt as the first and last frames").
What to know before relying on it:

- **It is a close redraw, not the pixels.** Measured 2026-11-26 on Dogfood,
  one take each: a start frame plus a pack through LOTGEN on Seedance 2.5 at
  720p on EvoLink (a character sheet, a product map and a location map
  together), on 2.5 Flash and 2.0 Fast at 720p and 2.5 at 1080p on the ARK
  key, and on fal's 2.0 Fast (a product map and a location map). Every clip
  opened on the same subject, set, framing and props as the still, and
  showed the product's back and lid correctly although the still showed only
  its front, so those came from the map. Small differences in background
  items; the take's opening-frame check reads "not held" on these shots,
  which means redrawn, not failed. The quote says "opening frame sent as a
  tagged reference".
- **The shape is the shot's, not the picture's.** A frame sent this way does
  not lock the aspect, so set the shot's own aspect.
- **For the exact picture as frame one, take the references off the shot.**
  Frame alone is image-to-video and pixel-exact; everything the shot needs
  must then already be in the still.
- **Exact frames stay exact where it matters:** a shot chained from the one
  before it, and a first-and-last-frame shot (`set_end_frame`, with
  `continuity_mode: native_flf`), still send their frames as frames and no pack.
- Check it the cheap way: `view_take` with `at_sec: 0` beside the still.

**Writing your own tags.** You can name any reference yourself in the shot's
prompt, in LOTGEN's send order: the opening frame first when there is one,
then a cast person, the product map, packshots, the location map, the rest
oldest first; pictures attached with `set_scene_refs` come after the pack.
Say what each supplies and nothing more (*"`@Image3` is the product's back:
take structure, material and colour only"*), and bind every picture to its
subject one by one; "`@Image1` to `@Image4` are the four views" never says
which is which.

**A map is a sheet, and each panel still needs naming.** ByteDance's guide
prefers separate images for separate views and warns against leaving the
mapping to labels inside a picture. Measured 2026-11-26 (2.5 Flash, two
takes each, a product whose front, back and lid differ): one four-panel
sheet whose panels were each named in the prompt (*"panel 2 is its back"*)
and the same four views as separate tagged images BOTH held the front, the
back and the lid in every take. So keep the maps, and always say in words
which panel the shot shows (`product_angle`, `location_angle`, and the view
in the prompt). The numbers printed on a sheet are for you; the model is
told by the sentence.

---

## STILL FIRST, THEN MOVE IT: THE PRODUCT HERO SHOT

Which route a shot takes depends on what the shot is for. **For a product
hero or demo shot**, where the product has to be the same object in every
frame, the most reliable route measured so far is two steps, not one:

1. **Make the still.** A still shot (`add_scene` with kind image) with the
   creator plate and the product photography as references, prompted as the
   opening moment of the clip. Look at it (`view_take`) before going on: the
   face, the room and the product must all be right here, because nothing
   later will fix them. A still costs cents; a clip costs dollars.
2. **Animate it.** `set_start_frame` on the clip with that still, no pack on
   the clip, and a prompt that describes only what moves and what is said.
   The still carries the face, the set and the product; the video model only
   has to move them.

Measured 2026-10-13 on Seedance 2.5 via evolink: a still made this way,
animated image-to-video, held the same woman, kitchen and lit product for
the whole clip, where the same shots rendered from a pack alone came back
with a different person and a generic product. Image-to-video on that model
takes its shape from the frame, so make the still at the lot's shape.

**Every set still after the first is made FROM the first.** Two stills from
the same words are two different rooms: the window moves, the cabinets
change, the product swaps sides. So the second set still carries set still
one as a reference, beside the creator and the product. A still model has a
reference cap (Nano Banana takes three), and when it bites, keep the
creator, the product's clearest picture and set still one, and drop the
rest: the room is the thing two stills cannot agree on without help, and
the extra product angles are already in set still one.

### Performance and multi-shot beats: on Seedance, a frame AND the maps

**On Seedance (2.0, 2.5, 2.5 Flash; ARK, EvoLink, fal), open a multi-shot
clip or a performance beat on a start frame and keep the pack.** The frame
travels as the tagged first reference (the section above), so it sets the
first setup's blocking (who sits where, how many seats, where the product
is) while the character sheet (lotgen-map), the location map and the product
map ride behind it and hold the faces, the room and the item through every
later setup. Make the frame first, from the same maps, and check it before
the clip renders.

Without the frame, every setup is improvised from the maps and the words,
and the blocking is what slips: 10 s rows of several setups came back with
blocking errors, two seats in a room among them (a product ad, 2026-12-10,
Seedance 2.5 through LOTGEN, maps attached, no start frames). The
repair was the one to plan for from the start: a still for each broken
setup, then a short clip opening on it, cut in as the replacement.

This section used to say the opposite, references alone with no frame,
because an opening frame dropped the pack; that was true on Seedance until
the tags (2026-11-26) and is still true on the models below. Wan 3.0,
HappyWan and FLUX.3.1 Video (each with its Prime or fast row) send the frame
the same tagged way since 2026-12-15: the frame first among the reference
pictures, the maps beside it, a close redraw rather than the exact still.
Measured 2026-12-15 on one take each, standard and Prime, on Alibaba and
EvoLink, and FLUX.3.1 quality and fast: every clip opened on a close redraw
of the still and the referenced person or picture came in after it.

**On a model that drops the pack beside a frame** (Kling before 4.0, Kling 4.5
Preview, PixVerse V7, Veo, MAGI-2, FLUX.3 Video; the quote says "opening frame replaces
references"), choose per shot. A frame alone holds the first setup exactly
but only what is in that picture, so the still must already show the person,
the room and the product, and a clip of several setups improvises the rest
from it. References alone hold faces across setups and improvise the
blocking. There, keep multi-setup clips short and simple, or split them into
one setup a clip, each opening on its own still.

---

## PACKAGING IN THE SHOT: ITS PICTURE GOES ON THE RENDER

When someone asks for the packaging in a shot or a still (the box, the
pouch, the label, "show it in its box", an unboxing, "the box print is
wrong"), the box's own picture goes on that render. A model given no picture
of the box invents its print, and every model asked to has.

1. `get_product` and look for a picture tagged packaging or product in
   packaging; `view_take` it to check it is the current box.
2. **There is one:** put it on the shot with the product map.
   `create_ref_pack` with both asset ids, then `apply_ref_pack` to the shot,
   and name it in the prompt as the legend does ("the box is the packaging
   picture"). Do the same on a re-roll, a remake or the same shot on another
   model: a new try starts from the shot's references, not from the frame.
3. **There is none:** ask for one before rendering: a photo of the box, its
   front and any side the shot shows. `upload_product_assets` takes a file
   (tag it packaging), `add_product_images` a URL. Never render the box from
   words.
4. **Read the quote.** "Opening frame replaces references", or the box past
   the model's reference cap, means the box picture is not sent: say so, and
   offer a model that sends the frame and the references together (Seedance,
   Kling 4.0) or the shot without its opening frame.

---

## A LOCATION MAP HOLDS THE ROOM

(The lotgen-map skill has both maps in full: this one, and the product map
that does the same for the item, drawn from its own photos with
`create_product_map` and filed on it with `save_product_map`.)

When several shots happen in one room, make the room a picture of its own
before any shot: a **location map**. One still, a titled grid of numbered
angles of the same room ("BEDROOM LOCATION MAP", 1. Bed from the doorway, 2.
Window wall...), optionally in lighting bands with the same numbers in each
("lights on", "lights off"). Editors build these by hand because the numbers
let a shot say which view it is.

1. `plan_location_map` (free) shows the sheet's prompt, its numbered panels
   and the price. Describe the room in full in `room`: walls, floor, where
   each piece of furniture stands, windows and doors. Every panel has to be
   that room, so vague words give sixteen different rooms. List the
   `angles` your shots need; omit them for eight standard ones. At most 24
   panels (angles times bands).
2. `create_location_map`, then `render_project`, then `view_take`: is it
   one room in every panel, and are the numbers legible? Show the person
   and ask before any retry (lotgen-map, A MAP IS SHOWN, APPROVED, THEN
   LEFT ALONE). A photo sheet of a real room, numbered the same way, works too:
   the person drops it on Assets > References, `list_references` gives its
   id, and you skip to the cast.
3. `cast_location` on the winning still. The `location_asset_id` it returns
   serves every later lot (`list_locations` finds it again).
4. Put it on the pack: `create_ref_pack` with `location_asset_id` (or the
   same field on `create_ugc_lot` / `create_ad_lot`). It is sent after the
   person and the product map, and the legend calls it "location map:
   numbered angles".
5. Name each shot's panel with `update_scene`: `location_angle: 4`,
   `lighting_state: "lights off"`, and write the view in the prompt (where
   the camera is, what it faces, what is behind the subject). The prompt
   then says the map is the layout to build the room from, never a picture
   to put behind the person, and "The closest panel to this shot's view is
   angle 4 of the location map, lights off". Read it in the dry run's
   `composed_prompt`.

The sentence is only written while the map is among the pictures sent. A
clip that opens on a frame drops its references on most models, so the map
does its work on the STILLS: make each set still with the creator, the
product and the map, then animate the still. That replaces carrying set
still one into every later still, and keeps the room when the shots are
made in any order. A model's reference cap counts the map: Nano Banana takes
three, which is exactly person, product map and room.

---

## MOTION AND SOUND: A CLIP OR A TRACK AS THE REFERENCE

`set_scene_refs` (or `import_from_drive` into a shot) also takes a
**clip** and a **track**. Both change which model can render the shot, so
quote before you render.

- **A clip is a motion reference.** The shot goes video-to-video from it:
  Seedance 2.0 and 2.5 (EvoLink, fal, ARK) follow its motion and camera
  alongside your pictures; Kling 3.0 Motion Control and Wan Animate move the
  person in your picture with the clip's performance; Wan Animate Replace
  swaps the person in the clip for yours; FLUX.3.1 Video (bfl_video) takes
  the clip as one of its 8 references, beside pictures and tracks, and holds
  it close: measured 2026-12-15, a 5 s skillet push-in made a copper pan on
  marble with the same framing, the same push and the same steam, so treat
  it as a restyle of the clip; BFL refused a clip of a real-looking woman
  with a prompt for a different man ("Request Moderated"). One clip per
  shot. Seedance takes
  2 to 15 s (2.0) or 2 to 30 s (2.5). **The clip's seconds cost money on
  Seedance**: EvoLink bills the output plus the longer of the clip and the
  output, at a cheaper per-second rate; fal and ARK add the clip's seconds at
  their with-video rate. On ARK a clip of a real person is refused unless
  Seedance made it in the last 30 days.
- **A track is reference audio**: a voice, a song or a sound the clip should
  follow. mp3 or wav, at most 15 MB. **Seedance 2.0 and 2.5** (EvoLink, fal,
  ARK), **MAGI-2** (EvoLink, Sand AI direct) and **Wan 3.0 and HappyWan**,
  standard and Prime (EvoLink, Alibaba direct) and **FLUX.3.1 Video**
  (bfl_video, within its eight references and never beside an opening
  frame) **take it**, and it costs nothing extra. 2.0 takes up to 3 tracks of 2 to 15 s, 15 s in all, and only
  beside a reference picture or clip; 2.5 takes up to 10 of 2 to 30 s, 30 s
  in all, and alone is fine; MAGI-2 up to 5 of 2 to 30 s, 30 s in all
  (MAGI-2.5 on EvoLink up to 10); Wan
  3.0 up to 5 of 1 to 15 s, 15 s in all; HappyWan up to 10 of 2 to 45 s, 45 s
  in all. Measured 2026-12-10 (one 4 s take each, a reference picture and
  a 3.3 s voice track): Wan 3.0 on Alibaba direct and on EvoLink puts the
  track itself into the clip, untouched and 0.7 s in, with no other sound;
  HappyWan says the same words in a similar voice under the scene's own
  sound. All three spoke the line exactly.
- **A track turns the frames into references.** Reference audio rides only
  on a model's reference route, so a shot with a track goes there whatever
  frames it has: its opening and closing frames travel as reference pictures
  and are redrawn rather than held (Seedance 2.5 on EvoLink, 2026-12-21: a
  quarter of the frame moved with one track, about nothing without it). The
  quote warns. A shot whose opening must be exact goes without a track.
- **Refused, never dropped.** A shot with a track on any other model, a 2.0
  shot with a track and no picture, or a track out of its window is refused
  by name at the quote, before anything is spent. Detach the track
  (`set_scene_refs` with `detach_asset_id`, free) or move the shot to one of
  those models.
- **Name them in the prompt** the way the model reads them, on every
  Seedance route: `@Image1`, `@Video1`, `@Audio1`, each with what it is for
  (*"`@Audio1` supplies the rhythm of the music"*, *"`@Video1` supplies the
  camera move only; take no person or room from it"*).
- A track or a clip routes the shot to the reference route, so an opening
  frame on the same shot goes along as the first reference picture instead
  of pinning frame one.

---

## PACKS, FOR WHEN THE SAME REFERENCES REPEAT

`create_ref_pack` makes a named set from stills already in this workspace —
**including takes from other lots**, which is the part people miss. A face you
liked in one lot can become a reference in the next without leaving the
product.

**The person goes first.** A cast creator stays the person in the pack; a face
that is not a cast creator (a plate still, a take) goes in as
`creator_asset_id`, or it is copied as an anonymous "reference" and sent after
the product photos. `list_ref_packs` shows each picture's `role` and
`creator` in send order: read it before paying, and read the dry run's
`composed_prompt` for the legend the model will get.

`apply_ref_pack` mounts a set on a shot, and passing nothing clears it.
`list_ref_packs` shows what exists. Look there before assembling the same five
images by hand for the third time. `delete_ref_pack` removes a set you made by
mistake; every shot it was mounted on loses it.

---

## THE LOOK: WHY IT LOOKS LIKE IT DID NOTHING

`set_lot_look` declares genre, film stock, lighting, palette and camera style
for a **whole lot**, appended to every shot at render time. It is what makes a
multi-shot lot read as one film, and it replaces typing "same grade as the
prior shots" into every prompt.

**It never edits the prompts themselves.** Read a shot back after setting a
look and the prompt is unchanged — that is correct, not a failure. The look is
appended when the shot renders.

**And an id the vocabulary does not know is IGNORED, not injected.** It is not
passed through as literal text and it does not error. So a typo'd look id is
silently no look at all, and the only symptom is that the render looks
untouched — which is exactly what a user reports as "the look did nothing".

So: **take ids from `cinema_vocabulary`.** It carries every genre, film stock,
lighting, palette, camera move-set, lens, aperture and move, each with the
phrase it appends. Do not guess an id from a name that sounds right.

Pass nothing to clear a look.

---

## PRESETS

`create_from_preset` creates a lot already filled with a shot list — the
fastest route from nothing to something renderable.

`list_short_presets` is a different thing despite the similar name: it is the
list of **restyle looks**, and its names deliberately follow the vocabulary an
agency arriving from elsewhere already uses. **Call it before a restyle rather
than guessing an id**, for the same reason as the look vocabulary — a guessed
id is a wasted round trip at best.

---

## THE ORDER THAT SAVES A RENDER

Everything in this file is **free**, so all of it belongs before the first
render rather than after it.

```
create_from_preset / an existing lot
        ↓
set_lot_look           ids from cinema_vocabulary
        ↓
create_ref_pack → apply_ref_pack    or set_scene_refs per shot
        ↓
set_start_frame        where a clip should open on a known picture
        ↓
estimate_render        the number, still free
        ↓
render_scene / render_project   ← the only calls that spend
```

---

## CHECKLIST

1. Asset **id**, not a signed URL?
2. Is this a reference, or an opening frame? They do different things.
3. Did the look id come from the vocabulary, or from a guess that will be
   silently ignored?
4. Does a reference pack already exist for these images?
5. Is the shot a clip? A start frame means nothing on a still or a spoken line.
6. A frame and a pack on one shot? The frame wins; move the pack's job into
   the frame.
7. A person and a product in one clip? Make and check the still first, then
   animate it. Later set stills carry the first one as a reference.
8. Is everything set **before** the render, while changes are free?
9. Several shots in one room? Make and cast a location map first, mount it
   on the pack, and give each shot its `location_angle`.
