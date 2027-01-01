# THE EXPLAINER'S OWN PROBLEM: A LINE LONGER THAN ITS PICTURE

An explainer is narration-first — the script is the spine and every beat's
picture illustrates one sentence — and its beats are clamped to 15 seconds
like everything else. **A 46-word paragraph over a 10-second picture is not an
error anywhere; it just holds the last frame for eight seconds.**

> **Before — 46 words, 15.3 to 18.4s, 257 characters.** "A heat pump does not
> make heat, it moves it, which is why it can deliver more energy into your
> house than the electricity it consumes, and that ratio, which engineers call
> the coefficient of performance, is the whole reason anybody bothers with
> them at all."
>
> **After — 25 words, 8.3 to 10.0s, 120 characters.** "A heat pump does not
> make heat. It moves it. That is why it puts more warmth into a house than
> the electricity it draws."
>
> **Why.** One sentence became three, each one a breath. The parenthetical
> definition ("which engineers call…") went to its own beat, where it gets its
> own picture instead of competing with this one. The before also breaks the
> caption rule twice over — 257 characters is three forced mid-sentence
> splits — and it is 137 characters more expensive to speak.

Two further habits for long form:

**One beat, one idea, and the picture illustrates that idea.** If the sentence
needs two pictures, it is two beats. Beats are cheap; a confused illustration
is not.

**Write the lines yourself before spending.** The scaffolded narration fills
deterministically from what you already told it and researches nothing, so a
thin brief produces a thin line — and a slot the brief could not fill falls
back to a stand-in that is then read aloud. **"The usual problem", "products
like this" and "someone like me" are real fallback strings in this
codebase, and they will be spoken in a customer's ad.** Run
`run_explainer_recipe` or `plan_ugc` with `dry_run` first, read every line,
and pass your own.
