# Devlog — the master→tag pivot *(2026-06-14)*

*Era VI. The session where the entire portrait pipeline got reframed — and a months-old bug fixed
itself as a side effect.*

## Where we were

Every character portrait was built around a **master image**. Render one good "master" per character,
then transfer that identity onto every new pose, expression, and bust with IPAdapter. We'd spent
sessions tuning this: IPAdapter weight, color-correction tokens, a whole tiered fallback ladder
(turn → crop → inpaint → static) for when identity didn't hold.

And it *mostly* worked — but it kept fighting us in the same way. The busts drifted: hair shifting
hue, faces aging down, a global color wash creeping in from the master's palette. We were forever
managing **fidelity to the master**. There was also a stubborn per-character bug — one character's
bionic arm would intermittently render as a normal arm, no matter how we weighted the prompt.

## The reframe

The realization that changed everything: our checkpoint is a **Danbooru-trained** finetune. It was
trained on images labelled with a finite, public, *literal* tag vocabulary, and it renders those tags
**reproducibly**. That vocabulary is a queryable handle on identity sitting right there in the
conditioning.

So why were we transferring a *picture* of the character when we could **specify** the character in
the model's own vocabulary and just **lock the seed**?

Identity stops being analog (copy these pixels) and becomes symbolic (render exactly these known
tokens) + deterministic (same starting noise every time). No master. No IPAdapter. No per-character
LoRA. Consistency = validated tags × fixed seed × fixed recipe.

## What we built

- A **per-axis tag schema** (subject / build / hair color / hair length / eyes / expression /
  augments / headwear / top / bottom / footwear) with faction-level outfit *bases* and per-character
  *layers*.
- An **LLM translator** that turns each character's prose description into per-axis tags — then
  **validates every tag against the real Danbooru vocabulary**, snapping made-up phrases to known
  tags (an unknown tag is just noise diluting the ones that work).
- A **deterministic prompt builder**: identity tags first (early tokens weigh most), then base +
  layer, then framing/environment. Same inputs → byte-identical prompt.
- **Conflict resolution** for tags with surprising scope — e.g. whole-body `cyborg`/`android` tags
  cyberize the entire body and flip the outfit to a bodysuit, so we drop them when a *limb-specific*
  augment is present.
- A **rewritten driver**: the old stochastic "reroll until a judge model says green" loop became a
  clean three-phase run — text (harden descriptions → translate to tags) → render → optional QA.

## What worked

- **Identity holds from spec.** Across full-body, 3/4 bust, and action framing, the character is
  recognizably the same — with no master to drift from.
- **The bionic-arm bug fixed itself at the source.** Once the *translator* reliably emitted
  `mechanical_arms`, the arm rendered every time. We'd been patching this per-image for sessions; the
  real fix was one level up, in the thing that generates the prompt. (Lesson, again: fix at altitude,
  regenerate, don't band-aid the artifact.)
- **The whole fallback ladder evaporated.** The tiered turn→crop→inpaint→static ladder existed only
  to manage IPAdapter fidelity-to-master. No master, no such failure mode, no ladder.

## What didn't (and the corollaries we learned)

- **You can't animate by re-prompting.** To make a bust "talk" (mouth open/closed), adding an
  `open_mouth` tag and re-rendering on the same seed *doesn't* work — changing any token perturbs the
  whole latent, so the open-mouth frame jitters the entire face. It reads as two slightly different
  people. The fix is to **inpaint only the mouth region** of the rendered image; everything outside
  the mask stays pixel-identical and the flicker reads as pure talking.
- **Tags are character-spec, not frame-perfect face.** Tags+seed nail hair/eyes/build/outfit/marks;
  the exact face holds maybe two times in three across large pose changes. That's expected — we
  specified a character, not one photograph. If we ever need exact face-lock, a small per-character
  LoRA *trained on approved tag-renders* is the upgrade, and the tag pipeline becomes its dataset
  generator. They compose.

## Validated, then shipped to the whole roster

Dry-ran a single character end-to-end first (the driver rewrite was untested) — translate → tags →
render → eyeball every emotion. Clean. Then launched the full 64-NPC roster as a background service
that manages its own GPU phase-switching and survives disconnect: harden + translate the whole cast,
then render every emotion across both GPUs. 502 frames, 0 errors, 0 GPU faults.

The master era is over. Characters are reconstructed from a tag spec each time, not photocopied from
a reference — and the pipeline is deterministic, debuggable (a bad render is a tag bug, not bad
luck), and master-free.
