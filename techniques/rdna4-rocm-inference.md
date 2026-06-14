# RDNA4 + ROCm for local inference: the lessons that cost a week

*Running LLM (llama.cpp) and SDXL (ComfyUI/PyTorch) inference on AMD RDNA4 consumer GPUs —
RX 9060 XT (`gfx1200`) and RX 9070 (`gfx1201`) — on Ubuntu 24.04 with the in-kernel amdgpu driver.
RDNA4 is new enough that the first ROCm line to support it shipped with real bugs. Here's what we
learned the hard way, abstracted to be useful on any similar box.*

## The headline: if long render runs die mid-batch, suspect the driver, not your code

**Symptom:** a multi-hour SDXL batch crashes partway through; the GPU queue dies. Temps and power
are nowhere near limits.
**Diagnosis:** `journalctl -b -1 -k | grep -iE "page fault|SDMA|GCVM_L2|queue evicted"`. We saw a
kernel-level **VM page fault in the SDMA (DMA) engine** → `queue evicted`. That's a driver-stack bug,
not your pipeline. (The persistent journal under `/var/log/journal` means you can recover a
*previous* boot's crash — set that up before you need it.)
**Fix:** it was a bug in the first ROCm line that supported these cards; upgrading the ROCm userspace
to a later release (for us, **7.2.4**) eliminated it — zero genuine faults in extended stress after.
**Lesson:** on brand-new silicon, the stack *itself* is a suspect. Read the kernel log before you
rewrite your batching.

## Upgrading ROCm is a userspace bump — but two things MUST follow it

- **No reboot needed** if amdgpu is in-kernel and unchanged — it's a userspace upgrade. Verify with
  `rocminfo | grep -E "Marketing Name|gfx12"` (both cards show true arch) and `dpkg --audit` (empty).
- **Rebuild llama.cpp.** A ROCm major bump changes shared-object sonames (`librocblas.so.4→.5`,
  `libhipblas.so.2→.3`, `libamdhip64.so.6→.7`), so the old binary fails with "not found." Rebuild
  against the new ROCm with your `AMDGPU_TARGETS` set to the real arch (`gfx1200;gfx1201`).
- **Bump ComfyUI's PyTorch separately.** PyTorch bundles *its own* ROCm runtime; the system ROCm
  upgrade doesn't touch it. Install the matching `torch ... --index-url .../whl/rocmX.Y` wheels and
  confirm `torch.cuda.is_available()` + `device_count()`.

## Workarounds rot — re-audit them after every upgrade

- **`HSA_OVERRIDE_GFX_VERSION` — delete it.** Once the cards are natively supported, spoofing the
  arch is a no-op at best.
- **hipBLASLt — re-enable it (`ROCBLAS_USE_HIPBLASLT=1`).** Newer ROCm ships native Tensile kernels
  for these GPUs; turning hipBLASLt back on gave **+55% prompt-processing throughput on the 9070**,
  flat on the 9060 XT, no downside.
- **Lesson:** every workaround is debt. After a driver upgrade, list them and test whether each is
  still earning its keep.

## A/B verdicts on this exact stack

- **rocWMMA flash-attention — ADOPTED.** On the 9070 with a 9B model and `-fa 1`: pp512 **+12–40%**,
  token-gen flat, no long-context decode regression. Stacks with hipBLASLt.
- **ROCm vs Vulkan — ROCm wins** for these cards. Keep Vulkan as a *fallback* backend.
- **PyTorch TunableOp — REJECTED.** A guide claimed ~60% gains; on this stack a single SDXL render
  **never completed** and it *induced* GPU VM page faults.

## Two gotchas that eat an afternoon each

- **Build-tree RUNPATH.** llama.cpp build-tree binaries bake the *build directory* into their
  RUNPATH. Build *in place* at the final path, or add that path to `LD_LIBRARY_PATH` in your unit.
- **Dual-instance RAM, not VRAM.** One ComfyUI per GPU streams weights through **host RAM** by
  default (~13–16 GB each) → two instances exhaust 32 GB → swap thrash that *looks* like a GPU fault.
  Fix: `--highvram` keeps weights resident in VRAM; peak host RAM drops from ~27 GB to ~16 GB.

## Reference numbers (ROCm 7.2.4 + hipBLASLt + rocWMMA)

| model / card | pp512 (t/s) | tg128 (t/s) |
|---|---|---|
| gpt-oss-20b — RX 9070 | ~3650 | ~137 |
| Qwen2.5-Coder-7B — RX 9060 XT | ~2085 | ~54 |

*Public domain; measure on your own box before trusting any of it.*