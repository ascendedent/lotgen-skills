---
name: lotgen-assets
description: >
  Products, brand kits and files in LOTGEN: save a product and its photos, build a brand
  kit from a site, move files to and from Google Drive. "Use our branding", "import from
  Drive", "save this product". To put a picture on a shot, use lotgen-refs. Use when the
  user says "here is our product page", "use our branding", "import from Drive", "send it
  to Drive", "save this product", "get our logo", "use these photos", "here are my
  selfies", attaches a picture to the chat for LOTGEN to use, or asks why a Drive import
  found nothing or why an upload link failed. Nothing here renders or spends.
---

# Assets

Everything in this file is **free**. Reading a page, saving a product, building
a brand kit, importing and exporting all cost nothing — they move and record
material rather than generating it.

---

## READING A PAGE: DETERMINISTIC, AND HONEST WHEN THIN

`extract_product` reads a public product page into a brief — name, summary,
selling points, price, photos. `create_brand_kit_from_url` does the same for a
brand: the mark, the one colour the site states about itself, the brand name.

**Neither calls a model.** They read schema.org, OpenGraph and meta tags. That
is the important property: **a page carrying nothing structured returns a thin
brief rather than invented copy.** What came back names its own sources, so
read that rather than assuming a full brief.

Two failures to expect and handle rather than retry:

- **Many large storefronts block automated readers.** When that happens, do not
  keep trying and do not fabricate. Write the brief yourself with the user, and
  pass it directly to the lot builder.
- **A logo that will not download** is named, and the kit is still made. That
  is not a failed call.

A thin result is information. Tell the user the page gave up little and offer
to write it together; do not paper over it with plausible marketing copy,
which is exactly what these tools were built to avoid.

---

## SAVING, SO THE NEXT AD STARTS FROM SOMETHING

```
extract_product   read the page          → a brief
save_product      keep it                → later ads start here, not blank
add_product_images attach photos or clips → downloaded ONCE into the workspace
```

Pictures from `add_product_images` land as Other with the reason "From the
page, not sorted yet" unless you name a `role`. Look at them and tag them.

**A clip of the product in use goes on the product too.** Demo footage from a
DAM or a shoot (the grip, the trigger, the spray) is the reference a model
needs to get the mechanism right. Pass its URL to `add_product_images` with
`role: how_it_works` (a clip is never a packshot or a product map; 32MB at
most by URL), and every lot built on a model that takes a reference video
sends it. For one shot only, `set_scene_refs` puts the URL on that shot as a
motion reference, and the prompt says what to take from it (@Video1).

**Attached images are downloaded once and then reused by reference.** So an ad
still builds after the source page has gone — which is the whole reason to
attach them rather than pass URLs each time. **URLs that fail are named, never
swallowed**; read that list rather than assuming everything landed.

`list_products` and `get_product` find what is already there. Check before
extracting a page again.

### A PRODUCT IS ONE THING THE BRAND SELLS, SAVED ONCE

The product library is what every list of "things to advertise" reads. A row
that is not a product shows up there as one, and a second row for the same
product splits its lots and photos in two. So:

- **One product per real product.** `list_products` first; if the name is
  there, add to that one. `save_product` refuses a name already in the
  library.
- **Never a per-ad copy of a product.** What one ad says about it (the angle,
  the offer, the occasion) is the lot's brief and its shots, not a new product.
- **One ad's material is never a product.** `save_product` refuses names that
  say so ("product refs", "REF ONLY", "not a product", "working stills",
  "character sheet", "location map", "VO tracks"). Each kind has a home:

A file on your machine for one ad goes straight where it belongs with
`upload_references`: name the `destination` (the lot, one shot, a shot's
opening frame or audio, or the creators) and run the curl lines it gives
back. That is the whole job; no product is involved.

```
stills or clips for one lot   → upload_references to the lot, then
                                create_ref_pack and apply_ref_pack
stills or clips for one shot  → upload_references to the shot, or
                                set_scene_refs by URL
the picture a shot opens on   → upload_references as its opening frame
takes from another lot        → already in the workspace: pass their asset
                                ids to create_ref_pack or set_start_frame
a person, a character sheet   → upload_references to the creators, or
                                cast_creator; save_character_map for a sheet
a room or a set               → a location map: create_location_map, then
                                cast_location; a photo of it goes on the lot
a voice or music track        → upload_references to the shot (reference
                                audio, mp3 or wav) or as its audio
a prop that is not for sale   → the shot's words, or a reference on the lot
```

The same destinations work from Google Drive (import_from_drive) and, with no
shell, from Assets > References in the web app (then list_references).

A row already in the library that is one of these: say which, and with the
person's go, `archive_product` it. Nothing is deleted, and lots built from it
keep working.

