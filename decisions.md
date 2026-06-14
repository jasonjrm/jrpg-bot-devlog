# The Graveyard — approaches we tried and killed, and why

*A register of rejected approaches from building a real-time, AI-generated game on a dual-RDNA4
(AMD RX 9070 + 9060 XT) home inference box: local LLMs for text, a Danbooru-trained SDXL pipeline
for a large character roster, all orchestrated from the CLI. The wins are documented elsewhere; this
file is the **dead ends and the reasoning**, because "we tried X, it failed because Y, so we did Z"
is the part that's usually missing from public writeups — and it's the part that saves the next
person the same week.*

Each entry: **what we tried → why it lost → what replaced it.**

---

## Diffusion / character art

### Master image + IPAdapter for character consistency — REJECTED
**Tried:** render one "master" portrait per character, then transfer that identity onto every new
pose/expression with IPAdapter.
**Why it lost:** IPAdapter transfers the master's *global* statistics, not just its identity. The
master's palette, lighting cast, and apparent age bleed into every child render — hair drifts hue,
faces age down, a global color wash creeps in. You end up fighting **fidelity to the master**, a
failure mode that only exists *because* a master exists.
**Replaced by:** a symbolic tag fingerprint + locked seed (see `techniques/deterministic-character-consistency.md`).
Identity is *specified* in the model's own vocabulary, not *copied* from a picture. No master, no
drift-from-master.

### Per-character LoRA as the consistency mechanism — REJECTED (kept as optional upgrade)
**Tried:** train a small LoRA per character for face-lock.
**Why it lost (as the default):** a training run + curated dataset *per character* doesn't scale to a
large cast, and it's overkill when you only need character-spec consistency (hair/eyes/build/outfit),
not pixel-perfect face copies.
**Replaced by:** tags + seed as the baseline. The per-character LoRA survives *only* as a targeted
upgrade for the rare character that needs exact face-lock — and the tag pipeline becomes its dataset
generator. They compose; they don't compete.

### Natural-language-only prompts (DreamShaper, base SDXL) — RULED OUT
**Tried:** describe characters in prose to a non-booru checkpoint.
**Why it lost:** systematic drift toward young/slim/unaugmented defaults; prose descriptions don't
pin specific identity features the way discrete known tags do.
**Replaced by:** a Danbooru-native finetune driven by validated discrete tags.

### Animagine XL 4.0 — RULED OUT (hardware incompatibility)
**Tried:** Animagine as the anime checkpoint.
**Why it lost:** NaN'd to a gray cloud on this ROCm/RDNA4 stack. Not a quality verdict — a
crash verdict.
**Replaced by:** an Illustrious-family finetune that's stable on the card. **Lesson:** on a
non-CUDA stack, pick checkpoints for *crash-safety first*, quality second — or keep a second
rendering backend so a NaN-prone model isn't a dead end.

### Painterly / "oil painting" item-icon style — SCRAPPED
**Tried:** an early item-art run on base SDXL with "oil painting" styling and `anime` in the
*negative* prompt.
**Why it lost:** it predated the Illustrious pivot and was simply the wrong style for the project —
the negative prompt was actively fighting the house style.
**Replaced by:** the same booru recipe as portraits, with object-focus tags (`no humans, still
life, object focus`) and a strong rim-light. Whole run wiped and re-rendered.

### "Frontal master required" for portraits — DROPPED
**Tried:** requiring a frontal master pose as the identity anchor.
**Why it lost:** once identity came from tags+seed, dynamic/action poses rendered fine with fresh
seeds and "frontal" pushed into the *negative*. The frontal requirement was a constraint inherited
from the master era that no longer bought anything.
**Replaced by:** dynamic framing as the default.

### Baked VAEs — AVOID on this card
**Tried:** checkpoints with the VAE baked in.
**Why it lost:** baked VAEs NaN on this GPU.
**Replaced by:** an explicit `VAELoader` node with an fp16-fix VAE.

---

## GPU / ROCm infrastructure (RDNA4)

### ROCm 6.4.4 for RDNA4 rendering — REPLACED (kernel bug)
**Tried:** ROCm 6.4.4 for the SDXL render box.
**Why it lost:** an RDNA4 SDMA/VM page fault killed long render runs mid-batch
(it killed an overnight 64-image run). A genuine driver-stack bug, not user error.
**Replaced by:** ROCm 7.2.4, which fixed the SDMA fault (zero genuine faults in >1hr stress after).
The upgrade also let us retire a stack of workarounds (below).

### hipBLASLt-disable and `HSA_OVERRIDE_GFX_VERSION` hacks — RETIRED
**Tried:** the usual RDNA-era survival hacks — disabling hipBLASLt, spoofing the GFX version.
**Why they're gone:** on ROCm 7.2.4 the cards are natively supported (gfx1200/gfx1201), so the
spoof is unnecessary, and re-enabling hipBLASLt gave a real prompt-processing speedup. **Lesson:**
re-audit your workaround pile after every driver upgrade — hacks accrete and then silently cost you.

