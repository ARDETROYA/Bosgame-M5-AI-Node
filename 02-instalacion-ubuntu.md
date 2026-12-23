# 02 · Instalación de Ubuntu

> 🌐 [English version](en/02-installing-ubuntu.md)

Objetivo: Ubuntu Server headless con el **kernel HWE 7.0** (el de la serie 24.04.x; el ISO trae el GA 6.8, que no ve todo el pool GTT) y los parámetros de GRUB que dan a la GPU un **pool GTT de 120 GiB**.

## Piezas

| Pieza | Valor | Motivo |
|---|---|---|
| SO | Ubuntu Server **24.04.x LTS** | pareja bendecida por la matriz de ROCm para gfx1151 |
| Kernel | `linux-generic-hwe-24.04` → serie **7.0** | el GA 6.8 del ISO limita el pool |
| GRUB | `ttm.pages_limit=31457280 ttm.page_pool_size=31457280 amdgpu.cwsr_enable=0` | ventana GTT de 120 GiB |
| Sin | escritorio, snaps, LVM/LUKS, swap en disco | appliance; el swap va a zram |

## 1. USB de instalación

Descarga el ISO de Ubuntu Server 24.04.x y escríbelo a un USB (≥ 8 GB):

```bash
sudo dd if=ubuntu-24.04.X-live-server-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync conv=fsync
```

Sustituye `/dev/sdX` por tu USB **sin número de partición** (se borra entero). Arranca del USB (la tecla de boot suele ser `F7`/`F11`/`F12`; con Fast Boot OFF se ve sin peleas).

## 2. Pantallas del instalador (lo importante)

| Pantalla | Elección |
|---|---|
| Tipo de instalación | `Ubuntu Server` |
| Red | Tu interfaz (cable o WiFi). IP **estática o reserva DHCP** para el nodo |
| Almacenamiento | `Use an entire disk` · NVMe completo · **desmarca LVM** (desaparece también LUKS) |
| Partición swap | El instalador **crea `/swap.img` de 8 GiB**: se elimina en el paso 4 |
| Perfil | Nombre de servidor a tu gusto (ej. `mi-nodo-ia`) · tu usuario · contraseña fuerte |
| SSH | ✔ `Install OpenSSH server` (impotar identidad: No) |
| Snaps | **Ninguno** |

## 3. Kernel HWE + parámetros de GRUB

Tras el primer arranque, en consola:

```bash
sudo apt update && sudo apt full-upgrade -y && sudo apt install -y --no-install-recommends linux-generic-hwe-24.04
```

Reinicia y verifica que `uname -r` muestra `7.0.0-XX-generic`. Después fija los parámetros de arranque:

```bash
sudo cp /etc/default/grub /etc/default/grub.bak && sudo sed -i 's|^GRUB_CMDLINE_LINUX_DEFAULT=.*|GRUB_CMDLINE_LINUX_DEFAULT="quiet ttm.pages_limit=31457280 ttm.page_pool_size=31457280 amdgpu.cwsr_enable=0"|' /etc/default/grub && sudo update-grub
```

Reinicia y **verifica** (la prueba de que todo lo anterior sirvió):

```bash
cat /proc/cmdline                                                  # debe contener ttm.pages_limit y NO amdgpu.gttsize
cat /sys/class/drm/card*/device/mem_info_gtt_total                 # 128849018880 (120 GiB)
cat /sys/class/drm/card*/device/mem_info_vram_total                # 1073741824 (1 GiB, carve del BIOS)
```

Fija el kernel para que no suba solo a otra serie:

```bash
sudo apt-mark hold linux-generic-hwe-24.04 linux-image-generic-hwe-24.04 linux-headers-generic-hwe-24.04
```

## 4. Higiene de memoria del host

```bash
printf 'vm.swappiness = 1\nvm.max_map_count = 1048576\nvm.overcommit_memory = 1\nvm.page-cluster = 0\nkernel.numa_balancing = 0\n' | sudo tee /etc/sysctl.d/99-nodo-ia.conf >/dev/null && sudo sysctl --system
```

Elimina el swap en disco y activa zram comprimido (zstd al 25 % de la RAM):

```bash
sudo swapoff /swap.img && sudo sed -i '\|/swap\.img|d' /etc/fstab && sudo rm -f /swap.img
```

```bash
sudo apt install -y zram-tools && sudo sed -i 's/^#\?ALGO=.*/ALGO=zstd/; s/^#\?PERCENT=.*/PERCENT=25/' /etc/default/zramswap && sudo systemctl restart zramswap.service
```

`zramctl` debe mostrar un zram `zstd` de ~25 % de la RAM. Ningún dispositivo de disco en `swapon --show`.

Rendimiento sostenido:

```bash
sudo apt install -y tuned && sudo tuned-adm profile accelerator-performance
```

## Errores comunes

| Síntoma | Causa | Arreglo |
|---|---|---|
| `uname -r` sigue en 6.8 | HWE no instalado | repetir paso 3; `dpkg -l 'linux-*hwe*'` |
| GTT ≈ 60-64 GiB | GRUB sin aplicar | repetir sed + `update-grub`, reiniciar |
| VRAM ≈ 96 GiB y GTT pequeño | `UMA Frame Buffer Size` grande en BIOS | volver a **1G** (doc 01) |
| Conflicto en `dmesg` con `amdgpu.gttsize` | parámetro heredado | quitarlo de GRUB |

**No hacer:** escritorio, `do-release-upgrade`, swap en NVMe, LVM, `amdgpu.gttsize` (deprecado), prefijo `amdttm.`, y `linux-firmware` upstream suelto (una versión concreta rompió ROCm en gfx1151; quédate con el del repositorio de Ubuntu).

## Siguiente paso

→ [03-stack-de-inferencia.md](03-stack-de-inferencia.md)