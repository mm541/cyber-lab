# 🔐 Cyber-Lab — Modular Docker Cybersecurity Lab

A highly decoupled, portable, and scalable self-hosted hacking lab.
Every module is independent — bring up only what you need, on any machine.

---

## 📦 Architecture

```
cyber-lab/
├── core-network/          ← Backbone: isolated bridge network + WireGuard VPN
├── attack-box/            ← Offensive tools (Kali, C2 frameworks, recon)
├── targets-web/           ← Vulnerable web apps (DVWA, Juice Shop, WebGoat…)
├── targets-ad/            ← Active Directory targets (DC, workstations)
├── ctf-platform/          ← CTFd scoreboard, challenge hosting, teams
├── challenge-builder/     ← Your own custom challenges (web, pwn, crypto…)
│   ├── web/
│   ├── pwn/
│   ├── crypto/
│   ├── forensics/
│   ├── machines/
│   └── misc/
└── flag-server/           ← Optional central flag validator
```

All modules share a single Docker bridge network (`lab_bridge`) owned by `core-network`.
Other modules attach to it as `external: true` — **zero tight coupling, fully decoupled**.

---

## ✅ Prerequisites

### Hard Requirements (must have)

| Requirement | Minimum Version | Check command |
|---|---|---|
| **Docker Engine** | 24.x+ | `docker --version` |
| **Docker Compose** (V2 plugin) | 2.20+ | `docker compose version` |
| **RAM** | 4 GB free | `free -h` |
| **Disk** | 20 GB free | `df -h` |

### Install Docker (if not present)

```bash
# Linux (Ubuntu/Debian)
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker

# macOS / Windows
# Install Docker Desktop from https://www.docker.com/products/docker-desktop/
```

### Soft Requirements (nice to have)

