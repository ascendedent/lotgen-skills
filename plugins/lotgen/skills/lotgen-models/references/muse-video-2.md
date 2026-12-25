# MUSE VIDEO 2: META'S MODEL, AND HOW META SAYS TO WRITE FOR IT

Meta's video model, released 2026-12-16. Added to LOTGEN 2026-12-20.

## The four routes

| | EvoLink | fal (catalogue row) | Meta direct | Runway (added 2026-12-25) |
|---|---|---|---|---|
| Provider, model | `evolink`, `muse-video-2` | `fal`, `meta/muse-video-2` | `meta`, `muse-video-2.0` | `runway`, muse_video_2 |
| Key | the workspace's EvoLink key | the workspace's fal key | the workspace's own key from dev.meta.ai | the workspace's Runway key |
| Modes | text, opening frame (no closing frame), references, a reference clip, **extend** | text, opening frame, references, a reference clip | text, opening frame, references (no clip) | text, references, a reference clip (4 to 30 s). **No opening-frame route**: a frame alone is refused, and beside references it goes as a tagged first reference |
| Price | $0.08 a second; $0.04 until 2027-01-01 00:00 UTC | $0.08 a second; fal's page says $0.04 until 2027-01-01 08:00 UTC | $0.08 a second | $0.08 a second |
| A sent clip | billed too: its own seconds at the same rate | billed too | not sent | free, as are pictures and tracks |

All four: 720p only (24 fps), 4 to 30 whole seconds, 16:9, 9:16, 1:1, 4:3, 3:4 and
21:9. **Sound is always on**; no field turns it off. No seed. Up to 20
pictures in all (direct keeps two of them for the opening and closing frames)
and up to 5 voice tracks.

What was measured (2026-12-20): one 4-second text render on fal, delivered
4.000 s at 720x1280 with a sound track, in 23 s, no content credentials. On
Meta direct only the wrong-key answer is measured; no take has rendered
there yet, and no reference, frame or clip route has rendered on either.
On those two no charge is reported, so `get_usage` shows quotes, not actuals.
The EvoLink row (added 2026-12-21) has no settled charge yet either. Runway
reports its bill: one 4-second text render on 2026-12-25 was quoted and billed
$0.32, 720x1280, in 25 s, with a sound track that was almost silent. Its
references are published only.
Say "published, not measured" when you quote a price.

## The legend does the tagging

Muse names its inputs `@Image1`, `@Image2`, `@Audio1` in the order they are
sent, and Meta's guide says to give each one its job. LOTGEN writes that for
you on all four routes: the legend tags each pack picture with its role, and the
opening and closing frames with theirs (`lotgen-refs`, the tagged legend).
In the shot's own words, name subjects by role and give a person a name the
first time ("Maya, the woman in the reference"), then use the name. Do not
add `@ImageN` tags yourself: the numbers move when the pack changes.

## How Meta says to write for it

These come from Meta's own prompting guide for Muse Video 2
(dev.meta.ai/docs/skills/muse-video-2-guide.md, read 2026-12-20). They are
Meta's advice, not LOTGEN measurements.

**Describe only what is seen and heard.** Production notes ("add a title card
later", "trim this part", "narration goes here") get rendered into the clip.
Say what you want, not what you do not: "in a blue suit", not "not in
scrubs"; naming an unwanted thing can bring it in.

**Sound, because it is always on.**
- Characters may talk when the prompt has no lines. For a silent shot, write
  "no speech".
- "No music" is sometimes ignored. When silence or one music bed across the
  ad matters, plan to replace the sound in the edit (an assembly music bed,
  or the editor), not to fix it by re-rendering.
- Add these only when you want them; a prompt full of restrictions is worse.
- Dialogue: the exact line in quotes, once, with who says it.
- With a voice track, bind it: "Maya speaks with the voice of the voice
  reference and says, "Welcome back."" Leave out voice adjectives ("deep",
  "warm"): the model follows the adjectives instead of the track. A voice
  track of 10 to 12 seconds matches best. Two similar voices (same gender)
  blend into one: give each speaker their own shot.

**Length.** About 10 seconds is where it follows a prompt best. Up to about
29 seconds with no dialogue, one take beats splitting it. A long take with
many beats drops or reorders some, and from about 20 seconds may add a jump
cut: ask for "one continuous shot, no cuts" and check. Watch the second half
of anything over 12 seconds before keeping it.

**Continuous action, and extending.** Chaining from the last frame
(`continuity_mode: last_frame_i2v`) carries one picture, not the sound or the context. Meta's
fix for a long continuous scene is to extend the previous clip, which LOTGEN
does on the EvoLink route only: `continuity_mode` native_extend makes the
shot the next seconds of the previous shot's finished take. The new take
holds only the new seconds; the source take's seconds are billed beside them
(so extending a 10 s take by 8 s bills 18 s); the shape follows the source;
the shot takes no opening frame or reference clip, and it waits for the
source to finish. Meta's advice for it:
- Keep the character references on every extended shot, including people
  already on screen, or faces, outfits and voices drift within a few clips.
- Plan the whole scene first: the first clip does not know what comes next.
- Start the prompt with "Continue seamlessly ..." for one continuous action,
  or "Hard cut to ..." for a new shot that keeps the people and sound.
  Call the clip being extended "the previous video".
- Fewer, longer extensions: each handoff dulls the sound a little and
  shifts the colour.
- A different speaker's voice track on the next shot can pick up the
  previous speaker's voice; check the voice on every extended shot.

Off EvoLink, for one continuous action prefer one longer take (up to 30 s)
over two chained shots, and chain only across a real cut.

**On-screen words.** Quote every word that must appear, say which surface it
is on and the reading order, and say the lettering stays unchanged as the
camera moves. Read it on the take (`view_take`). If it is still misspelt, put
the words on as an overlay (`set_text_overlay`) instead of re-rendering.

**References.**
- A multi-angle sheet beats one photo, for a person and for a product (front,
  side, back, close-ups of the label): a product map or character map is
  exactly that (`lotgen-map`).
- Fewer subjects hold detail better: about 10 or fewer distinct subjects when
  fine detail matters. Above about 12 people, faces and accessories drift.
- Pictures outweigh contradictory text, and a conflicting frame can override
  a sheet: fix the pictures before rewording.
- A room photo must be named as the setting ("the scene takes place in the
  room from the location map"), or it can turn up as a poster on the wall.
- Opening frame: say the clip opens on it, then describe the action and the
  camera. Closing frame: say how the action reaches it, and check for a cut
  into it.

**Light and props.** It tends to add fill light: lock a dark or contrasty
look with an opening frame made on an image model. In action, props vanish
from hands and damage resets after a cut: name what each person holds and
keep fast action in short shots. A "static camera" on fast motion rarely
holds; big camera moves cost fine detail.

**A reference clip (EvoLink, fal and Runway).** On EvoLink and fal it is billed
for its own seconds on top of the output; on Runway it is free. Meta says: state the edit plainly ("make the jacket red"); never
stack "preserve 100%, only change X", which can return an unchanged copy;
and for a restyle write "restyle the reference video, do not continue it".

**Takes.** One take does not tell you whether a prompt works. Extra takes
are a cost, not a default; they pay off most for copying a motion.
