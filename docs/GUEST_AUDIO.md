# Guest VM Audio Guide (`open-iov-rs`)

## Why NVIDIA HDMI/DP Audio (`0000:xx:00.1`) Is Absent on vGPU Slices

Discrete NVIDIA GPUs expose two PCI functions:
- `0000:xx:00.0` — GPU compute / 3D / video engine PF (bound to `vgpu_rs`)
- `0000:xx:00.1` — Physical HDMI/DisplayPort HD Audio controller (single hardware codec)

`vgpu_rs` intentionally mediates only function `.0` as headless vGPU mdev slices and blocks guest access to physical display registers (`NV_PDISP` / `NV_UDISP`) and display RM classes. Passing physical function `.1` into a VM alongside a vGPU mdev is **not recommended**:
1. Only one VM could ever claim function `.1`, breaking multi-VM sharing.
2. Function `.1` shares PCIe power management and FLR/D3 reset domains with function `.0`, which can disrupt sibling VMs on the same PF.

Instead, attach a standard virtualized audio device or use remote-display audio redirection.

---

## Recommended Guest Audio Options

| Backend | Guest OS Drivers | Live-Verified on `open-iov-rs` | Best For |
|---|---|---|---|
| **Intel HDA (`ich9-intel-hda` + `hda-duplex`)** | Inbox on Windows (`hdaudio.sys`) & Linux (`snd_hda_intel`) | **Yes** — Windows 11 26H2 (`Win32_SoundDevice`: `Status=OK`) & Ubuntu 24.04 (`8086:293e`) | Zero-driver default for mixed Windows & Linux VMs |
| **VirtIO Sound (`virtio-sound-pci`)** | Inbox on Linux (`snd_virtio`); Windows needs `viosnd` from VirtIO-Win ISO | Config supported | Low-overhead Linux guests |
| **SPICE Audio (`-audiodev spice`)** | Works with `ich9-intel-hda` or `virtio-sound-pci` | Config supported | Local / LAN desktop streaming & Looking Glass |
| **RDP Audio Redirection** | Built into Windows Remote Desktop (`mstsc` / FreeRDP) | Built-in | Headless Windows Server / Win10 / Win11 desktops (zero virtual PCI audio required) |
| **Sunshine / Moonlight Virtual Audio** | Installs virtual audio sink inside guest | Standard gaming stack | Low-latency game streaming with NVENC |

---

## Live Hardware Verification Notes

- **Windows 11 26H2 (`Build 26300`, Proxmox VE / QEMU `q35`):**
  With `ich9-intel-hda` + `hda-duplex` attached alongside a `vgpu_rs` RTX 3090 mdev, Windows automatically installed the inbox Microsoft `High Definition Audio Device` (`Status: OK`, `HDAUDIO\FUNC_01&VEN_1AF4&DEV_0032` / `DEV_0022`) with zero extra drivers and zero interference with WDDM GPU initialization.
- **Ubuntu Linux (`kpg-epyc-01`, QEMU `q35` + RTX 3090 mdev):**
  With `-audiodev none,id=snd0 -device ich9-intel-hda -device hda-duplex,audiodev=snd0`, Linux enumerated `8086:293e` (`Intel 82801I (ICH9 Family) HD Audio Controller`) cleanly alongside `nvidia.ko` `570.144` (`nvidia-smi` + CUDA passing).

---

## Configuration Examples

### 1. QEMU CLI (`ich9-intel-hda`, Recommended Default)

For headless / streaming VMs (no host audio output needed):
```bash
-audiodev none,id=snd0 \
-device ich9-intel-hda \
-device hda-duplex,audiodev=snd0
```

For SPICE audio forwarding (e.g. Looking Glass / `virt-viewer`):
```bash
-audiodev spice,id=snd0 \
-device ich9-intel-hda \
-device hda-duplex,audiodev=snd0
```

For VirtIO sound (Linux native, or Windows with VirtIO-Win `viosnd`):
```bash
-audiodev none,id=snd0 \
-device virtio-sound-pci,audiodev=snd0
```

`scripts/win_guest_bringup.sh` exposes these directly via `--audio <none|hda|virtio|spice>` (defaults to `none`):
```bash
./scripts/win_guest_bringup.sh --audio hda
```

### 2. Proxmox VE (`qm`)

Attach Intel HDA with null backend (for Sunshine / Moonlight / virtual sinks):
```bash
qm set <VMID> -audio0 device=ich9-intel-hda,driver=none
```

Attach Intel HDA with SPICE audio forwarding:
```bash
qm set <VMID> -audio0 device=ich9-intel-hda,driver=spice
```

### 3. libvirt XML

```xml
<sound model='ich9'/>
<audio id='1' type='none'/>
```
(Change `type='none'` to `type='spice'` or `type='pipewire'` when routing to a local desktop session.)
