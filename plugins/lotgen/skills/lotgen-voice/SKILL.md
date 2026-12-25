---
name: lotgen-voice
description: >
  Anything spoken in LOTGEN: choose a voice, narrate a silent clip, lipsync a face, voice
  an explainer, add a music bed. "Add a voiceover", "make her say this", "lip sync". To
  write the words use lotgen-script; for a song as the content, lotgen-song. Use when the
  user says "add a voiceover", "make her say this", "narrate it", "which voices do we
  have", "dub this", "lip sync", "read the script over the b-roll", "use this voice / song
  as a reference", "make it move to this track", or asks why a spoken shot was refused.
  Two of these passes are free ffmpeg and one is priced by the length of the AUDIO rather
  than the clip; knowing which is the whole skill.
---

# Voice

There are two ways to get a voice onto a picture in this product and they cost
very different amounts. **Most of the time the free one is the right one.**

---

## THE FREE PATH, AND WHY IT EXISTS

`narrate_take` lays a voice track over a rendered clip. It is an **ffmpeg mix,
not a render** — nothing is sent to a provider and nothing is billed.

That is what makes a narrated explainer or a voice-over b-roll shot possible
**without paying a native-audio model to speak**. The sequence:

1. Render the line as a **spoken shot**, on one of the workspace's own voices.
2. Render the picture **silent**, as an ordinary shot.
3. `narrate_take` to mix them. Free.

**Neither side is trimmed.** When the line outlasts the picture the last frame
is held; when the picture outlasts the line it runs to its end and the tail is
silent. The silent take survives, and the export carries both.

`mix_explainer` is the same idea across a whole lot: lay each finished voice
over its finished picture, free, and **idempotent** — re-running replaces
rather than accumulates, so call it again as more takes land. Beats still
missing a half are named rather than silently skipped, so read what comes back
instead of assuming a quiet run means a complete one.

---

## THE PAID PATH, AND WHAT IT IS FOR

`lipsync_take` is for when the **face has to move**. Narration over a shot of
a product does not need it. A person on camera saying the line does.

Two inputs: a face — a still, or a rendered clip from `list_assets` — and a
voice, which is an audio asset, usually a spoken shot rendered in the same lot.

**Two products share one endpoint and the tier decides which:**

| tier kind | what it does | what it leaves behind |
|--|--|--|
| still-to-talking | makes a **still** talk | a **new shot** beside the still — a clip cannot be a take of a photograph, and the still stays a still |
| clip re-voice | re-voices an existing **clip** in place | **another take** of the same shot — this is localisation: same shot, new words |

Those are not interchangeable and they do different things to the lot's
shape. Read which one the tier is before calling, and use `dry_run` — it says
the quote **and whether a shot is about to be added**.

**It is priced per OUTPUT second, and the output's length is not the face's.**
A long script over a short clip costs what the script costs. This is the
single most common pricing surprise here: people quote it against the clip
they can see. An audio asset with no measured duration cannot be quoted at
all.

How the quote reads the length depends on the tier:

- **still-to-talking** (sync_v3_image) is quoted on the audio's length,
  because fal says its output matches the audio.
- **fabric_2** (VEED Fabric 2.0, a still to talking, on the fal key) takes up
  to 300 seconds of voice and delivers 720p in the picture's own shape. $0.10
  a second of voice, quoted in whole seconds. Measured 2026-12-25: 3 s of
  voice came back 3.00 s long and fal counted 3 seconds. How it handles a
  long voice has not been tried.
- **omnihuman_2** (OmniHuman 2.0, a still to talking with the head and
  body moving to the voice) runs on the EvoLink key, not fal. It takes 4 to
  300 seconds of voice and is refused outside that before anything is made.
  It is quoted on the voice plus 0.1 s, about $0.074 a second, because
  EvoLink bills the clip's length rounded up to a tenth of a second.
  Published, not yet measured against a bill.
- **omnihuman_2_direct** is the same model direct from BytePlus, on a
  BytePlus Vision AI key (not the ModelArk key Seedance uses). Prefer it
  when that key is in the workspace, the way direct providers come first.
  About $0.07 a second on the voice plus 0.1 s, a figure BytePlus's own
  team uses and that states no rounding rule; not yet measured against a
  bill. Nothing refuses a voice length at the door here; BytePlus does.
