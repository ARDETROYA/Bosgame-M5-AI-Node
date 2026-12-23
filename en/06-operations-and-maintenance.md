# 06 · Operations and maintenance

> 🌐 [Versión en español](../06-operacion-y-mantenimiento.md)

## Thermals (critical on this chassis)

The Bosgame M5 has **no fan control via hwmon/PWM**: you control it by writing to EC registers through `ec_sys`. Without this, long loads exceed 95 °C and the machine degrades (one fan spikes to 100 % without cooling further).

Requirements:

1. **Secure Boot OFF** (doc 01): with ON, `integrity` lockdown prevents writing to the EC (EPERM).
2. `ec_sys` module with `write_support=1`:

```bash
echo "options ec_sys write_support=1" | sudo tee /etc/modprobe.d/ec_sys.conf
sudo modprobe -r ec_sys && sudo modprobe ec_sys
```

3. A daemon that reads temperature and applies the fan curve. Tested reference:

| Temperature | Fan duty |
|---|---|
| < 48 °C | 0 % (silent idle) |
| 48-58 °C | 30 % |
| 58-66 °C | 45 % |
| 66-72 °C | 60 % |
| 72-76 °C | 80 % |
| Cap (MAX_DUTY) | 80 % |
| Alarm | 90 °C |

With this curve, long loads stabilize at **84-87 °C with the room at 28 °C** (measured). The EC temperature register is **lagged** and freezes if polled faster than every 10 s: use `max(EC, k10temp)` and poll at ≥10 s intervals.

Quick monitoring:

```bash
watch -n5 'cat /sys/class/hwmon/hwmon*/temp1_input'   # millicelsius
```

## Survival after reboots

After `reboot`, check in this order:

```bash
systemctl is-active lemond                      # Lemonade
docker ps --format '{{.Names}} {{.Status}}'     # caddy, speaches (unless-stopped) and the LLM backend
curl -s -H "Authorization: Bearer $TOKEN_HARNESS" http://127.0.0.1:8080/v1/models
```

**Known pitfall:** the LLM backend container is launched by Lemonade on demand and may end up with `restart=no`: if the node reboots, chat does not come back on its own until you reload the model. Fix: reload the model from Lemonade (API/UI) or configure its automatic reload.

## Known pitfalls (field-tested)

| Symptom | Cause | Fix |
|---|---|---|
| Chat answers `content:""` with small `max_tokens` | the model spends the whole budget on `reasoning_content` | raise `max_tokens` or disable reasoning if the engine allows it |
| GPU sees only ~half the RAM | `ttm.pages_limit` missing from GRUB | doc 02 |
| 401 with the correct token in a script | the token is hardcoded and some layer redacts/breaks it | pass the token via environment variable or 0600 file, never as a literal in logged commands |
| Temperatures not dropping despite high duty | mis-calibrated curve or hot room | review the curve; at 28 °C room, 84-87 °C under load is normal |
| Wi-Fi dropping under long loads | MT7925 power save | doc 04 |

## Updates

- **Pin by digest** Docker images (gufo-runtime, speaches, caddy, open-webui): updating = `docker pull` the new version + swap the digest + `up -d`. Never `:latest` in production.
- HWE kernel: `apt-mark hold` (doc 02) so it does not jump series untested.
- `linux-firmware`: stick with Ubuntu's; one specific upstream version broke ROCm on gfx1151.
- Lemonade: update from its PPA when you have a maintenance window (it restarts the backends).

## Minimal backups

| What | Where | Frequency |
|---|---|---|
| `/etc/nodo-ia/secrets.env` | encrypted, off-node | when rotating tokens |
| `Caddyfile` and compose | your config manager (no plaintext tokens if shared) | when changed |
| GGUF models | no backup needed (re-downloadable with sha256) | — |

## Suggested project next steps (roadmap)

- Reproducible benchmarks (tokens/s vs context curve) and acceptance test.
- 24 h soak under sustained load (thermals + stability).
- Remote access over VPN (WireGuard/Tailscale) if ever needed.
- Monitoring (export Lemonade/llama-server metrics to Grafana).