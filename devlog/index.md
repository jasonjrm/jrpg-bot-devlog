# Devlog — jrpg.bot, by era

*A chronological build log of jrpg.bot: a real-time, Twitch-native JRPG run by local AI — local LLMs
drive the text, a Danbooru-trained SDXL pipeline renders a 100-character roster, and the whole thing
is orchestrated from the CLI on a dual-RDNA4 home box. Documented session by session as it actually
happened, dead ends and all. Grouped here into the eras the project moved through; the per-session
entries carry the detail.*

> Texture note: this log keeps the real shape of the work — the false starts, the renames, the runs
> that crashed at 2am. That mess is the point. The distilled, reusable techniques live in
> `../techniques/`; the register of rejected approaches lives in `../decisions.md`.

---

## Era I — Foundations: engine, lore, word-combat *(Jun 7–8)*
Standing the game up. The EXPLORATION↔ENCOUNTER state machine, the word-damage math (dictionary
validation + surprisal-crit + letter economy), the encounter engine (fight / NPC affinity / hazard /
tavern), the SRD-driven boss attack engine, and the world bible. End-to-end proven: chat → bot →
DB → realtime → overlay.
- `HANDOFF-2026-06-07` — Session 3
- `HANDOFF-2026-06-08` … `08b`/`08c`/`08d`/`08e`/`08f` — a long multi-session build day

## Era II — Cracking the portrait style + the QA pipeline *(Jun 9)*
The roster needs faces. This era is the search for a render recipe that holds up, and the birth of an
automated quality gate: a vision model describes each render, a judge model scores it, failures feed
back as per-image critiques. Dual-GPU vision wired.
- `HANDOFF-2026-06-09` — Session 4
- `HANDOFF-2026-06-09b` — Session 5
- `HANDOFF-2026-06-09c` — Session 6 (a GPU-contention hard-freeze fix: per-GPU mutual-exclusion units)
- `HANDOFF-2026-06-09d` — Session 7: portrait style cracked + QA pipeline defined
- `HANDOFF-2026-06-09e` — Session 8: batch quality pipeline
- `HANDOFF-2026-06-09f` — Session 9: QA validation, bug hunt, dual-GPU vision

## Era III — Automation, game systems, the Illustrious pivot *(Jun 10)*
The biggest day. The `until-green` service (prompts → dual-GPU render → vision QA, iterated) is built
and launched against all 100. In parallel the *game* deepens: the 13-class system, the symmetrical
status-effects engine, the consumable economy, equipment drops, roster unification onto the official
cast, a security-hardening + privacy pass — and the **checkpoint pivot to Illustrious**, which
becomes the house style.
- `HANDOFF-2026-06-10` — Session 10: dealbreaker/contradiction bug fixes
- `HANDOFF-2026-06-10b` — Session 11: until-green automation launched
- `HANDOFF-2026-06-10c` — Session 12: first batch green, face-only doctrine
- `HANDOFF-2026-06-10d` — Session 13: class system wired, status-effects engine, item migration
- `HANDOFF-2026-06-10e` — Session 14: achievement system, consumable economy, equipment drops
- `HANDOFF-2026-06-10f` — Session 15: roster unification, security hardening, Illustrious pivot
- `HANDOFF-2026-06-10g` — Session 16: Illustrious pivot validated
- `HANDOFF-2026-06-10h` — Session 16 cont.: full 1–100 portrait run in flight
- `HANDOFF-2026-06-10i` — Session 17 cont.: run iter 3 QA, stuck-prompt resolution

## Era IV — Curation, design lock, the item & recycle economy *(Jun 11)*
With 98/100 rendered, the question turns from *can we make them* to *which ones are good* — tier
recuration and a curation philosophy (favor distinctive designs; masked > plain; creatures least
human). The dashboard/overlay design is locked. The item-art chain completes, and a "recycle economy"
turns leftover good renders into shipped content.
- `HANDOFF-2026-06-11a` — Session 18: cast at 98/100, tier recuration, design locked, key art
- `HANDOFF-2026-06-11b` — Session 19: item-art chain complete, recycle economy built

## Era V — The cull, going live in-sim, balance evidence *(Jun 12)*
The hard curation call: roster cut from 100 → 64 active, masters + faces shipped to object storage.
Portraits go *live in the running simulation*. The talking-bust pipeline is designed (and its first
pilot crashes at render 3 — the RDNA4 SDMA fault, later fixed). Full-engine sims wipe every time →
combat design backlog.
- `HANDOFF-2026-06-12a` — Session 21: cull done, roster 64, busts built-not-run
- `HANDOFF-2026-06-12b` — Session 22: backlog shipped, dashboard icons live, bust pilot crashed
- `HANDOFF-2026-06-12c` — Session 23: portraits LIVE in the sim, bust pilot 15/15, balance evidence

## Era VI — Infra modernization + the tag-pipeline rewrite *(Jun 13–14)*
The overnight bust run died on an RDNA4 driver fault — so first the whole GPU stack gets modernized
(ROCm 6.4.4 → 7.2.4, the RDNA4 hacks retired, all engines re-tuned). Then the conceptual turn that
reframes the entire art pipeline: **stop transferring master images, start specifying identity as
validated Danbooru tags + a locked seed.** No master, no IPAdapter, no per-character LoRA. The full
64-NPC roster re-renders from tags.
- `HANDOFF-2026-06-13` — Session 25: inference server modernized (ROCm 7.2.4, RDNA4 un-hacked)
- `HANDOFF-2026-06-14` — Session 27: tag-driven portrait pipeline (the master→tag pivot)

---

*Per-session entries are scrubbed copies of the working handoffs — engineering reasoning preserved,
secrets / internal addresses / story spoilers removed.*