# Host Video Output Design & Architecture Analysis (`open-iov-rs`)

> **Status:** Design & feasibility analysis (no runtime behavior changed).
> **Scope:** Driving physical HDMI/DisplayPort outputs on a single-GPU host while `vgpu_rs` owns PCI function `0000:xx:00.0` and serves VFIO-mdev slices to guest VMs.

---

## 1. Problem Statement

On a single-GPU workstation or homelab server:
- Binding `0000:xx:00.0` to `vgpu_rs` unbinds the host's native `nvidia.ko` + `nvidia_drm.ko` + `nvidia-modeset.ko` drivers.
- Physical HDMI/DisplayPort connectors attached to that GPU go dark (or remain frozen on the pre-unbind EFI framebuffer).
- `vgpu_rs` intentionally blocks guest VMs from accessing physical display MMIO (`NV_PDISP` `0x610000..0x69ffff`, `NV_UDISP` `0x640000..0x6fffff`) and display RM classes (`0x0073` `NV04_DISPLAY_COMMON`, `0xc570..0xcb7e` EVO/NVD display classes) because display controllers are non-virtualizable single-owner hardware with direct ISO DMA engines into VRAM.

The goal is to determine how — and whether — `open-iov-rs` should support host physical video output **without compromising our core security and verification invariants**.

---

## 2. Non-Negotiable Baseline Invariants (`open-iov-rs`)

Any host-video mechanism considered for `open-iov-rs` MUST preserve:
1. **Formal Verification Soundness:** Zero new `assume`/`admit`/`external_body` escapes in Verus (`core/src/*`) and zero regressions in Kani bounded model checks.
2. **TCB Surface & `panic-never`:** `85/85` `TCB_SYMS` panic-free on both `x86_64` and `aarch64`, and `ELF AUDIT PASS` (zero test/experimental hooks compiled into production `vgpu_rs.ko`).
3. **Multi-Tenant VRAM & BAR1 Isolation:** The host display scanout engine (ISO DMA, cursor surface, LUT, EVO/NVD core/window channels) MUST be strictly confined to a **host-owned `FbHeap` slice**. A host display bug or compositor crash must never read or alias guest VRAM slices, and a guest VM must never program or view host display state.
4. **Dual-Gating for Experimental Features:** Any kernel-level host display or host-acceleration prototype MUST be **dual-gated** — disabled at compile time (`CONFIG_VGPU_RS_EXPERIMENTAL_HOST_VIDEO=n`) AND disabled at module load time (`host_video=0`), with zero changes to the Verus-verified baseline mdev path when disabled.

---

## 3. Architecture Comparison (4 Candidate Approaches)

| Option | Simultaneous Host Display + vGPU VMs? | Host 3D / Wayland Acceleration | Host Kernel TCB Impact | Maintenance & Kernel Stability | Recommended Priority |
|---|---|---|---|---|---|
| **A. Secondary Output / iGPU + Compartment Desktop VM + Looking Glass** | **Yes** | Full (inside privileged local VM) | **Zero** | **Highest** (works today on every kernel) | **Now (Baseline)** |
| **B. Time-Sliced PF Ownership (`nvidia.ko` ↔ `vgpu_rs` Handoff)** | No (exclusive modes) | Full native when host owns PF | **Zero** | **High** (userspace orchestrator) | **Phase 0 (Optional helper)** |
| **C. Host KMS-Only Scanout Driver (`vgpu_rs_drm`) OR Paravirtual Accelerator Bus** | **Yes** | KMS scanout (Phase 1) → full 3D via auxiliary bus (Phase 2) | **Low–Medium** (slice-confined host client) | **High** (no kprobes / no kmmio / no synthetic PCI hacks) | **Phase 1–2 (Best native path)** |
| **D. Kernel MMIO Trap Plane (`kmmio` / Synthetic PCI + Display Passthrough)** | **Yes** | Full native `nvidia.ko` | **High** (MMIO interception + display RM/DMA mediation) | **Low** (fragile across kernels & `nvidia.ko` updates) | **Not recommended** |

### Detailed Trade-Offs

#### Option A — Secondary Display Adapter (iGPU / Low-Profile GPU) + Compartment VM + Looking Glass
- **How it works:** The host console/Wayland session drives an integrated GPU (Intel/AMD/BMC) or an inexpensive secondary display GPU; the NVIDIA PF stays dedicated to `vgpu_rs`. A local desktop VM (Windows or Linux) receives a `vgpu_rs` slice and streams zero-copy frames via Looking Glass KVMFR + `ich9-intel-hda` / SPICE audio.
- **Why it wins today:** Zero additional host kernel attack surface, zero conflict with GSP-RM display ownership, works identically on Turing/Ampere/Ada/Blackwell/GB10.

