# 02 · Installing Ubuntu

> 🌐 [Versión en español](../02-instalacion-ubuntu.md)

Goal: headless Ubuntu Server with the **HWE 7.0 kernel** (the 24.04.x series; the ISO ships the GA 6.8, which cannot see the full GTT pool) and the GRUB parameters that give the GPU a **120 GiB GTT pool**.

## Pieces

| Piece | Value | Why |
|---|---|---|
| OS | Ubuntu Server **24.04.x LTS** | blessed pair for gfx1151 in the ROCm matrix |
| Kernel | `linux-generic-hwe-24.04` → series **7.0** | the GA 6.8 on the ISO limits the pool |
| GRUB | `ttm.pages_limit=31457280 ttm.page_pool_size=31457280 amdgpu.cwsr_enable=0` | 120 GiB GTT window |
| None of | desktop, snaps, LVM/LUKS, swap on disk | appliance; swap goes to zram |

## 1. Installation USB

Download the Ubuntu Server 24.04.x ISO and write it to a USB (≥ 8 GB):

```bash
sudo dd if=ubuntu-24.04.X-live-server-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync conv=fsync
```

Replace `/dev/sdX` with your USB **without a partition number** (it gets wiped entirely). Boot from the USB (the boot key is usually `F7`/`F11`/`F12`; with Fast Boot OFF it shows up without fights).

## 2. Installer screens (the important ones)

| Screen | Choice |
|---|---|
| Installation type | `Ubuntu Server` |
| Network | Your interface (cable or WiFi). **Static IP or DHCP reservation** for the node |
| Storage | `Use an entire disk` · whole NVMe · **uncheck LVM** (LUKS disappears too) |
| Swap partition | The installer **creates an 8 GiB `/swap.img`**: removed in step 4 |
| Profile | Server name of your choice · your user · strong password |
| SSH | ✔ `Install OpenSSH server` (identity import: No) |
| Snaps | **None** |

## 3. HWE kernel + GRUB parameters

After the first boot, in the console:

```bash
sudo apt update && sudo apt full-upgrade -y && sudo apt install -y --no-install-recommends linux-generic-hwe-24.04
```

Reboot and verify `uname -r` shows `7.0.0-XX-generic`. Then set the boot parameters:

```bash
sudo cp /etc/default/grub /etc/default/grub.bak && sudo sed -i 's|^GRUB_CMDLINE_LINUX_DEFAULT=.*|GRUB_CMDLINE_LINUX_DEFAULT="quiet ttm.pages_limit=31457280 ttm.page_pool_size=31457280 amdgpu.cwsr_enable=0"|' /etc/default/grub && sudo update-grub
```

Reboot and **verify** (the proof that everything above worked):

```bash
cat /proc/cmdline                                                  # must contain ttm.pages_limit and NOT amdgpu.gttsize
cat /sys/class/drm/card*/device/mem_info_gtt_total                 # 128849018880 (120 GiB)
cat /sys/class/drm/card*/device/mem_info_vram_total                # 1073741824 (1 GiB, BIOS carve)
```

Pin the kernel so it does not upgrade to another series on its own:

```bash
sudo apt-mark hold linux-generic-hwe-24.04 linux-image-generic-hwe-24.04 linux-headers-generic-hwe-24.04
```

## 4. Host memory hygiene

```bash
printf 'vm.swappiness = 1\nvm.max_map_count = 1048576\nvm.overcommit_memory = 1\nvm.page-cluster = 0\nkernel.numa_balancing = 0\n' | sudo tee /etc/sysctl.d/99-nodo-ia.conf >/dev/null && sudo sysctl --system
```

Remove the on-disk swap and enable compressed zram (zstd at 25 % of RAM):

```bash
sudo swapoff /swap.img && sudo sed -i '\|/swap\.img|d' /etc/fstab && sudo rm -f /swap.img
```

```bash
sudo apt install -y zram-tools && sudo sed -i 's/^#\?ALGO=.*/ALGO=zstd/; s/^#\?PERCENT=.*/PERCENT=25/' /etc/default/zramswap && sudo systemctl restart zramswap.service
```

`zramctl` must show a `zstd` zram at ~25 % of RAM. No disk device in `swapon --show`.

Sustained performance:

```bash
sudo apt install -y tuned && sudo tuned-adm profile accelerator-performance
```

## Common errors

| Symptom | Cause | Fix |
|---|---|---|
| `uname -r` still 6.8 | HWE not installed | repeat step 3; `dpkg -l 'linux-*hwe*'` |
| GTT ≈ 60-64 GiB | GRUB not applied | repeat sed + `update-grub`, reboot |
| VRAM ≈ 96 GiB and small GTT | `UMA Frame Buffer Size` too large in BIOS | set back to **1G** (doc 01) |
| `dmesg` conflict with `amdgpu.gttsize` | inherited parameter | remove it from GRUB |

**Do not:** desktop, `do-release-upgrade`, swap on NVMe, LVM, `amdgpu.gttsize` (deprecated), `amdttm.` prefix, and standalone upstream `linux-firmware` (one specific version broke ROCm on gfx1151; stick with the Ubuntu repository one).

## Next step

→ [03-inference-stack.md](03-inference-stack.md)