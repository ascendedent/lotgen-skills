# REFLECTION NEEDS SOMETHING TO REFLECT

**A reflective object is a picture of its environment.** Chrome has no colour
of its own; glass has almost none. Describe a mirror-finish bottle in an
unspecified room and the model has nothing to put in the mirror, so it renders
grey — the flat, dead, slightly plastic grey that people describe as "it looks
fake and I do not know why".

The fix is to describe the environment as things with shape, position and
value, because that is what will appear in the surface:

- **A large bright source**, and where it lands: *"reflected as a single tall
  band down the right shoulder"*.
- **A dark card**, which is the half people miss. The black edge along the
  opposite side is what separates the object from a pale background. Without
  it a white bottle on a white sweep has no silhouette.
- **A ground return** — the surface it stands on, showing as a band across the
  bottom of the object.

> **Weak.** *A chrome perfume bottle on white, studio lighting, reflective.*
>
> **Strong.** *A chrome bottle on a white paper sweep, a tall soft source to
> the right reflected in it as one bright vertical band, a black card to the
> left drawing a dark edge down the opposite side, the pale floor showing as a
> soft grey band across the bottom third of the glass.*
>
> **Why.** Three named things in three named places, so the mirror has content
> and the shape reads. "Reflective" is a property the model already assumed
> and can do nothing further with.

If the lot's look already sets lighting to **Soft box**, the phrase *"large
soft source, gentle wrap"* is appended for you — so **do not spend a sentence
building the softbox**; spend it on the reflection the softbox makes. Same for
**Hard key**, which appends *"single hard key, deep falloff"*: that is a
texture light and a black-side light at once, excellent on brushed metal and
leather and bad on any label that ends up on the dark side.

**Overcast is the one to think twice about.** It appends *"flat overcast
light, no shadow"* — even, shadowless, and it removes both the modelling that
shows form and the contact shadow that gives scale. If you want a shadowless
frame, describe the condition that produces one: an even white environment
lit from every side. Naming the absence of a shadow is not a reliable way to
remove one.

---

## LIQUID, STEAM AND CONDENSATION

These are the cues that sell freshness, and they are also the only reason
several product shots are clips at all. **If nothing in a product clip moves,
you have paid video rates for a still** — and a still is both cheaper and
better at holding a label.

**One event, and it ends.** *"A single drop breaks away at the shoulder and
tracks down to the label edge, where it stops."* A drip described without an
end runs for the whole clip and multiplies.

**Condensation is a temperature statement, not an adjective.** Say the glass
came out of the fridge and say what the fog looks like: grey, even, with clear
tracks where fingers have been. "Refreshing" renders nothing.

**Steam and fog are lighting instructions.** They are only visible against a
darker background and lit from behind or the side; front-lit against a pale
wall they vanish, which is why "steam rising from the cup" so often returns a
cup with nothing above it. Write the backlight into the same sentence.

**Pours are short.** Continuous liquid volume is one of the least stable
things a video model does, and it degrades with length. Keep the pour inside
the shortest duration the model will actually make — see lotgen-craft for
how a requested length gets clamped and snapped — and where you can, open with
the liquid already moving instead of asking the model to start a pour, since
the first moments are where the stream detaches from the bottle.

> **Weak.** *Refreshing ice cold drink with condensation, fresh and crisp,
> beautiful.*
>
> **Strong.** *The bottle straight out of the fridge, the glass fogged grey
> with condensation and clear tracks where fingers have been. One drop breaks
> away at the shoulder and runs down to the label edge, then stops. Lit from
> behind the bottle so the fog reads bright against a dark kitchen.*
>
> **Why.** A cause for the fog, a shape for the fog, one motion that finishes,
> and the backlight without which none of it is visible.

---

## COLOUR ACCURACY AGAINST THE GRADE

The brand colour is a fact about the object. The grade is a fact about the
picture. **They fight, and the grade tends to win, because the look's phrase is
appended after your words and applies to the whole frame.**

What the palette ids actually do to a product:

- **Teal & orange** appends *"teal and orange grade"*: a neutral white pack
  goes cyan in the shadows and a red cap goes orange.
- **Warm** appends *"warm amber and cream palette"*: cool grey packaging goes
  beige.
- **Monochrome** appends *"black and white"*: there is no brand colour left.
- **High contrast** appends *"crushed blacks, clipped highlights"*: the
  clipping erases the specular detail that makes chrome read as chrome, and
  the crush erases the shape of a black product against a dark ground.
- **Pastel** appends *"desaturated pastel palette"*, which is a saturation cut
  applied to your saturated hero colour.

So on a lot where the pack colour has to be right, **leave the palette axis
unset** and put the colour where it belongs: on the material, under a named
light, in the prompt. The brand kit's palette rides as a sentence in the
look's note rather than on the palette axis, and a note is never suppressed by
a capture style — which is why a lot shot on a security camera keeps its brand
sentence and loses its palette id, reported back as `capture_overrides`.

Two capture styles take the palette axis away outright: **security camera**
and **home camera**. Both also splice *desaturated* and *muted colour* into
every shot. A colour story cannot be told through either of them, and that is
the honest reason not to shoot one that way rather than something to work
around.

Film stock matters here too. **35mm film** appends *"halation, organic
grain"*: halation blooms the highlight, which softens the exact specular edge
that makes metal read as metal, and grain lands on top of the fine texture you
were selling. **16mm** is more of both. **VHS** appends *"soft chroma"*, which
is a brand colour dissolving. **Digital cinema** appends *"clean highlights,
wide latitude"* and is the stock that leaves a surface intact — which is why
the TV spot format sets it by default.

> **Weak.** *Brand red packaging, accurate colour, cinematic teal and orange
> grade.*
>
> **Strong.** *(palette left unset)* *The carton in a deep warm red, matte
> board, lit by one large soft source so the red stays even across the front
> face and darkens only at the right edge.*
>
> **Why.** The two halves of the weak version cancel: a teal and orange grade
> is a specific instruction to shift reds, and "accurate" is not an
> instruction at all. The strong version names the red as a property of a
> material under a light, which is the only form a model can act on — and
> then, if the delivered red is still off, `edit_still` changing a label
> colour on one approved still is cheaper and far more exact than another
> round of adjectives.