| Tool | Why | Install |
|---|---|---|
| `git` | Clone this repo | `sudo apt install git` |
| `wireguard-tools` | Run `wg show` on host | `sudo apt install wireguard-tools` |
| A WireGuard client | Connect your laptop to the lab VPN | [wireguard.com](https://www.wireguard.com/install/) |
| VS Code / Neovim | Edit compose files comfortably | — |

### Portability Matrix

| Platform | Status | Notes |
|---|---|---|
| **Linux (kernel ≥ 5.6)** | ✅ Full native | Fastest — uses in-kernel WireGuard |
| **Linux (kernel < 5.6)** | ✅ Works | Uses userspace boringtun automatically |
| **macOS (Docker Desktop)** | ✅ Works | Uses userspace boringtun |
| **Windows (Docker Desktop / WSL2)** | ✅ Works | Uses userspace boringtun |
| **VPS (DigitalOcean, Hetzner, Linode)** | ✅ Full native | Most have kernel 5.x |
| **GCP / AWS (restricted VMs)** | ✅ Works | `WG_USERSPACE=true` is already set |
| **Raspberry Pi (arm64)** | ✅ Works | linuxserver image is multi-arch |

---

## 🚀 Quick Start

```bash
# 1. Clone
git clone <your-repo-url> cyber-lab && cd cyber-lab/core-network

# 2. Configure
cp .env.example .env
nano .env          # set SERVERURL= your public IP or domain
                   # leave as "auto" for local-only use

# 3. Launch core network + VPN
docker compose up -d

# 4. Get peer configs (choose one)
docker logs lab_wireguard          # QR codes to scan from phone/laptop
ls config/peer_*/                  # .conf files to import into WireGuard client
```

---

## 🎯 Practice Tracks & What to Add

Below are the main cybersecurity domains and exactly what to drop into each module folder.

---

### 🌐 1. Web Application Security  →  `targets-web/`

**What you'll learn:** OWASP Top 10, SQLi, XSS, SSRF, auth bypass, API abuse

| Target | Docker Image | Focus Area |
|---|---|---|
| DVWA | `ghcr.io/digininja/dvwa` | Classic OWASP Top 10 |
| Juice Shop | `bkimminich/juice-shop` | Modern JS/API vulnerabilities |
| WebGoat | `webgoat/webgoat` | Guided lessons |
| BWAPP | `raesene/bwapp` | 100+ vulnerabilities |
| Hackazon | `ianwijaya/hackazon` | E-commerce scenarios |
| Vulhub | per-CVE images | Real-world CVE reproduction |

**`targets-web/docker-compose.yml` starter:**
```yaml
networks:
  lab_bridge:
    external: true

services:
  dvwa:
    image: ghcr.io/digininja/dvwa:latest
    container_name: lab_dvwa
    networks: [lab_bridge]
    ports: ["8080:80"]
    restart: unless-stopped

  juiceshop:
    image: bkimminich/juice-shop:latest
    container_name: lab_juiceshop
    networks: [lab_bridge]
    ports: ["3000:3000"]
    restart: unless-stopped
```

---

### 🏢 2. Active Directory / Windows Security  →  `targets-ad/`

**What you'll learn:** Kerberoasting, AS-REP Roasting, Pass-the-Hash, BloodHound, GPO abuse, LDAP enumeration

| Target | Tool/Image | Notes |
|---|---|---|
| Samba 4 DC | `nowsci/samba-domain` | Linux-based AD, no Windows license needed |
| BadBlood | populate real AD | Seeds DC with misconfigs and vulnerable users |
| GOAD | Vagrant + VirtualBox | Full multi-DC Windows AD lab (advanced) |

**Samba DC starter (no Windows needed):**
```yaml
networks:
  lab_bridge:
    external: true

services:
  samba-dc:
    image: nowsci/samba-domain:latest
    container_name: lab_dc01
    networks:
      lab_bridge:
        ipv4_address: 172.20.0.10
    environment:
      DOMAIN: LAB.LOCAL
      DOMAINPASS: "P@ssw0rd123!"
      DNSFORWARDER: "8.8.8.8"
    cap_add: [NET_ADMIN]
    restart: unless-stopped
```

---

### ⚔️  3. Offensive Tooling  →  `attack-box/`

**What you'll learn:** Reconnaissance, exploitation, post-exploitation, pivoting

| Tool | Docker Image | Use Case |
|---|---|---|
| Kali Linux | `kalilinux/kali-rolling` | Full offensive distro |
| Metasploit | `metasploitframework/metasploit-framework` | Exploitation framework |
| Sliver C2 | `ghcr.io/bishopfox/sliver` | Modern C2 framework |
| Covenant C2 | `cobbr/covenant` | .NET C2 |
| Nmap | `instrumentisto/nmap` | Network scanning |

**Kali attack box starter:**
```yaml
networks:
  lab_bridge:
    external: true

services:
  kali:
    image: kalilinux/kali-rolling:latest
    container_name: lab_kali
    networks: [lab_bridge]
    tty: true
    stdin_open: true
    # Mount your tools/scripts into the container
    volumes: ["./workspace:/root/workspace"]
    restart: unless-stopped
```

---

### 🔍 4. Network Security & Traffic Analysis

**What you'll learn:** Packet inspection, MITM, ARP spoofing, protocol analysis

| Tool | Image | Use Case |
|---|---|---|
| Wireshark (headless) | `linuxserver/wireshark` | Packet capture with web UI |
| Zeek | `blacktop/zeek` | Network traffic analysis |
| Suricata | `jasonish/suricata` | IDS/IPS rules |
| FakeNet-NG | manual | Malware traffic simulation |

Add these to `core-network/docker-compose.yml` alongside WireGuard.

---

### 🛡️ 5. Defensive Security / Blue Team

**What you'll learn:** Log analysis, SIEM, threat hunting, incident response

| Tool | Image | Use Case |
|---|---|---|
| Wazuh | `wazuh/wazuh-manager` | SIEM + HIDS |
| ELK Stack | `docker.elastic.co/…` | Log aggregation + Kibana dashboards |
| Graylog | `graylog/graylog` | Lightweight SIEM |
| Velociraptor | `wlambert/velociraptor` | DFIR & threat hunting |

Create a new module folder `blue-team/` alongside the others — same decoupled pattern.

---

### 🐚 6. Malware Analysis / Reverse Engineering

**What you'll learn:** Static & dynamic analysis, sandbox evasion, binary RE

| Tool | Image | Use Case |
|---|---|---|
| Cuckoo Sandbox | `blacktop/cuckoo` | Automated malware detonation |
| FLARE VM | Windows VM | Full RE toolkit (needs Windows license) |
| Remnux | `remnux/remnux-distro` | Linux-based malware analysis |
| radare2 | `radare/radare2` | Binary analysis |

Create a `malware-lab/` module — **mark it `internal: true`** on the network to prevent accidental egress.

---

### 🔑 7. Cryptography & Steganography

| Tool | Image | Use Case |
|---|---|---|
| Hashcat | `dizcza/docker-hashcat` | GPU password cracking |
| John the Ripper | `phocean/john` | CPU-based cracking |
| StegSolve | manual | Image steganography |

---

## 🗺️ Adding a New Module — The Pattern

Every new module follows the exact same 3-step pattern:

```bash
# 1. Create the folder
mkdir -p cyber-lab/my-new-module

# 2. Create docker-compose.yml with this header
cat > cyber-lab/my-new-module/docker-compose.yml << 'EOF'
networks:
  lab_bridge:
    external: true   # <-- always reference core-network's bridge

services:
  my_service:
    image: some/image
    container_name: lab_myservice
    networks: [lab_bridge]
EOF

# 3. Bring it up
docker compose -f cyber-lab/my-new-module/docker-compose.yml up -d
```

---

## 🔒 Security Notes

| Risk | Mitigation |
|---|---|
| Secrets in git | `config/` and `.env` are in `.gitignore` |
| Internet exposure | Set `internal: true` on `lab_bridge` to cut egress |
| Vulnerable targets on LAN | Run inside WireGuard — peers authenticate via private keys |
| Privilege escalation | WireGuard uses `NET_ADMIN` + `SYS_MODULE` only — no `privileged: true` |

---

## 📊 Resource Guide (what each module costs)

| Module | RAM | CPU | Disk |
|---|---|---|---|
| core-network (WireGuard) | ~50 MB | minimal | ~100 MB |
| targets-web (DVWA + Juice Shop) | ~500 MB | low | ~2 GB |
| attack-box (Kali) | ~1–2 GB | medium | ~5 GB |
| targets-ad (Samba DC) | ~500 MB | low | ~1 GB |
| blue-team (Wazuh) | ~2–4 GB | medium-high | ~10 GB |

**Minimum recommended host spec for a full lab:** 8 GB RAM, 4 cores, 40 GB disk.
