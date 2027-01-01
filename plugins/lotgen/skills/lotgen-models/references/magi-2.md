# MAGI-2: 1080P AT A TENTH OF THE PRICE, AND HOW TO WRITE FOR IT

Sand AI's model (released 2026-11-24), on the EvoLink key: provider
`evolink`, model `magi-2`. Added 2026-11-26.

**MAGI-2.5** (`evolink`, `magi-2.5`, added 2027-01-01) is its successor, and on
EvoLink only. $0.08 a second against MAGI-2's $0.072, still 1080p only, 4 to 30
seconds, sound a switch. It takes up to 50 reference pictures and 10 tracks
where MAGI-2 takes 10 and 5, and one clip. **It charges for the clip**, which
MAGI-2 does not: $0.05 for each second of it on top of the output, so a
4-second take from a 10-second clip is $0.82. Frames and references behave as
on MAGI-2: an opening frame drops the references. Two takes so far (4 s, 9:16,
2027-01-01), each billed as quoted: from words, $0.32; and from one 4.24-second
clip, $0.532, which kept the person and the action and changed the setting as
asked. Reference pictures, tracks and an opening frame have not been rendered
on it. Everything measured below is MAGI-2; do not promise it for 2.5.

**There is a direct route, and it renders.** Provider `sand` is MAGI-2 on a
Sand AI key of the workspace's own, $0.08 a second as published. Sand AI
admits API accounts one by one: a key from an account it has not admitted is
stored, and its renders are refused with a sentence saying so, so check
`list_providers` for a `sand` key with no `key_error`. MEASURED on 2026-12-01,
five 5-second reference takes at 1080p 9:16, four submitted together: every
one rendered, in 106 to 278 seconds, delivered 5.2 seconds for a 5-second
ask, and held the referenced person and product. On the same prompts that
garbled print through EvoLink (the table below), all five spelled every line
right, the smallest included, with the product at two thirds, a third and a
sixth of the frame. That is five takes against two a size on EvoLink, so
read it as "much better so far", not a rate. Sand AI reports no charge to
LOTGEN, so the bill is on Sand AI's own Usage page, not in `get_usage`'s
actuals. Sand AI's published limits are per organization, shared by every
key in it: five generations at once (more wait in Sand AI's queue) and 20
new generations a minute. Direct also honours a seed (EvoLink's route has
no seed field). It keeps the same limit as EvoLink on an opening frame
beside references.

**MAGI-2 batch: the same model at $0.05 a second, when nobody is waiting.**
Provider `sand`, model `magi-2-batch`, on the same Sand AI key (added
2026-12-15; Sand AI's Batch API, published, not yet run). It costs 37.5%
less and has two limits. It is slow: Sand AI renders it on spare capacity
with no promised time, and a take not done within 3 days fails unbilled.
It takes no frame: no start frame, no end frame, no chained shot, only text,
reference pictures and reference audio, so the quote refuses a shot that
opens on a still. Offer it for a batch of reference shots the person will
look at tomorrow, never for a take they are waiting on, and say both limits
before rendering. Failed and moderated takes are refunded. Top-ups on Sand
AI's own Top up page now work (Stripe).

**What it costs and what it makes.** On EvoLink $0.072 a second (published,
read 2026-12-25; it was $0.08 when the takes below were billed), sound
included, and 1080p is the only size. Clips run 4 to 30 whole seconds, so the
least a take costs is about $0.29 and a 5-second clip is $0.36. The same 4 seconds at 1080p on
Seedance 2.5 through the same key quoted $2.955: about ten times more.
Measured on 2026-11-26: a 4-second take quoted and billed $0.32 on the text
route and on the image route, a 5-second reference take $0.40, each
delivered 1080x1920 for a 9:16 ask in about 160 seconds. Running several
at once does not slow them: eight submitted together on one key all
finished in 143 to 170 seconds. Under upstream load it is another matter:
some takes took 213 to 523 seconds that day, and on 2026-11-27 three took
about 19 to 21 minutes and still delivered. So a long `rendering` is a wait,
not a failure, and not a reason to stop batching; tell the person it can
take twenty minutes on a bad afternoon rather than cancelling at five.

**What it gives up.** No 480p or 720p, so there is no cheap draft: the cheap
test is a 4-second clip. No draft-and-finalize. No seed and no negative
prompt on the route, so say what you want and leave "no" out except for
sound. It is not a tagged model: see the reference rules below.

**Sound is a switch, and `quick_shot` leaves it off.** A take made with
`quick_shot` came back with no sound track because the shot's `with_audio`
was false, and a quoted line in the prompt does not turn it on. Set
`with_audio: true` with `update_scene` (or on `add_scene`) before rendering
anything with a voice. That is true of every native-audio model here, and
it is the first thing to check when a clip is silent.

**What it carries.**

| You give it | Where it goes | What happened |
|--|--|--|
| Words only | text route | A believable person and room, twice. Both takes reordered the beats (a sip nobody asked for, before the line) and put a small mark on a plain sweatshirt |
| An opening frame (`set_start_frame`) | image route | Opened on the still and kept the face, the room and the prop for all 4 seconds |
| An opening and a closing frame (`continuity_mode: native_flf`) | image route, two pictures | Declared from the route's documentation; not rendered here |
| Two or more reference pictures (up to 10) | reference route | A person from one still and a product from another, placed in a new location, both recognisable |
| A character sheet beside one other reference | reference route | Took the back view, the wardrobe and the shoes from the sheet and matched the face, four takes of four, from a Seedream sheet and from a GPT Image 2 one (lotgen-map) |
| Exactly one reference picture, no frame | image route, as the opening frame | LOTGEN's rule for every gateway model: one picture alone is the first frame, not a likeness. The take opened on the still's own room and then cut to the location the prompt described. Add a second reference, or set it as the frame on purpose |
| An opening frame and references together | image route; the references are dropped | The quote says so. Seedance, Wan 3.0, HappyWan and FLUX.3.1 Video send the frame as a tagged first reference (a close redraw, measured 2026-12-15 on all four), Kling 4.0 sends it as the first frame on its reference route and Gemini Omni sends it beside the references as an input picture, all of them keeping the references (lotgen-refs) |
| A reference clip or tracks | reference route (one clip, up to 5 tracks of 2 to 30 s) | Declared from the documentation; not rendered here |

One take each, on one invented person and one invented product, so read
the third column as "it can", not "it always does".

**Naming references.** There are no tags. Number the pictures in the order
they are attached and give each one a job and a limit, in a sentence:
"Image 1 is the woman: take her face, hair and sweatshirt from it and
nothing else; its kitchen is not the location. Image 2 is the product, kept
exactly as shown." That wording is what carried both into a new setting.
Without the limit a reference brings its background with it. On a lot with a
reference pack LOTGEN appends its own numbered line; write yours to agree
with it (`get_project` shows the order).

**Writing the prompt.** Sand AI says the finished model fills in less of the
story on its own than its preview did, so state more than you would for
Seedance:

- **Order:** who, where, what happens, the light, the camera, the sound.
  Fixed things first, movement second.
- **One action and one camera move** in a clip under ten seconds. Two linked
  actions up to fifteen. Past fifteen, write a timed shot list: the setting
  and the people once at the top, then a line for each shot with its
  seconds, one framing, one move, one action, its line and its sounds. The
  timings are a guide; the cuts land near them, not on them.
- **A spoken line goes in double quotes with the speaker named**, inside the
  shot it belongs to: `she says, "Okay, this one actually works."` Describing
  what somebody says instead of quoting it is the common mistake. Keep it
  short: about 10 words in a clip under ten seconds. Write the line in the
  language it should be spoken in; do not ask for a translation.
- **Name each sound by its source** and end with `no music` unless you want
  a score. Left unsaid, the model chooses.
- **From a still, write only what changes.** "What moves: ... What stays
  still: ... Camera: ... Sound: ..." The picture already sets the scene, and
  describing it again invites a second version of it. Anything that leaves
  the frame needs a reason (a door, a turn), or it fades out.
- **Where it is weak**, by Sand AI's own account: very fast motion breaks a
  subject's path, a soundscape with many layers comes out thin, and flat 2D
  animation moves too smoothly in wide shots.

The structure and the limits above come from Sand AI's launch notes and
from guides written in the model's first three days. What was run here is
the table above: seven takes on 2026-11-26.

**Against Seedance 2.5** (2026-11-26, the same prompt and the same opening
still, one take each at 1080p 9:16, 4 seconds): from the still, both kept
the person, the room and the prop, and both carried a sound track. From
words alone both made a usable clip; MAGI-2 took more liberties with the
order of the beats, in both of its takes. Nobody has yet compared the voices by ear or the two
models over a long run of takes, so this is "close enough to use where it is
strong", not "equal".

**On real products** (2026-11-26, two products from their own photographs,
MAGI-2 two takes a shot and Seedance 2.5 one, 21 takes in all across both
tests; MAGI-2 $0.32 to $0.40 a take, Seedance $2.955 to $3.694):

| What was asked | MAGI-2 | Seedance 2.5 |
|--|--|--|
| A person from a reference, holding the product | Kept the person's face in every take | Drifted to a younger face in all three reference takes |
| A multi-part object, back and front, from photos | Closest to the photos, parts in the right places, the same in both takes | Right, a little slimmer |
| Printed text, product filling the frame | Correct | Correct |
| Printed text, product small in a person's hands | Garbled the mid-size words; drew the product about half size | Correct, right size |
| Printed text, animated from a still that already held it | Garbled it in the first frames | Kept it legible |
| A physical action in order (plug it in, pull a tape) | One product done backwards with a cut; the other done right but with the camera drifting off a static ask | Done as written, in one move |

The MAGI-2 column is EvoLink's route; the direct `sand` route did not garble
print in its first five takes (above).

So: **MAGI-2 for a talking person and for the product as an object in its
own shot; Seedance 2.5 when the print has to stay readable in somebody's
hands, when the action has to be physically right, or when the shot opens on
an approved still with print on it.** On MAGI-2, give a printed product its
own close shot rather than asking for it beside a face, state its real size
in the prompt, and check every word before mounting the take. Two takes of a
shot on MAGI-2 cost a fifth of one on Seedance, so render two and pick.

Render time through one EvoLink key: MAGI-2 about 160 seconds a take when
the service is quiet (22 takes, eight of them at once) and 213 to 523 at
busier times; Seedance 2.5 a median of 178 seconds over 7 (119 to 266).

**When to choose it.** A 1080p delivery where the price matters, a long
clip (up to 30 seconds in one take), a shot from a still, or a person and a
product from references in a new setting. **When not to:** a shot that must
open on an exact still and also carry maps (Seedance's tagged frame), a
lot that renders on the direct BytePlus key, or a workflow that drafts at
480p first.
