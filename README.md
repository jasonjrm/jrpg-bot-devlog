# jrpg.bot — public technical writeups

Building jrpg.bot — a real-time, Twitch-native JRPG run entirely by local AI on a dual-RDNA4 home box — surfaced genuinely reusable engineering: a way to get consistent characters out of diffusion models without reference images, hard-won RDNA4/ROCm lessons, and a register of approaches that *didn't* work and why.

**The project stays private. The ideas are public.**

## What's here

```
techniques/    Distilled, standalone how-tos — each transferable to any similar stack.
               · deterministic-character-consistency.md  (tags + locked seed, no master/IPAdapter/LoRA)
               · rdna4-rocm-inference.md  (RDNA4 rendering notes, hard-won)

devlog/        The build, session by session, grouped by era. The real road, mess included.
               · index.md  — the era map (start here)
               · 2026-06-14-tag-driven-portrait-pivot.md  — exemplar session entry

decisions.md   The graveyard: every rejected approach + why it lost + what replaced it.
```

Read order for a stranger: `techniques/` for the payoff, `decisions.md` for the credibility, `devlog/` for the texture.

## Why publish the failures

The single rarest, most useful thing in public engineering writing is **"we tried X, it failed because Y, so we did Z."** Polished retros hide the road; this set keeps it. The graveyard and the devlog exist so the next person on a non-CUDA stack, or fighting character drift, or chasing a perf claim that doesn't survive contact with their hardware, gets the week back that we spent.

## License intent

The *ideas* are meant for the commons — public domain / CC0. Use them, cite them, argue with them, improve them.
The game, its code, its art, and its world are not included and remain private.

---
*Built by Jason (hopsoverfrogs) with Claude Code, March–June 2026.*