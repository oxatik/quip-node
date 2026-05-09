# quip-node
The Worldwide Quantum Computer,
Compute faster with the right quantum processors for your job & get paid for deploying quantum algorithms.


## Requirements

- Ubuntu 22.04 VPS (minimum 2 CPU, 4GB RAM, 20GB SSD)
- Docker + Docker Compose installed
- Open ports: `20049/udp`, `20049/tcp`, `20050/tcp`
- A GitLab account with access to the [nodes.quip.network](https://gitlab.com/quip.network/nodes.quip.network) repo
- An EVM wallet address (MetaMask / Rabby)

---

## Step 1 — Install Docker

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | bash
sudo systemctl enable docker && sudo systemctl start docker
sudo apt install docker-compose-plugin -y
```

Verify:

```bash
docker --version
docker compose version
```

---

## Step 2 — Open Ports

```bash
ufw allow 20049/udp
ufw allow 20049/tcp
ufw allow 20050/tcp
```

---

## Step 3 — Clone the Repo

You need a GitLab Personal Access Token with `read_repository` scope.
Generate one at: https://gitlab.com/-/profile/personal_access_tokens

```bash
git clone https://YOUR_GITLAB_USERNAME:YOUR_TOKEN@gitlab.com/quip.network/nodes.quip.network.git
cd nodes.quip.network
```

---

## Step 4 — Generate Your Secret

```bash
openssl rand -hex 32
```

Copy the output — this is your `secret` value.

> ⚠️ **Do NOT use your wallet private key here.**
> The `secret` is just a random identifier for your node. Generate a fresh one with the command above.

---

## Step 5 — Configure the Node

```bash
cp data/config.cpu.toml data/config.toml
nano data/config.toml
```

> ⚠️ **IMPORTANT — Do NOT rewrite the file from scratch!**
>
> The template `config.cpu.toml` already contains the required `[global]` section header.
> If you overwrite the whole file or paste only the values, `[global]` gets lost
> and the entrypoint script **silently ignores all your settings**.
>
> **Symptom if `[global]` is missing:**
> ```
> Config: public_host= public_port=
> Config: node_name= auto_mine=
> ```
> All values show blank in logs even though they exist in the file.
>
> **Always copy the template first, then edit only the values inside nano.**

Inside nano, find and edit **only these lines** — keep everything else untouched:

```toml
node_name = "YourHandle - 0xYourWalletAddress"
public_host = "YOUR_VPS_IP"
secret = "YOUR_GENERATED_HEX_SECRET"
auto_mine = true
```

Also set workers under `[cpu]`:

```toml
[cpu]
workers = 6
```

Replace the placeholders:

| Placeholder | What to put |
|-------------|-------------|
| `YOUR_VPS_IP` | Your server public IP — run `curl -s ifconfig.me` |
| `YOUR_GENERATED_HEX_SECRET` | Output of `openssl rand -hex 32` |
| `YourHandle - 0xYourWalletAddress` | e.g. `0xatik - 0x331a4037Df7429eC386b8975482CC6854188FAF1` |

**Node name format is critical:** use `Handle - 0xWallet` with space-dash-space exactly.
This is how Quip maps your node to your wallet for rewards.

**Workers:** recommended to use total CPU cores minus 2 (e.g. 8 cores → `workers = 6`).

Save: `Ctrl+X` → `Y` → `Enter`

Verify your config looks correct:

```bash
cat data/config.toml | grep -E "node_name|public_host|secret|workers"
```

---

## Step 6 — Configure Environment

```bash
cp env.example .env
nano .env
```

Set these two lines:

```env
QUIP_HOSTNAME=YOUR_VPS_IP
CERT_EMAIL=
```

- Use your VPS IP for `QUIP_HOSTNAME` (no port number, just the IP)
- Leave `CERT_EMAIL` blank if using an IP address, not a domain

Save: `Ctrl+X` → `Y` → `Enter`

---

## Step 7 — Fix Directory Permissions

The node runs as user `quip` (uid=1000) inside Docker. Create and permission the required directories before starting:

```bash
mkdir -p data/telemetry data/logs data/certs data/webroot
chmod -R 777 data/
```

> Without this step you will get:
> ```
> PermissionError: [Errno 13] Permission denied: 'telemetry'
> ```

---

## Step 8 — Check for Port Conflicts

```bash
ss -tlnp | grep -E ':80|:443'
```

If ports 80 or 443 are already in use by another service, comment them out in `docker-compose.yml`:

```yaml
# - "80:80"
# - "443:443"
```

---

## Step 9 — Start the Node

```bash
docker compose --profile cpu up -d
```

Check logs:

```bash
docker compose logs -f cpu
```

**Healthy output looks like:**

```
Starting mining with 8 miners...
🏁 Mining started on block 6...
[Block-6] Mined! Nonce: 2902991144630763181
CPU-5 won block in 1.81s
Candidate Block 6-5ffe70d9 mined on this node!
Accepted block 6-5ffe70d9 from 0xatik
```

Press `Ctrl+C` to exit logs — the node keeps running in the background.

---

## Step 10 — Enable Auto-Updates

```bash
chmod +x cron.sh
./cron.sh --install
```

This installs an hourly cron job that pulls the latest image automatically.

---

## Maintenance Commands

| Task | Command |
|------|---------|
| View logs | `docker compose logs -f cpu` |
| Restart node | `docker compose restart cpu` |
| Force update image | `docker compose pull cpu && docker compose up -d cpu` |
| Stop node | `docker compose --profile cpu down` |
| View auto-update logs | `tail -f data/update.log` |

---

## Common Issues & Fixes

**`Config: public_host= node_name=` (all blank in logs)**
→ Your config is missing the `[global]` section. You likely overwrote the file instead of editing it.
→ Fix: `cp data/config.cpu.toml data/config.toml` then edit only the values inside nano.

**`PermissionError: [Errno 13] Permission denied: 'telemetry'`**
→ Run: `mkdir -p data/telemetry data/logs data/certs data/webroot && chmod -R 777 data/`

**`public_host must be a hostname or IP without a port`**
→ Use only the IP, no port: `public_host = "1.2.3.4"` not `"1.2.3.4:20049"`

**`port already in use` (80 or 443)**
→ Comment out those port lines in `docker-compose.yml` (see Step 8)

**`Local version X.X.X is outdated`**
→ Run `./cron.sh` to force-pull the latest image, then restart

**`No peers connected, automining`**
→ Normal during network congestion. Node is still mining. Keep it running.

**GitLab clone returns 404**
→ Use `quip.network` (dot) not `quip-network` (dash) in the URL



## Resources

- [Official Repo](https://gitlab.com/quip.network/nodes.quip.network)
- [Quip Network Discord](https://discord.gg/quipnetwork)
- [Quest Dashboard](https://quest.quip.network/airdrop)
- [Account Page](https://account.quip.network)
- [Telemetry Dashboard](https://quip-dashboard.netlify.app)

---

*Guide by [@0xatik](https://github.com/0xatik) — includes permission fix and `[global]` config warning not clearly explained in the official guide.*