#### Option B — Time-Sliced PF Ownership (Native Host ↔ Headless vGPU Mode)
- **How it works:** When zero mdevs exist, a small host helper script unbinds `vgpu_rs` and binds `nvidia` + `nvidia_drm` + `nvidia_modeset` so the workstation behaves like a native single-GPU Linux desktop with physical HDMI/DP output. When VMs are launched, the script stops the local display manager, unbinds `nvidia*`, binds `vgpu_rs`, and creates mdevs.
- **Limitation:** Does not provide simultaneous local physical display while VMs are active.

#### Option C — Host-Owned KMS Scanout (`vgpu_rs_drm`) & Paravirtual Virtual Accelerator Bus
- **Lesson from `open-iov-c`'s experimental host acceleration work:** Attempting to expose a trap-free, RAM-backed synthetic PCI device to an unmodified host `nvidia.ko` does **not** work in practice — `nvidia.ko` expects real register state transitions, doorbells, BAR1/PRAMIN windows, and interrupts on BAR0, so static RAM emulation fails during RM bringup and was rightly reverted.
- **Better path 1 — Minimal KMS-Only Host Scanout (`vgpu_rs_drm`, dual-gated):**
  - Instead of loading a second full `nvidia.ko` stack on the host, `vgpu_rs` allocates a small host-owned `FbHeap` slice (e.g. 64–128 MiB, disjoint from all guest slices) and exposes a tiny Linux DRM/KMS atomic modesetting device (`/dev/dri/cardX`) using GSP-RM's own display RPCs (`0x0073` `NV04_DISPLAY_COMMON`, `0xc570..0xcb7e` EVO/NVD core + window channels) strictly bound to that host slice.
  - **Key advantage:** Gives the host a native physical HDMI/DP console and Wayland/X11 scanout — AND allows direct zero-copy scanout of a chosen VM's shared framebuffer (Looking Glass / KVMFR-to-scanout) — **without** loading `nvidia.ko` on the host, without kprobes/kmmio, and without risking guest VRAM leakage because scanout ISO DMA addresses are statically confined to the host `FbHeap` slice.
- **Better path 2 — Paravirtual Virtual Accelerator Bus (`auxiliary_bus`):**
  - If full host-side CUDA/Vulkan/OpenGL acceleration is ever required alongside vGPU VMs, the clean architecture is a small paravirtual transport patch to NVIDIA's `open-gpu-kernel-modules` that routes host `nvidia.ko` BAR0/doorbell/GSP-RPC calls over a Linux `auxiliary_bus` device exported by `vgpu_rs` (conceptually identical to the VFIO-mdev path, minus KVM/VFIO overhead). This avoids fragile `kmmio`/kprobe binary hooks and keeps every register write mediated through the exact same Verus-verified Rust policy engine.

#### Option D — Kernel MMIO Trap Plane (`kmmio` / Synthetic PCI)
- **Why we reject this for `open-iov-rs`:** Intercepting `readl`/`writel` from an unmodified `nvidia.ko` via `kmmio` or page-fault trapping requires either out-of-tree kernel patches or fragile runtime hooks, adds high per-MMIO fault overhead, cannot be audited cleanly by `panic-never`/`elf-audit`, and breaks whenever kernel MMIO helpers or `nvidia.ko` internals change.

---

## 4. Recommended Phased Roadmap

1. **Phase 0 (Shipped / Immediate):**
   - Document Option A (iGPU/secondary GPU + Looking Glass + [`docs/GUEST_AUDIO.md`](GUEST_AUDIO.md)) as the zero-TCB production workflow.
   - Optionally add a clean userspace `vgpu-mode-switch.sh` helper for Option B (clean unbind/rebind between native `nvidia_drm` and `vgpu_rs`).
2. **Phase 1 (Experimental Host Display Feasibility — Dual-Gated):**
   - Prototype host-only GSP display queries (`NV0073_CTRL_CMD_SYSTEM_GET_CAPS` / connector EDID & hotplug probe) under `d->host_client` behind `CONFIG_VGPU_RS_EXPERIMENTAL_HOST_VIDEO` + `host_video=1` to confirm whether physical HDMI/DP outputs can be probed and modeset cleanly alongside live guest mdevs on RTX 3090 (GA102) and RTX 5090 (GB202).
   - **Go/No-Go Gate:** Zero impact on guest 3D/CUDA latency, zero GSP watchdog/preempt stalls during modeset, and 100% Verus `FbHeap` confinement of scanout surfaces to a dedicated host slice.
3. **Phase 2 (Host KMS Scanout vs Paravirtual Accelerator Bus):**
   - If Phase 1 passes cleanly, choose between:
     - **KMS-only `vgpu_rs_drm`** (smallest TCB, physical HDMI/DP host console + VM framebuffer flip), or
     - **`auxiliary_bus` patch to `open-gpu-kernel-modules`** (if full host-native CUDA/Vulkan alongside VMs is a priority).
