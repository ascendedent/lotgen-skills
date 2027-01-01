# A PERSON ON SEEDANCE 2.x: ARK REFUSES A FACE IT DID NOT MAKE

Seedance 2.5 and the 2.0 series on the direct ARK key (provider `seedance`)
refuse any picture that looks like a real person: an opening frame, a chained
last frame, a creator plate sent as a reference. The job fails in seconds with
"the input image ... may contain real person" (ARK's
`InputImageSensitiveContentDetected.PrivacyInformation`), nothing is charged,
and re-sending or rewording does not change it. A photorealistic generated
person counts. The quote does not warn yet, so this is on you.

ARK makes three exceptions (BytePlus's portrait asset guide,
docs.byteplus.com/en/docs/ModelArk/seedance-portrait-asset-guide, updated
2026-11-02, read 2026-11-12):

1. **Its own outputs, on the same ARK account, untouched, within 30 days.** A
   Seedance 2.x video with a face, **the last frame ARK hands back with it**, and
   a Seedream 5.0 **text-to-image** picture. Cross-platform, cross-account,
   edited, compressed or expired files lose the trust.
   **Text-to-image means NO reference pictures of any kind, product photos
   included.** BytePlus trusts "Seedream 5.0 lite/pro/flash text-to-image"
   only; image-to-image is not on the list. The 2026-11-12 bake-off hit it
   twice: S5's Seedream still (a woman holding the spray can, made on the same
   key WITH the can's ref pack) was refused as an opening frame, unedited,
   minutes old. BytePlus also warns that "compressing or forwarding files may
   invalidate trust".
