# 04 · Red y seguridad

> 🌐 [English version](en/04-network-and-security.md)

Principio: **el nodo es un appliance de LAN**. Nada de puertos al internet, APIs locales sin autenticación, ni servicios de administración expuestos.

## Superficie de red

| Qué | Dónde | Por qué |
|---|---|---|
| Caddy `:8080` | la única escucha pública en `0.0.0.0` | puerta única con tokens |
| Lemonade `:13305`, speaches `:8000`, llamacpp `:8001` | solo `127.0.0.1` | inalcanzables desde la red |
| SSH `:22` | LAN, solo clave | acceso de administración |

## IP estable

Reserva DHCP en tu router para la MAC del nodo (o IP estática por netplan). Sin IP fija, cada cliente apunta a un blanco móvil.

Si usas Wi-Fi en el nodo (común en este equipo, MediaTek MT7925):

```bash
# Evitar que el power save corte la conexión en cargas largas:
sudo tee /etc/NetworkManager/conf.d/wifi-powersave-off.conf >/dev/null <<'EOF'
[connection]
wifi.powersave = 2
EOF
sudo systemctl restart NetworkManager
```

Y desactiva el sleep (un nodo que se duerme no sirve):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Opcional: mDNS (`avahi-daemon`) para resolverlo como `<hostname>.local` y no depender de la IP.

## SSH endurecido

```bash
# Solo clave, sin contraseñas (ejecuta una línea cada una):
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?KbdInteractiveAuthentication.*/KbdInteractiveAuthentication no/' /etc/ssh/sshd_config
sudo systemctl reload ssh
```

Tu clave pública en `~/.ssh/authorized_keys` (0600). Sudo: si vas a automatizar, la vía cómoda es `NOPASSWD` para tu usuario; si no, sudo con contraseña y automatiza a mano.

## Firewall

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw allow from <TU_SUBRED> to any port 22 proto tcp   # SSH solo desde tu subred
sudo ufw allow from <TU_SUBRED> to any port 8080 proto tcp # API solo desde tu subred
sudo ufw enable
```

(`<TU_SUBRED>` es tu red local, p. ej. `192.168.X.0/24`.)

## Tokens

- Dos tokens en `/etc/nodo-ia/secrets.env` (0600, root): `TOKEN_HARNESS` (chat/embeddings) y `TOKEN_VOICE` (voz). Separarlos permite rotar uno sin tumbar el otro.
- En los clientes, guarda el token en una variable de entorno o fichero 0600 propio; **nunca** en el código ni en repositorios.
- Rotación: genera uno nuevo con `openssl rand -hex 24`, actualiza `secrets.env`, reinicia Caddy y actualiza tus clientes.

## Qué NO hacer

- No exponer `:8080` (o nada) a internet con port forwarding. Si un día necesitas acceso remoto, hazlo por VPN (WireGuard/Tailscale), no por puerto abierto.
- No poner Lemonade o speaches en `0.0.0.0`: pierdes la capa de tokens de Caddy.
- No subir `secrets.env`, `Caddyfile` con tokens embebidos, ni claves SSH a GitHub.

## Siguiente paso

→ [05-casos-de-uso.md](05-casos-de-uso.md)