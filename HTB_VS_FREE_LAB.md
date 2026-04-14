# 🆚 HackTheBox vs This Free Lab — Complete Comparison

**Short answer: Yes, you can replicate ~85–90% of what HTB offers for free.**
The remaining 10–15% is HTB's proprietary machines which are unique — but free
alternatives cover the same *skill domains* completely.

---

## What HTB Offers and Your Free Equivalent

### 1. 🖥️ HTB Machines (Linux & Windows boxes to pwn)

HTB's core product. Boot a machine, enumerate, exploit, get root.

| HTB | Free Alternative | Setup |
|-----|----------------|-------|
| HTB Linux machines | **VulnHub** (500+ free VMs) | Download `.ova`, import in VirtualBox/VMware |
| HTB Windows machines | **VulnHub Windows VMs** | Same — download and run |
| Retired HTB machines | **IPPSEC YouTube** | Walkthroughs of every retired box |
| Starting Point (beginner) | **TryHackMe free tier** | Free guided beginner rooms |

**How to run VulnHub machines alongside your lab:**
```bash
# VulnHub machines are VirtualBox/VMware VMs, not Docker
# 1. Download from https://www.vulnhub.com
# 2. Import into VirtualBox
# 3. Set the VM's network adapter to "Host-only" or "Internal Network"
# 4. Your Kali attack-box can reach it via the shared host-only network

# Recommended VulnHub machines by skill level:
# Beginner:  Kioptrix 1-5, Mr-Robot, Basic Pentesting
# Medium:    SickOS, HackLAB, Vulnix
# Hard:      Raven, Symfonos, The Planets series
```

---

### 2. 🌐 HTB Web Challenges

XSS, SQLi, SSRF, JWT abuse, template injection, deserialization, OAuth…

| HTB Challenge Type | Free Docker Equivalent | Image |
|---|---|---|
| SQL Injection | DVWA (SQLi module) | `ghcr.io/digininja/dvwa` |
| XSS / CSRF | WebGoat, Juice Shop | `webgoat/webgoat` |
| SSRF | Juice Shop, custom labs | `bkimminich/juice-shop` |
| JWT attacks | jwt-cracker labs | manual setup |
| Deserialization | WebGoat Java section | `webgoat/webgoat` |
| SSTI | HackTheBox-style BWAPP | `raesene/bwapp` |
| API hacking | crAPI (OWASP vulnerable API) | `owasp/crapi` |
| OAuth / OIDC | custom lab | manual |
| GraphQL | DVGA (Damn Vulnerable GraphQL App) | `dolevf/dvga` |

Add these to `targets-web/docker-compose.yml` under `services:`:
```yaml
  dvga:
    image: dolevf/dvga:latest
    container_name: lab_dvga
    networks: [lab_bridge]
    ports: ["5013:5013"]
    restart: unless-stopped

  crapi:
    image: owasp/crapi:latest
    container_name: lab_crapi
    networks: [lab_bridge]
    ports: ["8888:8888"]
    restart: unless-stopped
```

---

### 3. 🔐 HTB Crypto & Reversing Challenges

| HTB Category | Free Tools | How to Practice |
|---|---|---|
| **Cryptography** | CryptoHack (free site) | cryptohack.org — 200+ puzzles |
| **Reversing** | crackmes.one, reversing.kr | Download binaries, use Ghidra/radare2 |
| **Pwn / Binary Exploit** | pwn.college (free), ROP Emporium | pwn.college has 1000+ challenges |
| **Forensics** | CyberDefenders (free tier) | Pre-made PCAP, memory, disk images |
| **Steganography** | StegOnline, CTF archives | picoCTF archive |

Add these to `attack-box/docker-compose.yml` under `services:`:
```yaml
  ghidra:
    image: ghcr.io/blacktop/ghidra:latest
    container_name: lab_ghidra
    networks: [lab_bridge]
    ports: ["8080:8080"]   # web UI
    restart: unless-stopped

  pwntools-env:
    image: pwntools/pwntools:latest
    container_name: lab_pwntools
    networks: [lab_bridge]
    tty: true
    stdin_open: true
    restart: unless-stopped
```