---

## FILES ON THIS MACHINE, AND WHAT EACH PICTURE IS

A URL goes through `add_product_images`. A file that exists only on the user's
disk does not, and **never write a file into a tool call as base64**: one photo
is hundreds of thousands of tokens. Product photography is below; anything
else (one ad's stills, a face, a track) is `upload_references`, above, which
works the same way and makes no product.

```
upload_product_assets   one link per file    → a curl line for each
(run each curl line)    the shell posts it   → the asset it became, tagged
set_product_asset_tags  say what each one is → per asset, tagged and failed
```

`upload_product_assets` takes each file's path where your shell runs and the
tag it should land with, and answers with one single-use link per file and a
curl line that sends it. Run the lines as written: the bytes go from the shell
to LOTGEN and never through the conversation. Each link takes one file and
lasts fifteen minutes. A file refused for its type or size does not spend the
link, so fix the file and run the same line again. Every file names its `role`; there is no
untagged picture on a product. A picture that fits no tag is Other, and Other
needs `other_reason`, a few words on why. A packshot or a product map has to be
a still, and a clip named as one is refused before any link exists.

**A file attached to a claude.ai chat is already on disk** at
`/mnt/user-data/uploads/<its name>`. Attaching a photo is not asking for it to
be filed: people attach photos to show you what they mean, often the same ones
in chat after chat. Look at it in the chat. Put it on a product only when the
person asks for that, and only after `get_product` shows the product does not
already hold it (below). Every upload is a new picture on the product, and
every lot built from it can carry it. When it does go on, pass that path as
`filename` and run the curl lines from the chat's code-execution shell: the
curl sends the file's bytes, so never ask the person to attach, pick or upload
a file they already attached.

**Before any upload to a product, check what it already holds.** `get_product`
lists every picture on it; `view_take` the likely ones. When the person says
"use my correct photos", they are often there already. An upload is for a
photo the product does not have, never a fix for renders that came back
wrong (`lotgen-troubleshoot`, THE WRONG DESIGN ON EVERY LOT).

**No shell, or a shell that cannot reach LOTGEN: the person uploads it.** A
chat client with no code execution cannot run the curl lines. A sandbox whose
network policy blocks the API host cannot either: curl answers `CONNECT tunnel
failed, response 403`, which is the sandbox's own proxy refusing, not LOTGEN.
In a claude.ai organization that means the code-execution allowlist
(Organization settings > Capabilities) is missing `api.lotgen.ai`; say so,
since only an admin can add it. Say it only after a curl line actually
printed that 403, quoting it. If the person or an admin says the host (or
`*.lotgen.ai`) is already on the list, do not ask again: a chat opened
before the change may still carry the old policy, so a new chat is the next
test, and the upload below works meanwhile. Then:

```
ask the person          "drop them on https://lotgen.ai/assets/references"
list_references         newest first, each with its id    → which ones are theirs
view_take asset_id      look at one                       → is it the right photo
```

Send the person to **Assets > References** in the LOTGEN web app
(https://lotgen.ai/assets/references): they drop the photos or clips there
from their own browser, which no sandbox stands in front of, and you read them
with `list_references`. Wait until they say it is done, then match by filename
and time, and look before using one. Each `id` works wherever an asset id is
taken: `create_ref_pack`'s `asset_ids` (the lot gets its own copy),
`set_start_frame`, `set_end_frame`, and `cast_creator` to make a face the
workspace creator. A reference is not product photography: a product's photos
go on the product itself. Send the person to **Assets > Products**
(https://lotgen.ai/assets/products), the product, where they add the photos
from their browser and tag them; read them back with `get_product`. Or use
Drive.

**A photo of a person never goes on a product.** A face filed on a product is
captioned as product photography to every model that sees it, so never make a
placeholder product to hold someone's photos. A real person's photo goes on
Assets > References (then `cast_creator` on its id) or comes in with
`import_from_drive` into `creator`.

The other routes still hold: a public URL (`add_product_images`) and Drive
(`import_from_drive`, below). Say which one you are asking for, and never
report that a file landed until `list_references` or `get_product` shows it.

**Tag what you add.** The tag says what the picture IS: packshot, product map,
lifestyle, how it works, infographic, packaging, beauty shot, product in
packaging, or Other. It decides what a model sees. The pack sends the product map first,
then packshots, then the rest, so a model that takes one reference gets the
product map whenever the product has one, and the prompt names each picture by
its tag. `set_product_asset_tags` tags several at once from the ids
`get_product` lists. A picture always has a tag, so there is no clearing one:
pick the real tag, or Other with `other_reason` saying why none fits (the
reason is for people and is never sent to a model). A logo is not product
photography; it belongs on a brand kit. Lots already built keep the tags they
were built with.

**A brand kit is a set of DEFAULTS for the lots beneath it.** Tone is one
sentence of voice; colours are ordered hex and become a palette clause on the
lot's look rather than raw tokens dropped into a prompt; the default look
applies to any lot that declares none. Build one with `save_brand_kit` by hand,
or `create_brand_kit_from_url` from the site. `list_brand_kits` to see what
exists. `fonts` `{heading, body}` sets the brand's faces for editable static
ads: exact family names from the shipped set, anything else is refused
(`lotgen-static`, its text layers reference, lists the favourites).

---

## DRIVE IN: YOU CANNOT GET THE FILE IDS

This is the one that wastes the most time if you do not know it.

**No tool will give you Drive file ids, and there is deliberately no browse or
list tool.** Under the scope this app holds, it can only read files a person
picked in Google's own Picker, in the web app — **the picking IS the permission
grant.**

So the procedure is:

1. Ask the person to open **Import from Drive** beside the upload control they
   want — product photos, a creator, a shot's references, its opening frame,
   its voice source.
2. Use the ids they hand you, or simply let them complete the import there.

**An id you invented or guessed reaches nothing.** Do not try to construct one
from a Drive URL the user pasted, and do not ask the model to recall one.

`import_from_drive`'s destination decides both where the file lands and what is
allowed — one destination takes stills and clips, one takes a still only and
lands it as a **reusable workspace-level face** rather than a one-lot
reference, one takes audio formats. A Google Doc, Sheet or Slides **has no file
bytes** and is refused by name; that is not a bug to retry.

A product destination also names the `role` every file lands under (and
`other_reason` for Other), because a product picture is never untagged.

**Results come back per file, never as a count.** Imported and failed arrive
together, so a batch where one file was the wrong type still imports the rest.
Report which one did not arrive and why. A file marked as reused was already
here and nothing was downloaded again.

---

## DRIVE OUT: IT RETURNS BEFORE IT LANDS

`export_to_drive` **never re-renders and never spends** — it uploads takes that
already exist.

It answers immediately with an export to poll. The files move on our server and
can take minutes, so **the call returning is not the export finishing.** Poll
`get_drive_export` until it settles.

- The default sends **one file per shot**, the mounted take, named the way the
  zip names it. The other mode gives each shot a folder with its mounted take
  beside the rest.
- **A shot with nothing mounted is named in the manifest rather than silently
  skipped.** Read that list — it is usually the real answer to "why is the
  delivery short".
- **Partial is not failure.** It means the rest of the lot did land. Report
  which files are missing, not the whole export as broken.
- A second call while one is running returns the **running** export rather than
  sending the lot twice.

**Four different refusals, and only two are about the connection.** Two mean
there is no Drive grant or it has expired — only a person can fix that, in
Settings → Workspace, so say so and stop rather than retrying. The other two
are about the **destination**: the delivery target is gone, or this Google
account can open that shared drive but not write to it. Both are fixed in the
same tab by choosing another. Telling a user to reconnect when the real problem
is a read-only shared drive sends them round a loop that cannot help.

---

## ONE TRAP WITH ASSET URLS

`get_asset_url` gives a signed, time-limited URL for one asset — useful for
showing somebody a file, or for downloading it.

**Downloading a file.** Signed links are on files.lotgen.ai (since
2026-12-21). A sandbox that can reach lotgen.ai can `curl` one, any size,
ranges included. If the download is refused, the workspace's code-execution
allowlist probably holds only api.lotgen.ai: the person adds files.lotgen.ai
(or *.lotgen.ai) to it. Links expire, so fetch soon after asking.

**To look at a picture or a clip, use `view_take`,** not the link: it
returns the picture in the result (`job_id` for a take, `asset_id` for a
reference, a product photo or a last frame; a clip comes back as a contact
sheet), with nothing to download.

**Do not use it to attach a still to another lot.** Pass the **asset id**
instead, to the image field or to `create_ref_pack`. Locally the signed URL is
a loopback address and will not fetch, so an attachment built from one works on
your machine and fails everywhere else. `list_assets` is where the ids are.

---

## CHECKLIST

1. Did the page actually give up anything, or is this a thin brief you should
   say is thin?
2. Are the product's images **attached**, so the ad survives the page going
   away?
3. For a Drive import: has a person picked the files? You cannot obtain ids
   any other way.
4. Did you read the per-file results rather than assuming the batch worked?
5. For a Drive export: did you poll to completion, and read the missing-shots
   list?
6. Is the refusal about the connection or the destination? They have different
   fixes.
7. Attaching an asset: id, never the signed URL.
8. About to `save_product`? It is a thing the brand sells, it is not in
   `list_products` already, and it is not one ad's references.
