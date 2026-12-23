# 04 · Network and security

> 🌐 [Versión en español](../04-red-y-seguridad.md)

Principle: **the node is a LAN appliance**. No ports to the internet, no unauthenticated local APIs, no exposed admin services.

## Network surface

| What | Where | Why |
|---|---|---|
| Caddy `:8080` | the only public listener on `0.0.0.0` | single gateway with tokens |
| Lemonade `:13305`, speaches `:8000`, llamacpp `:8001` | `127.0.0.1` only | unreachable from the network |
| SSH `:22` | LAN, key only | administration access |

## Stable IP

Create a DHCP reservation on your router for the node's MAC (or a static IP via netplan). Without a fixed IP, every client points at a moving target.

If you use Wi-Fi on the node (common on this machine, MediaTek MT7925):

```bash
# Prevent power save from dropping the connection under long loads:
sudo tee /etc/NetworkManager/conf.d/wifi-powersave-off.conf >/dev/null <<'EOF'
[connection]
wifi.powersave = 2
EOF
sudo systemctl restart NetworkManager
```

And disable sleep (a node that sleeps is useless):

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Optional: mDNS (`avahi-daemon`) to resolve it as `<hostname>.local` and not depend on the IP.

## Hardened SSH

```bash
# Keys only, no passwords (run one line at a time):
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?KbdInteractiveAuthentication.*/KbdInteractiveAuthentication no/' /etc/ssh/sshd_config
sudo systemctl reload ssh
```

Your public key in `~/.ssh/authorized_keys` (0600). Sudo: if you plan to automate, the comfortable way is `NOPASSWD` for your user; otherwise sudo with password and automate by hand.

## Firewall

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw allow from <YOUR_SUBNET> to any port 22 proto tcp   # SSH only from your subnet
sudo ufw allow from <YOUR_SUBNET> to any port 8080 proto tcp # API only from your subnet
sudo ufw enable
```

(`<YOUR_SUBNET>` is your local network, e.g. `192.168.X.0/24`.)

## Tokens

- Two tokens in `/etc/nodo-ia/secrets.env` (0600, root): `TOKEN_HARNESS` (chat/embeddings) and `TOKEN_VOICE` (voice). Separating them lets you rotate one without taking the other down.
- In clients, keep the token in an environment variable or your own 0600 file; **never** in code or repositories.
- Rotation: generate a new one with `openssl rand -hex 24`, update `secrets.env`, restart Caddy and update your clients.

## What NOT to do

- Do not expose `:8080` (or anything) to the internet with port forwarding. If you ever need remote access, do it over VPN (WireGuard/Tailscale), not an open port.
- Do not put Lemonade or speaches on `0.0.0.0`: you lose Caddy's token layer.
- Do not push `secrets.env`, a Caddyfile with embedded tokens, or SSH keys to GitHub.

## Next step

→ [05-use-cases.md](05-use-cases.md)