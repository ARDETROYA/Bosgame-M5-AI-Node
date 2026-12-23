# 01 · Hardware and BIOS

> 🌐 [Versión en español](../01-hardware-y-bios.md)

## Target hardware

| Component | Value |
|---|---|
| Machine | Bosgame M5 (AI Top / Mini-PC) |
| CPU/APU | AMD Ryzen AI Max+ 395 (Strix Halo, 8 cores / 16 threads Zen 5 + Radeon 8060S iGPU) |
| GPU | gfx1151 (RDNA 3.5), via `/dev/kfd` + `/dev/dri/renderD128` |
| Memory | 128 GB LPDDR5X-8000 **unified** (CPU+GPU share the same pool) |
| Storage | 2 TB NVMe (ext4, no LVM or LUKS for an appliance) |
| Network | Ethernet + Wi-Fi MediaTek MT7925 (`mt7925e`) |
| Tested firmware | BIOS 3.12 · EC 3.11 |

**Why this machine:** unified memory lets you load models that on a dedicated GPU would require far more affordable VRAM. The trade-off is that the performance ceiling is bandwidth (~218 GB/s), so the right configuration (large GTT pool, controlled fans) matters more than any other tweak.

## BIOS settings

Enter with `Del` (or whatever key the POST shows). Tested values:

| Setting | Value | Why |
|---|---|---|
| `UMA Frame Buffer Size` | **1G** (the minimum on the 3.12 firmware branch) | The dedicated VRAM carve must be minimal: the real pool is GTT (shared memory). If you leave it large (e.g. 96G), the GPU "sees" memory but the GTT pool collapses. |
| **Secure Boot** | **OFF** | Required to write to the EC (`ec_sys write_support=1`) and control the fans. With ON, `integrity` lockdown blocks the write (EPERM). |
| `Fast Boot` | OFF | Lets you see the USB in the installer and avoids POST skips. |
| Power Mode | Balanced (~85 W) | Thermally sustainable; aggressive modes do not hold with both fans. |
| IOMMU | Auto | No change. |
| CSM | Disabled (pure UEFI) | Standard UEFI installation. |

> **There is no normal PWM/hwmon fan control on this board:** control goes through EC registers via `ec_sys`. That is configured in [doc 06](06-operations-and-maintenance.md) and is **mandatory**: without it, long loads exceed 95 °C and one fan collapses to 100 % noise without cooling further.

## Verification after installing the OS

```bash
# The GPU must see a ~120 GiB GTT pool and a 1 GiB carve:
cat /sys/class/drm/card*/device/mem_info_gtt_total   # expected: 128849018880
cat /sys/class/drm/card*/device/mem_info_vram_total  # expected: 1073741824
ls -l /dev/kfd /dev/dri/renderD128                   # both must exist
```

If GTT comes out at half (~60 GiB), the GRUB configuration from [doc 02](02-installing-ubuntu.md) is missing.

## Next step

→ [02-installing-ubuntu.md](02-installing-ubuntu.md)