---

### 4. 🏢 HTB Pro Labs (Active Directory — most expensive tier)

Pro Labs like **RastaLabs**, **Offshore**, **APTLabs** cost $14–28/month extra.
These are full corporate AD environments with multiple DCs, trusts, and GPO attacks.

**You can build ~80% of this free:**

```bash
# GOAD (Game of Active Directory) — FREE, open source
# 5-machine AD lab: 2 DCs, workstations, trusts, ESAE
# https://github.com/Orange-Cyberdefense/GOAD

# Requires: VirtualBox + Vagrant
sudo apt install virtualbox vagrant
git clone https://github.com/Orange-Cyberdefense/GOAD
cd GOAD
vagrant up   # spins up full Windows AD lab (~15-20 min)
```

**Samba DC in Docker (no Windows license, Linux-based):**
```yaml
# targets-ad/docker-compose.yml
services:
  dc01:
    image: nowsci/samba-domain:latest
    container_name: lab_dc01
    networks:
      lab_bridge:
        ipv4_address: 172.20.0.10
    environment:
      DOMAIN: LAB.LOCAL
      DOMAINPASS: "P@ssw0rd123!"
    cap_add: [NET_ADMIN, SYS_ADMIN]
```

**AD Skills you CAN practice free:**

| HTB Pro Lab Skill | Free Way |
|---|---|
| Kerberoasting | Samba DC + impacket |
| AS-REP Roasting | Samba DC misconfigured users |
| BloodHound enumeration | BloodHound CE (free) on Samba DC |
| Pass-the-Hash | Any DC with weak policies |
| DCSync | GOAD lab |
| GPO abuse | GOAD lab |
| LAPS bypass | GOAD lab |
| Forest trusts | GOAD (2-domain config) |

---

### 5. 🔍 HTB Forensics & DFIR

| HTB | Free Alternative |
|---|---|
| Memory forensics challenges | MemLabs (free GitHub repo) |
| Disk forensics | CyberDefenders BlueTeamLabs |
| PCAP analysis | Malware Traffic Analysis (.org) |
| Threat hunting | Splunk Attack Range (free) |

```bash
# Forensics lab (add as new module)
mkdir -p cyber-lab/forensics-lab
```

`forensics-lab/docker-compose.yml`:
```yaml
networks:
  lab_bridge:
    external: true

services:
  volatility:
    image: phocean/volatility3:latest
    container_name: lab_volatility
    networks: [lab_bridge]
    volumes: ["./dumps:/dumps"]
    tty: true
    stdin_open: true
    restart: unless-stopped
```

---

### 6. ☁️ HTB Cloud Challenges (AWS, Azure, GCP hacking)

HTB now has cloud challenges. Free equivalent:

`cloud-lab/docker-compose.yml`:
```yaml
networks:
  lab_bridge:
    external: true

services:
  localstack:
    image: localstack/localstack:latest
    container_name: lab_aws
    networks: [lab_bridge]
    environment:
      SERVICES: s3,iam,lambda,ec2,sts,secretsmanager
    ports: ["4566:4566"]
    restart: unless-stopped
```

**Practice:**
- IAM privilege escalation (CloudGoat by Rhino Security — free)
- S3 bucket misconfiguration attacks
- SSRF → metadata endpoint exploitation
- Lambda code injection

```bash
git clone https://github.com/RhinoSecurityLabs/cloudgoat
# CloudGoat deploys intentionally vulnerable AWS infra using Terraform
```

---

### 7. 📡 HTB Hardware / IoT Challenges