### PyTorch TunableOp — REJECTED
**Tried:** TunableOp, which a guide claimed gave ~60% throughput gains.
**Why it lost:** on this exact stack it *crippled* rendering and induced VM faults. The headline
number did not survive contact with the hardware.
**Replaced by:** nothing — removed. **Lesson:** treat third-party perf claims as hypotheses to
measure on *your* stack, not settings to adopt.

### Dual-GPU rendering "just working" — IT DIDN'T (three hidden bugs)
**Assumed:** running a ComfyUI instance per GPU was a config flip.
**Why it lost:** it was silently impossible — (1) the mode script killed *both* instances on every
start, (2) the two instances fought over one shared SQLite DB file, (3) the newer torch venv was
missing several native deps. All three were invisible until specifically tested.
**Replaced by:** per-instance database URLs, a start path that only touches the requested GPU, the
missing deps installed, and `--highvram` so both instances co-resident fit in RAM. **Lesson:**
"parallelism should just work" is a hypothesis; prove it with a simultaneous-load stress test.

### Stochastic "reroll until green" QA loop — RETIRED
**Tried:** a generate → vision-model-judges → reroll-failures-until-green loop for the portrait batch.
**Why it lost:** it burned seeds nondeterministically and made runs unreproducible; a judge model
gating image acceptance added cost and a second model's opinions to debug.
**Replaced by:** a deterministic three-phase pipeline (text → render → optional QA). With identity
coming from tags+seed, a render either matches the spec or it's a *tag bug to fix at the source* —
there's nothing to "reroll." Reproducible beats stochastic.

---

## Working-method principles (the meta-lessons, learned the hard way)

### The keystone: own the stack end-to-end → fix top-down, never band-aid
In most environments you band-aid because you **can't reach** the layer where the bug actually
lives — you don't own the cloud platform, can't patch the vendor driver, the framework is a black
box. When you own the whole stack — hardware, OS, drivers, pipeline, app — *every* layer is fixable
at the source, which turns a band-aid from "necessary evil" into a **choice to leave the real fix on
the table.** Full ownership is both the privilege and the obligation to fix from the top. It
compounds: band-aids compound into fragility (the hack pile *is* the debt; they interact and surprise
you), root fixes compound into stability (kill the driver fault once and it's gone for every future
run — and you get to delete the workarounds it justified). "Boring, production-grade" is the
accumulated interest on root-cause fixes.

### Band-aid edits over root/generator fixes — ANTI-PATTERN
Patching a bad render at the surface kept reintroducing the same class of problem. The rule: **fix at
altitude** — change the generator/prompt/source and *regenerate*, rather than hand-patching the
artifact. On a box where compute is abundant, delete-and-re-render is cheaper than a careful manual
fix and it fixes the *whole class*, not the instance.

### Treating "update the platform" as a last resort — ANTI-PATTERN
We fought a kernel-level GPU fault for a while — resume scripts, power caps, suspecting our own
batching — before trying the thing that actually fixed it: **upgrading the driver/runtime stack.**
On bleeding-edge hardware this ordering is backwards. The platform that *just* gained support for
your card is the *immature* component in the room, so its version belongs near the **top** of the
suspect list, not the bottom — especially when the symptom is a *kernel/driver-level* fault. Two
traps make people delay it: (1) the **workaround trap** — the hacks you accreted make you afraid an
update will shatter them, so you keep band-aiding; (2) the **"it's a me problem" reflex** — a
person looks inward first, when on new silicon the vendor stack is the likelier culprit. The tell
that you're overdue: a *growing pile of workarounds.* **Rule: on new/fast-moving stacks, "is the
platform version known-buggy / is there a newer release?" is an *early* diagnostic, not a Hail Mary.**

### Over-fitting quality gates to the hero — ANTI-PATTERN
The flagship character accumulated a stricter de-facto QA bar than anyone else, because that's who
kept getting eyeballed. Tuning the pipeline against the star **over-fits** it. The rule: validate
gates against a *normal* member of the set, not the showcase one.

### Prompt metaphor / global "example" nouns — DOESN'T WORK
These models render every noun **literally** and have no metaphor. A global example noun in a shared
template (`holding an instrument, e.g. a saxophone`) renders a literal saxophone — and pastes it onto
*every* subject sharing the template. The prop slot is high-leverage precisely *because* it's
literal: drive it deliberately, per-subject, never as a shared example.

### Chat commands where automation would do — REMOVED (friction)
A manual `buy` command for the in-game shop was replaced by auto-purchase on shop-open. **Prefer
zero-friction automatic behavior over a command the user has to know and type.** Every command is a
thing to learn, document, and mistype.

---

*All reasoning above is hardware- and technique-level and intended to transfer. The specific game it
came from stays private; the lessons are public domain — use them, argue with them, improve them.*