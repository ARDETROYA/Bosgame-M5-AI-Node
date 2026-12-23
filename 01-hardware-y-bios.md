# 01 · Hardware y BIOS

> 🌐 [English version](en/01-hardware-and-bios.md)

## Hardware objetivo

| Componente | Valor |
|---|---|
| Equipo | Bosgame M5 (AI Top / Mini-PC) |
| CPU/APU | AMD Ryzen AI Max+ 395 (Strix Halo, 8 núcleos / 16 hilos Zen 5 + iGPU Radeon 8060S) |
| GPU | gfx1151 (RDNA 3.5), vía `/dev/kfd` + `/dev/dri/renderD128` |
| Memoria | 128 GB LPDDR5X-8000 **unificada** (CPU+GPU comparten el mismo pool) |
| Almacenamiento | NVMe 2 TB (ext4, sin LVM ni LUKS para un appliance) |
| Red | Ethernet + Wi-Fi MediaTek MT7925 (`mt7925e`) |
| Firmware probado | BIOS 3.12 · EC 3.11 |

**Por qué esta máquina:** la memoria unificada permite cargar modelos que en una GPU dedicada exigirían mucha más VRAM de la asequible. A cambio, el techo de rendimiento es el ancho de banda (~218 GB/s), así que la configuración correcta (pool GTT grande, ventiladores controlados) importa más que cualquier otro ajuste.

## Ajustes de BIOS

Entra con `Del` (o la tecla que indique el POST). Valores probados:

| Ajuste | Valor | Motivo |
|---|---|---|
| `UMA Frame Buffer Size` | **1G** (el mínimo de la rama de firmware 3.12) | La VRAM dedicada del carve debe ser mínima: el pool real es GTT (memoria compartida). Si lo dejas grande (p. ej. 96G), la GPU "ve" memoria pero el pool GTT se colapsa. |
| **Secure Boot** | **OFF** | Necesario para escribir en el EC (`ec_sys write_support=1`) y controlar los ventiladores. Con ON, el lockdown `integrity` bloquea la escritura (EPERM). |
| `Fast Boot` | OFF | Permite ver el USB en el instalador y evitar saltos de POST. |
| Power Mode | Balanced (~85 W) | Sostenible térmicamente; los modos agresivos no se sostienen con ambos ventiladores. |
| IOMMU | Auto | Sin cambios. |
| CSM | Desactivado (UEFI puro) | Instalación UEFI estándar. |

> **No hay control PWM/hwmon normal de ventiladores en esta placa**: el control va por registros del EC vía `ec_sys`. Eso se configura en la [doc 06](06-operacion-y-mantenimiento.md) y es **obligatorio**: sin él, las cargas largas superan 95 °C y un ventilador colapsa al 100 % de ruido sin enfriar más.

## Verificación tras instalar el SO

```bash
# La GPU debe ver un pool GTT de ~120 GiB y un carve de 1 GiB:
cat /sys/class/drm/card*/device/mem_info_gtt_total   # esperado: 128849018880
cat /sys/class/drm/card*/device/mem_info_vram_total  # esperado: 1073741824
ls -l /dev/kfd /dev/dri/renderD128                   # ambos deben existir
```

Si el GTT sale por la mitad (~60 GiB), falta la configuración de GRUB de la [doc 02](02-instalacion-ubuntu.md).

## Siguiente paso

→ [02-instalacion-ubuntu.md](02-instalacion-ubuntu.md)