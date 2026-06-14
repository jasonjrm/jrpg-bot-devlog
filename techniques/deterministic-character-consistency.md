# Deterministic character consistency in Danbooru-trained diffusion models

*A technique writeup. How to render the **same** character across many poses, expressions, and
shots — without a reference image, an IPAdapter, or a per-character LoRA — by treating identity as
a **symbolic tag fingerprint + a locked seed** rather than as a picture to be copied.*

## TL;DR

Booru-finetuned SDXL checkpoints (Illustrious / NoobAI / Pony-derivatives) are trained on images
labelled with a **finite, public, literal tag vocabulary** (Danbooru tags). That vocabulary is a
*queryable handle on identity*. If you pin a character to a validated set of those tags and fix the
sampler seed, you get a reproducible character — no analog reference transfer required. This is
cheaper, more reproducible, and less drift-prone than the popular reference-image approaches for the
*character-spec* level of consistency (hair, eyes, build, outfit, distinguishing marks).

## The problem

You need one character to appear consistently across dozens of renders: different emotions,
different framing, different actions. The naive approaches and why they drift:

- **Reference image + IPAdapter.** You render one "master" portrait, then transfer it onto every new
  pose via IPAdapter. Failure mode: IPAdapter transfers the master's *global* statistics, not just
  its identity — palette, lighting cast, and apparent age bleed into every child render. Hair shifts
  hue, faces age down, a teal/violet wash creeps in. You spend your time fighting *fidelity to the
  master*, a failure mode that only exists *because* there's a master.
- **Per-character LoRA.** The community gold standard for frame-perfect face-lock — but it costs a
  training run per character and a curated dataset of approved renders. Overkill if you have a large
  cast and only need character-spec consistency, not pixel-perfect face copies.

Both treat identity as an **analog** thing — a picture to be matched. The reframe is to treat it as
a **symbolic** thing — a specification to be declared.

## The insight

A Danbooru-native finetune has, baked into its conditioning, a **literal vocabulary it renders
faithfully and reproducibly.** `mechanical_arms`, `short_hair`, `goggles`, `muscular_female`,
`brown_eyes` — each is a token the model was trained to render the same way every time. That
vocabulary is sitting right there, exposed, deterministic. So: don't transfer a reference picture of
the character — **declare the character in the model's own vocabulary, then fix the noise.**

Consistency then comes from two cheap, exact levers instead of one fragile analog one:
**symbolic specification + identical initial noise.**

## The method

### 1. An axis schema
Decompose identity into orthogonal axes, one tag-set each. A workable set:
`subject` (`1girl, solo`) · `build` · `hair_color` · `hair_length` · `eyes` · `expression` ·
`augments/marks` · `headwear` · `top` · `bottom` · `footwear`. Identity lives in the first several;
expression/framing/background are *variant* axes you move while holding identity fixed.

### 2. Validate every tag against the real vocabulary
A tag the model **doesn't know** is just noise in the prompt — it dilutes the tags that work. Snap
every candidate tag to an actual known tag (e.g. filter against the Danbooru tag dump, count ≥ some
threshold). "Made-up" descriptive phrases are the silent killer of reproducibility.

### 3. Deterministic prompt assembly, identity-first
Early tokens carry more weight, so emit **identity tags first**, then an outfit/faction *base* layer,
then the *character* layer, then framing and environment last. Same inputs → byte-identical prompt →
same conditioning. Keep the builder pure: no randomness in prompt construction.

### 4. Lock the seed
Persist one seed per character. Identity = (validated tags) × (fixed seed) × (fixed recipe). Change
*only* the expression/framing axis between renders and the character holds.

### 5. Resolve known tag conflicts
Some tags have outsized, surprising scope. `cyborg` / `android` / `robot` **cyberize the whole body**
and often flip the outfit to a bodysuit — so they fight a "human with one mechanical arm." Rule:
drop whole-body synthetic tags when a *limb-specific* augment (`mechanical_arms`, `prosthetic_leg`)
is present; reserve the whole-body tags for genuinely fully-synthetic characters.

## Why it works

You replaced an **analog identity transfer** (copy this image's pixels/statistics) with a **symbolic
identity specification** (render exactly these known tokens) plus **frozen sampler noise** (same
starting point every time). There is no master, so "drift away from the master" is not a failure mode
that can occur. The character is reconstructed from spec each time, not photocopied.

## Known limits (and the upgrade path)

- **Character-spec, not frame-perfect face.** Tags + seed reliably reproduce hair/eyes/build/outfit/
  marks. Across *large* pose or seed changes, the exact face is roughly "holds ~2 of 3 times." That's
  expected: you specified a character, not a single photograph.
- **If you need exact face-lock:** train a small per-character LoRA on 3–5 *approved* tag-renders of
  that character and add it on top. The tag pipeline becomes the dataset generator for the LoRA — the
  two compose, they don't compete.

## Two corollaries worth knowing

### Prompt literalism — no metaphors, no example nouns
These models render every noun **literally**; they don't do metaphor. A prompt like
`holding an instrument (e.g. a saxophone)` renders a literal saxophone. Worse, a *global* example
noun in a shared prompt template pastes that object onto **every** character. The prop/object slot is
a high-leverage control surface precisely *because* it's literal — so drive it deliberately per
character (from that character's own tags), never as a global example.

### Animating without identity drift — edit the region, don't re-prompt
To make a static portrait talk (mouth open/closed flicker), do **not** re-render with an `open_mouth`
tag added: even on the same seed, changing a prompt token perturbs the *entire* latent, so the
"open" frame jitters the whole face — it reads as two slightly different people. Instead **inpaint
only the mouth region** of the existing render. Everything outside the mask stays pixel-identical, so
the flicker reads as pure talking. A deterministic base image makes this kind of targeted,
mask-local downstream edit trivial and safe — which is a general payoff of having a reproducible base
in the first place.

---
*Discovered in practice building a large NPC cast; abstracted here because the technique generalizes
to any Danbooru-trained checkpoint. Public domain — use it, cite it, improve it.*