- **pixverse** (the cheap clip re-voice) is quoted on the voice: its
  output is as long as the audio, and fal bills it in whole seconds with
  five the least. Measured 2026-10-16 (job 3a93c758): a 10.04 s clip and
  4.06 s of voice came back 4.125 s long, and fal billed $0.20, five
  seconds at $0.04. So a short part costs $0.20 whatever clip it goes on,
  and a 6 s part costs seven seconds.
- **sync_v2 and veed_v2** (the other clip re-voices) are quoted on the
  longer of the clip and the voice, which can only over-quote: neither has
  been measured.

---

## ONE VOICE FOR THE WHOLE CUT

**Only for faces whose performance does not matter** (a still portrait, a
far shot, a face that barely moves): on a talking clip a separately read line
does not match the gestures, so use the chosen-voice flow below instead.
A cut where several such shots speak in turn sounds best read as one
line by one voice, not one render per shot: the breaths, the pace and the
room tone carry across the cuts. `lipsync_take` takes a **range** of the
voice for exactly this.

- `audio_start_sec` and `audio_end_sec` are seconds of the audio asset.
  Left out, the range is the whole file; leave out only the end and it runs
  to the voice's end.
- **The quote prices the range, not the file**, and the worker cuts the
  range before it sends, so the provider only ever hears the part quoted.
  The job's prompt names the range ("0s to 4.06s of the voice").
- **Refused, by name, before anything spends:** a voice with no measured
  duration, a range that starts or ends outside the voice, a range under
  0.5 s, or a value that is not a number.

The pattern:

1. Write every shot's line in cut order and render them as **one** spoken
   shot. One voice, one per-character bill.
2. Find where each shot's words fall in that voice. The API has the word
   timings at `GET /v1/assets/:id/words` (each word with its start and end,
   in milliseconds). **No MCP tool returns them yet**, so from an MCP
   session take the boundaries from listening, or from the silences
   between lines, and cut halfway through each pause so the parts tile the
   file with nothing dropped. The LOTGEN Premiere panel does this step
   itself, by word.
3. For each A-roll shot whose mouth is on screen, `lipsync_take` with its
   clip, the one voice, and that shot's range. `dry_run` first: each quote
   is that part's own. A shot with no face in it (hands, the product, an
   empty room) needs no lipsync: its part of the voice simply plays under
   it, which is also the only way such a shot sounds like the others.
4. Lay the one voice under the whole cut in the editor, and mount each
   re-voiced take on its shot with `select_variant`. A re-voiced take keeps
   its own sound track beside the clip, so it can also play on its own.

A part longer than the picture it goes on cannot fit that picture; give the
shot the time or move the cut, before spending on it.

---

## ONE PERSON, ONE VOICE, ONE ACCENT

A clip model that makes its own sound (Seedance with `with_audio`) invents a
new voice on every clip. Across a twelve-row family ad (2026-11-18 to 20) the
grandmother sounded different in every row. A voice changer was then run over
the approved clips to even them out, and it flattened the light
Mexican-American accent her persona called for. The person asked for the
original reads back, and the cut ended up with two voices for one woman.

### One way to hold one voice: a chosen voice, the clip's own performance