2. **ByteDance's Digital Character Library**: free preset virtual people,
   picked in the ARK console (Model Playground, Digital Character Library;
   one-time agreement), each picture an id like `asset-20260410114236-8cdfz`,
   sent as `asset://<id>`. BytePlus has no API to browse it, so LOTGEN keeps
   the console's 221 American characters with their tags in English:
   `list_ark_characters` filters them by gender, age, ethnicity, looks, build,
   hair, skin, eyes, facial hair and words (occupation, backstory). Match the
   brief's person and let the user choose: in claude.ai the matches come back
   as a card of portraits with a button each. Always pass the shot's
   `scene_id` (add the shot first): that button then puts the person on the
   shot, with nothing for the user to approve. A user can also paste
   an id from the console. Seen working 2026-11-12: a 40-year-old character
   with the spray can's two-picture pack, direct Seedance 2.5, same face in
   every frame, the label readable, $1.17 billed as quoted. Documented as a
   reference picture only; whether it can open a shot as its first frame is
   not confirmed. The prompt names it "Image 1", never by its id. An OPTION, never
   a requirement: it is ByteDance's stock cast, not the brand's creator, and
   other ARK customers can use the same face. Say that before offering it.
   **First, once per ARK account:** the account owner accepts BytePlus's
   Asset Library terms (ARK console, Model activation, "Open material asset
   library permission"). Until then ARK refuses the character with "Your
   account has not activated the Asset Service", before anything is charged
   (seen 2026-11-12). It is a legal agreement: the owner clicks it, not you.
   **How, in LOTGEN (since 2026-11-12):** pick with `list_ark_characters`
   (or take the user's id), then put the row's asset ids on the shot with
   `ark_characters` on `add_scene` or `update_scene`
   (several people, several ids). Keep the shot on provider `seedance`;
   every other model ignores it and the quote says so. It cannot share a
   shot with an opening frame (the quote blocks that), so describe the scene
   in words and let the pack carry the product. LOTGEN appends which Image
   number the person is. Not yet seen on a paid render: check the first take.
3. **A real person verified in the ARK console**, passed the same way: the
   person scans an invitation, logs in to their own BytePlus account and
   passes face verification; the account needs real-name or enterprise
   verification. Console-only on the free tier. Not sent by LOTGEN yet.

(BytePlus also has a private virtual avatar library for your OWN invented
people, which must not resemble a real person. It needs enterprise
verification and a paid tier for the API, so it is the owner's decision, not
something to suggest mid-lot.)

So for a shot with a person in it on Seedance 2.5:

| the shot | where it renders |
|--|--|
| no person in any picture it sends (product, hands with no face, text only) | ARK, at the ARK price |
| opens on, chains from, or references a person **ARK made on this key** | ARK, if the whole chain stayed on ARK (below) |
| opens on, chains from, or references a person made anywhere else | EvoLink's `seedance-2.5`, which took a generated woman's chained frame on 2026-10-14 (one measurement; its own policy is unpublished) |
| opens on a Seedream still of a person that was made WITH any reference picture (a person holding the product, made with the product's pack) | **not ARK**: refused, 2026-11-12. EvoLink's `seedance-2.5`, or Kling 4.0 with the person and the product as two references (below) |

**A lot with `content_filter_off`** (`update_lot`, `lotgen-cost`) relaxes the
provider's content filter only on EvoLink's Seedance 2.0 and 2.5 and HappyWan and its Prime, at 1.1x.
ARK's Seedance has no such switch, so a shot that needs it renders on EvoLink.

**A motion clip or a reference track** (`set_scene_refs`, `lotgen-refs`):
Seedance 2.0 and 2.5 take both on every route (EvoLink, fal, ARK), on their
reference route. A track also goes to MAGI-2, Wan 3.0, HappyWan and FLUX.3.1
Video (lotgen-voice has each one's limits); any other model's quote refuses
it by name.
A clip also goes to the motion rows (Kling 3.0 Motion Control, Wan Animate
Move and Replace, Wan Motion) and Kling O3 Reference. On Seedance the clip's
seconds are billed; a track costs nothing extra.

**The person-plus-product trap.** The shot an ad needs most, a person holding
the product, is the one ARK cannot open on: the product needs its reference
pictures to come out right, and a still made with reference pictures is not
trusted. No route is the default: pick by what the shot needs, and tell the
user which and why:

- **Kling 4.0** (`kling-4.0` direct, `kling/v4` on fal, EvoLink) sends an
  opening frame and the person and product references together, or the two
  references alone.
- **EvoLink's `seedance-2.5`**, opening on the still with both in it; the
  frame goes as a tagged first reference, so the clip opens on a close
  redraw of it.
- **Gemini Omni** (`omni`) sends the frame and up to three references in one
  request, the frame as an input picture rather than a locked first frame.
- **ARK**, opening on a Seedream still of the person made from words alone,
  with the product described in words. Warn first: with no reference picture
  the product's label and shape drift.
- **ByteDance's character library** (exception 2), when the user is happy
  with a stock face: `ark_characters` on the shot, the product's pack as its
  references, no opening frame. Warn that it is not their creator and that
  other ARK customers can cast the same one.

**To keep a person on ARK, make the person on ARK.** Compose the creator plate
as a still on `seedream` from text alone, no
references, and use that file as it came back: no `edit_still`, no upscale,
crop, reframe or text layer on any picture with the face in it. Then render the
first video shot of the chain on ARK, and chain the rest on ARK so each shot
opens on the last frame ARK returned. One shot rendered on EvoLink in the
middle of the chain breaks it for every shot after.

**Measured 2026-10-14:** an ARK take of a photorealistic woman, then a shot
chained from the last frame ARK returned with it, both on Seedance 2.5 on the
same key. LOTGEN stored that frame and sent it back, and ARK accepted it: same
woman, same kitchen, $0.4155 actual = quote. A Seedream 5.0 plate on ARK is
still unmeasured (the image model was not switched on); if ARK refuses the
first shot built on one, the lot's person shots go to EvoLink, and say so.
A character map (lotgen-map) made on `seedream` from words alone, with no
`creator_asset_id`, is the same kind of picture, and cast as the creator it
is the plate.