`iot-lab/docker-compose.yml`:
```yaml
networks:
  lab_bridge:
    external: true

services:
  mqtt:
    image: eclipse-mosquitto:latest
    container_name: lab_mqtt
    networks: [lab_bridge]
    ports: ["1883:1883"]
    restart: unless-stopped

  modbus:
    image: oitc/modbus-server:latest
    container_name: lab_modbus
    networks: [lab_bridge]
    ports: ["502:502"]
    restart: unless-stopped
```

---

## Full HTB Coverage Summary

| HTB Feature | Free Coverage | Quality |
|---|---|---|
| Linux machines (pwn) | VulnHub 500+ VMs | ⭐⭐⭐⭐⭐ |
| Windows machines | VulnHub + GOAD | ⭐⭐⭐⭐ |
| Web challenges | DVWA, Juice Shop, WebGoat, crAPI, DVGA | ⭐⭐⭐⭐⭐ |
| Crypto challenges | CryptoHack | ⭐⭐⭐⭐⭐ |
| Reversing | crackmes.one, pwn.college | ⭐⭐⭐⭐ |
| Binary exploitation (pwn) | pwn.college (1000+ free) | ⭐⭐⭐⭐⭐ |
| Forensics | CyberDefenders, MemLabs | ⭐⭐⭐⭐ |
| Active Directory (Pro Labs) | GOAD, Samba DC | ⭐⭐⭐⭐ |
| Cloud hacking | CloudGoat + LocalStack | ⭐⭐⭐⭐ |
| DFIR / Blue Team | Splunk, ELK, Wazuh | ⭐⭐⭐⭐⭐ |
| IoT / Hardware | MQTT, Modbus simulators | ⭐⭐⭐ |
| HTB Academy (courses) | **TryHackMe free** + TCM Security YouTube | ⭐⭐⭐⭐ |

---

## 💰 What HTB Has That's Hard to Replicate Free

1. **Its specific retired machines** — unique boxes (but walkthroughs exist on YouTube/IPPSEC)
2. **Live competitive environment** — ranked leaderboards, community
3. **Fortress challenges** — corporate-style hardened targets (very unique)
4. **New machine releases** — fresh 0-day-like scenarios weekly

**Everything skill-wise? Fully replicable. The community aspect? That's what you pay for.**

---

## 📚 Free Learning Resources to Pair With This Lab

| Resource | What it covers | Cost |
|---|---|---|
| **pwn.college** | Binary exploitation, from basics to advanced | 🆓 Free |
| **CryptoHack** | Cryptography attacks | 🆓 Free |
| **picoCTF** | All-round CTF for beginners | 🆓 Free |
| **TryHackMe** | Guided rooms (free tier = 20+ rooms) | 🆓 Partial |
| **VulnHub** | 500+ downloadable vulnerable VMs | 🆓 Free |
| **IPPSEC YouTube** | HTB retired machine walkthroughs | 🆓 Free |
| **TCM Security YT** | Practical ethical hacking course | 🆓 Free |
| **PortSwigger Web Academy** | Best web security course, period | 🆓 Free |
| **CyberDefenders** | Blue team / forensics labs | 🆓 Partial |
| **HackTricks** | Pentest cheatsheet / methodology | 🆓 Free |

---

## Recommended Learning Path (using this lab)

```
Month 1-2: Web Hacking
  → targets-web/ with DVWA + Juice Shop
  → PortSwigger Web Academy (free, 200+ labs)

Month 2-3: Linux Privilege Escalation
  → VulnHub easy/medium machines
  → attack-box/ Kali + linPEAS

Month 3-4: Active Directory
  → targets-ad/ Samba DC
  → GOAD for Windows AD
  → BloodHound CE for visualization

Month 4-5: Binary Exploitation
  → pwn.college (free, structured)
  → attack-box/ with pwntools + GDB

Month 5-6: Network + Forensics  
  → core-network/ Wireshark capture
  → forensics-lab/ Volatility + pcap analysis

Month 6+: CTFs
  → PicoCTF, CTFtime.org competitions
  → Self-host CTFd in ctf-box/ module
```