A talking clip can keep its model's own performance and still speak in one
chosen voice across every shot. It suits a
person who speaks in several clips. Pick the voice from `list_voices`
(`eleven`; the workspace's own designed or cloned voices, or the library),
matching it to the person's apparent age, gender and energy from their
still (`view_take`), by each voice's labels and description; the person
listens to its preview link and chooses, since you cannot hear.

**For each talking clip:**

1. **The reference line.** Render an audio shot in the chosen voice saying
   that clip's line (a spoken shot with `voice` `voice_id`).
2. **The clip, with sound,** on a model that takes reference audio
   (HappyWan, Seedance 2.x or Wan 3.0, below), with that line attached as
   its reference audio (`set_scene_refs`, named in the prompt as below).
   The model performs the line itself, so gestures, cadence and lips belong
   together. **A track costs an exact opening frame:** reference audio
   rides only on a model's reference route, so a shot with a track goes
   there and its opening and closing frames are sent as reference pictures
   and redrawn, not held (measured on Seedance 2.5 on EvoLink, 2026-12-21:
   with one track the opening drifted to a mean difference of 12.9 with a
   quarter of the frame moved; the same frames without it held at about 1).
   The quote says so ("reference audio turns the frames into references").
   When the opening must be exact (the room, the product), leave the track
   off and render the clip with sound from its frames: step 3 still puts it
   in the chosen voice.
3. **Re-voice the clip's own soundtrack** into the chosen voice: an audio
   shot with `voice` `voice_id` (the chosen voice) and `source_asset_id`
   (the clip's audio asset: `list_assets`, kind audio, same job). It keeps
   the delivery and timing (measured 2026-12-21: envelope correlation 0.96
   at 0 ms), takes about 2 s and costs about $0.02 for 10 s.
4. **Mix it on**: `narrate_take` with the clip and the re-voiced line.
   Free. `match_room` is an option, never a default step: offer it only
   when the person complains about the voice's quality ("it sounds like it
   was recorded on a potato"), not for a general "sounds off". Before
   running it, say three things: it will never be perfect, the time is
   likely not worth it over shipping, and people watching on a phone likely
   will not notice. If they still want it, run `narrate_take` again with
   `match_room` true: the voice is EQ-matched to the clip's room with a light
   room reverb and its loudness.

**Rules for a talking clip:**

- **Never lip-sync a separately read line onto a talking clip.** Its
  cadence does not match the gestures (tested 2026-12-21). `lipsync_take`
  fits only a face whose performance does not matter; pixverse also trims
  the clip to the voice's length.
- **Never use a take's own soundtrack as the reference for the next take.**
  A copy of a copy degrades with every generation. The reference is always
  the clean line in the chosen voice (step 1).
- **The accent lives in the voice and the read.** Pick a voice that already
  has it; write it into the prompt's voice words the same way on every clip
  (*"a warm, slightly husky voice with a light Mexican-American accent"*).
  The person listens to the re-voiced line for accent, not only timbre.

**Without a chosen voice**, the clip model makes its own voice on every clip
and it will drift. Describe the voice in the same words on every clip and
keep the `seed` the same where the model takes one (on Wan 3.0 a fixed seed
held one voice across three rows by one listener's ear, 2026-12-03). Do not
feed one take's soundtrack in as the next take's reference to hold it.

### The reference track itself

- **One track holds one person**: a track with two voices in it gives its
  first voice to whoever speaks first in the new take (three attempts on
  Seedance 2.5 and MAGI-2, 2026-12-03, each man came out in the other's
  voice). Two people, two reference lines.
- **Name the track in the prompt** on every row: *"`@Audio1` is Dana's
  voice: she speaks in exactly the voice of the audio reference, the same
  timbre, age, pitch and accent, but says only the words above, not the
  words in the reference."* Two people, two tracks, attached in the order of
  their numbers: *"`@Audio1` is Dana's voice and `@Audio2` is Ray's voice …
  only the person speaking moves their lips."* MEASURED 2026-12-03 on
  Seedance 2.5 (EvoLink, 720p) and MAGI-2 (Sand AI direct) with 13.7 s
  voice-provider lines as the tracks: by one listener's ear every voice
  matched its track closely, row to row and in a two-person row, and the
  spoken words were the prompt's. Whatever the track holds is copied, so
  the person approves the voice before it goes on a row.
- A track once attached changes every later render of that shot. To take a
  wrong one off, `set_scene_refs` with `detach_asset_id` (the track's id
  from `get_project`) instead of `url`; free, and no new shot is needed.
- **A second character keeps their own voice**, chosen the same way. One
  changer pass over a two-person clip turns both of them into one voice.

---

## VOICES: CHECK THE WORKSPACE HAS ANY

`list_voices` groups by whose they are — the customer's own cloned voices,
ones added from the provider's library, and the ones that ship as standard.

**Read the source field before trusting the list.** If it says the workspace
is seeing the shipped list only, that workspace has **never synced** and the
customer's own voices are not in what you just read. Call `refresh_voices`,
then ask again. Choosing a voice from an unsynced list means telling a
customer they do not have the voice they cloned last week.

---

## WHICH SPEECH MODEL

A spoken shot runs on Eleven v3 (`model: "eleven_v3"`) unless you set the shot's `model`.
`list_provider_models` (provider `eleven`) lists the rest, and one row's
`pricing_note` says it is **the newest speech model**: today that is
Eleven v4 (ElevenLabs, 2026-09-28).

- **A person on camera, or any read a listener called robotic: set
  `model: "eleven_v4"`** with `update_scene` before rendering the line.
  ElevenLabs calls it a net upgrade on v3 in almost every case and its most
  faithful to a cloned voice.
- **It costs what v3 costs**, one credit a character; v4 Turbo
  (`model: "eleven_v4_turbo"`) is half. Both are published rates, **not measured here yet**: read the first
  line's actual cost against its quote.
- **No `style` and no `speed` on v4.** ElevenLabs removed both controls, so
  they are not sent; `stability` and `similarity` still are. Pace a v4 read
  with punctuation and tags, not a number.
- **Audio tags work**, in square brackets, as on v3 (`[whispering]`,
  `[sigh]`, `[soft chuckle]`). ElevenLabs says the model does not always
  follow them, so listen.
- **A voice made with Voice Design may sound worse on v4** than on v3
  (ElevenLabs' own note). Audition a designed voice on both before a job;
  a cloned voice is where v4 is strongest.
- **Speaking another language, v4 drops the voice's own accent** and speaks
  the target language natively. That is deliberate on their side. An accent
  the persona needs must already be in the voice and the line's language.
- The default stays v3 because the caption timing and the faceless voice
  settings were measured on it. Word timing on v4 is unmeasured.

---

## AN EXPLAINER'S VOICE

`voice_explainer` renders **every beat's narration line in one call**, as
ordinary spoken renders — quoted, capped and provenanced like anything else.
Priced **per character**, so the script length is the bill and it can be known
exactly before spending.

It **skips beats with no line or no voice chosen, and names them.** That list
is the thing to read: a silent beat is usually a script gap rather than a
choice, and it is cheaper to notice before the mix than after.

Then `mix_explainer`, which is free. Voice first, mix second, and the mix can
be run again as later takes land.

---

## THE ORDER, FOR A TALKING SHOT

1. Decide how the voice is held: a chosen voice with the clip's own
   performance ("one person, one voice, one accent" above), or the model's
   own voice described the same way on every clip.
2. Write the line. A spoken shot's script is the thing being billed on the
   per-character passes, so it is worth tightening before rendering, not after.
3. If the talking shot must hold an exact room or a readable product, give
   it an approved opening still first (`set_start_frame`; `lotgen-map`).
4. With a chosen voice: render the reference line in it, render the clip
   with sound and that line as reference audio, re-voice the clip's own
   soundtrack into the voice, then `narrate_take` (`match_room` only if the
   person complains about the voice's quality, step 4 above).
   Without one: render the clip with sound, the voice described in the same
   words as every other clip of that person.
5. `get_job` to follow each step. `select_variant` if the new take should
   be the shot's answer.

A shot with a voice over pictures nobody speaks in (b-roll, hands, an empty
room) is the free path at the top: render the picture silent, render the
line, `narrate_take`.

---

## WHAT REFUSES, AND WHY IT IS RIGHT TO

- **A capture style that records nobody speaking** refuses a talking-head
  script by name, before anything is created. Six of them do — three record
  nobody speaking and three have the operator's face behind the lens. That is
  a real conflict between what the camera IS and what the shot is doing, not a
  quirk to work around: pick a different capture style or a different shot.
- **An unmeasured audio asset** cannot be quoted for lipsync, and a
  lipsync range outside the voice, or under 0.5 s, is refused.
- **A beat with no line or no voice** is skipped and named by
  `voice_explainer`.

Read the refusal. Every one of them names the gap.

---

## A TRACK THE CLIP SHOULD FOLLOW: REFERENCE AUDIO

A third way, and it is not a voice pass at all: an mp3 or wav attached to the
shot as **reference audio**, which Seedance 2.0 and 2.5, MAGI-2, Wan 3.0,
HappyWan and FLUX.3.1 Video render the clip from.
A voice to speak in, a song to move to, a sound to sync with.

- **Seedance 2.0 and 2.5** (EvoLink, fal, ARK direct), **MAGI-2** (EvoLink,
  Sand AI direct) and **Wan 3.0 and HappyWan**, standard and Prime (EvoLink,
  Alibaba direct, since 2026-12-10) and **FLUX.3.1 Video** (bfl_video, a
  track counts among its eight references, and never beside an opening
  frame) **take it**, at no extra charge. Any other model refuses the render
  by name rather than ignoring the track.
  Measured on Seedance 2.5 on EvoLink and MAGI-2 on Sand AI (2026-12-03, see
  "the reference track itself" above), and on Wan 3.0 (Alibaba direct and EvoLink) and
  HappyWan (Alibaba direct) on 2026-12-10; the other routes, FLUX.3.1
  Video among them, are unrun.
- **Wan 3.0 without a track: a fixed seed held its voice.** Three
  rows with different lines, the same `seed`, the same reference picture and
  the voice described in the same words (2026-12-03, Wan 3.0 on the direct
  Alibaba key): one listener heard the same person in all three. Three rows,
  one voice; the seed is the lever, so keep it and the voice words identical
  on every row of that character.
- **Attach it like any reference**: `set_scene_refs` with the file's URL,
  `import_from_drive` into the shot, or the editor's reference strip. At most
  15 MB (12 MB through the editor's upload).
- **2.0** takes up to 3 tracks of 2 to 15 s, 15 s in all, and only beside a
  reference picture or clip. **2.5** takes up to 10 of 2 to 30 s, 30 s in
  all, and a track alone is fine. **Wan 3.0** takes up to 5 of 1 to 15 s, 15 s
  in all; **HappyWan** up to 10 of 2 to 45 s, 45 s in all; both alone or
  beside pictures, and the prompt names them `Audio 1`, `Audio 2` in order.
- **Turn `with_audio` on** if the clip should come back with sound, and say
  in the prompt what the track is for (*"she speaks in the voice of the audio
  reference"*, *"the cuts land on the beats of the music in the audio
  reference"*; on fal cite it as `@Audio1`).
- **Wan 3.0 pastes the track; HappyWan re-speaks it** (measured 2026-12-10,
  one take each). Wan 3.0, on both routes, returned the uploaded recording
  itself, untouched, starting 0.7 s in, with no other sound in the clip: use
  it when that exact recording must be heard, and leave room for the 0.7 s.
  HappyWan spoke the same words in a similar voice under the scene's own
  sound, so it is a performance, not the file.
- **On Seedance it guides, it does not paste.** The model generates the clip
  and its sound under the track's influence; whether the output carries the
  track itself,
  word for word, has not been measured (2026-11-18). When the exact recording
  has to be heard, render silent and use the free mix (`narrate_take`) or
  `lipsync_take` as above.
- A track is not a voice-change source or a music bed. Those arrive through
  their own doors and are never sent to the model as reference audio.

---

## A SONG IS NOT A BED

When the song IS the content (a jingle, a music video, a product song),
that is `lotgen-song`: Suno, through EvoLink. Music under a voice, an ad or
an explainer stays here, on ElevenLabs; never send a bed to Suno.

---

## MUSIC, EFFECTS, AND A CLEAN VOICE

The same ElevenLabs key makes more than speech.

- **A bed or an effect is a sound shot.** `add_scene` with kind audio and
  `sound` set: music with its length in seconds (the cut's length; 3 to
  300, instrumental unless you say otherwise), or an effect (0.5 to 30
  seconds, or let the model pick). The prompt describes the sound ("warm
  acoustic guitar, slow, hopeful"; "a drawer slides shut") and is not read
  aloud. `render_scene` makes it; dry_run quotes first. Both bill the
  workspace's ElevenLabs plan credits: an effect 10 a second (measured
  2026-10-15), music about 900 a minute (ElevenLabs names no cost for
  music, so the job shows no actual cost; the account's usage page does).
- **A clip scored with music it was told not to have** keeps its picture:
  `isolate_voice` on the take returns the speech alone as a sound take of
  the same shot, at 1000 plan credits a minute of the take (measured). Lay it on the dialogue
  track in the editor.
- **An episode's assembly does not take a generated bed.** Its disclosure
  says the music is not generated, so `assemble_episode` names the
  difference and waits; upload a licensed track for an episode, or lay the
  generated bed in Premiere. A song that IS the content is the one exception:
  `song_asset_id` (`lotgen-song`).

---

## CHECKLIST

1. Does the face need to move? If not, the free path is the answer.
2. Has this workspace ever synced its voices?
3. For lipsync: is the price read against the right length (the voice's for a still and for pixverse, the longer of clip and voice for sync_v2 and veed_v2)?
   On a voice-over, does each shot's range cover its words, and nothing more?
4. For an explainer: did `voice_explainer` name any skipped beats?
5. Did you re-run `mix_explainer` after the last take landed?
6. A person who speaks in more than one clip: is each clip's reference line
   a clean line in one voice (never a take's soundtrack), with the accent
   written the same way into every read? No separately read line
   lip-synced onto a talking clip?
