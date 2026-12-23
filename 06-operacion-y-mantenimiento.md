# 06 · Operación y mantenimiento

> 🌐 [English version](en/06-operations-and-maintenance.md)

## Térmica (crítico en este chasis)

El Bosgame M5 **no tiene control de ventiladores por hwmon/PWM**: se controla escribiendo en los registros del EC vía `ec_sys`. Sin esto, las cargas largas superan 95 °C y el equipo se degrada (un ventilador se dispara al 100 % sin enfriar más).

Requisitos:

1. **Secure Boot OFF** (doc 01): con ON, el lockdown `integrity` impide escribir en el EC (EPERM).
2. Módulo `ec_sys` con `write_support=1`:

```bash
echo "options ec_sys write_support=1" | sudo tee /etc/modprobe.d/ec_sys.conf
sudo modprobe -r ec_sys && sudo modprobe ec_sys
```

3. Un daemon que lea temperatura y aplique la curva de ventilador. Referencia probada:

| Temperatura | Duty ventilador |
|---|---|
| < 48 °C | 0 % (reposo silencioso) |
| 48-58 °C | 30 % |
| 58-66 °C | 45 % |
| 66-72 °C | 60 % |
| 72-76 °C | 80 % |
| Tope (MAX_DUTY) | 80 % |
| Alarma | 90 °C |

Con esta curva, cargas largas se estabilizan en **84-87 °C con la sala a 28 °C** (medido). El registro de temperatura del EC va **retardado** y se congela si se sondea cada <10 s: usa `max(EC, k10temp)` y sondea cada ≥10 s.

Monitorización rápida:

```bash
watch -n5 'cat /sys/class/hwmon/hwmon*/temp1_input'   # milicelsius
```

## Supervivencia tras reinicios

Tras `reboot`, comprueba en este orden:

```bash
systemctl is-active lemond                      # Lemonade
docker ps --format '{{.Names}} {{.Status}}'     # caddy, speaches (unless-stopped) y backend LLM
curl -s -H "Authorization: Bearer $TOKEN_HARNESS" http://127.0.0.1:8080/v1/models
```

**Pitfall conocido:** el contenedor del backend LLM lo lanza Lemonade bajo demanda y puede quedar con `restart=no`: si el nodo se reinicia, el chat no vuelve solo hasta volver a cargar el modelo. Solución: recargar el modelo desde Lemonade (API/UI) o configurar su recarga automática.

## Pitfalls conocidos (experimentados)

| Síntoma | Causa | Arreglo |
|---|---|---|
| Chat responde `content:""` con `max_tokens` pequeño | el modelo gasta todo el presupuesto en `reasoning_content` | subir `max_tokens` o desactivar razonamiento si el motor lo permite |
| GPU ve solo ~mitad de la RAM | falta `ttm.pages_limit` en GRUB | doc 02 |
| 401 con el token correcto en un script | el token se hardcodea y alguna capa lo redacta/rompe | pasar el token por variable de entorno o fichero 0600, nunca literal en comandos logueados |
| Temperaturas que no bajan pese a duty alto | curva mal calibrada o sala calor | revisa la curva; a 28 °C de sala lo normal es 84-87 °C bajo carga |
| Wi-Fi que se cae en cargas largas | power save del MT7925 | doc 04 |

## Actualizaciones

- **Pina por digest** las imágenes Docker (gufo-runtime, speaches, caddy, open-webui): actualizar = `docker pull` de la nueva versión + sustituir el digest + `up -d`. Nunca `:latest` en producción.
- Kernel HWE: `apt-mark hold` (doc 02) para que no suba de serie sin probar.
- `linux-firmware`: quédate con el de Ubuntu; una versión upstream concreta rompió ROCm en gfx1151.
- Lemonade: actualiza desde su PPA cuando tengas una ventana de mantenimiento (reinicia backends).

## Backups mínimos

| Qué | Dónde | Frecuencia |
|---|---|---|
| `/etc/nodo-ia/secrets.env` | cifrado fuera del nodo | al rotar tokens |
| `Caddyfile` y compose | tu gestor de configs (sin tokens en claro si se comparte) | al cambiar |
| Modelos GGUF | no hace falta backup (se re-descargan con sha256) | — |

## Siguientes pasos del proyecto (roadmap sugerido)

- Benchmarks reproducibles (curva tokens/s vs contexto) y prueba de aceptación.
- Soak de 24 h con carga sostenida (térmica + estabilidad).
- Acceso remoto por VPN (WireGuard/Tailscale) si algún día hace falta.
- Monitorización (export metrics de Lemonade/llama-server a Grafana).