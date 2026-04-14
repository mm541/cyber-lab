# 🧩 How to Add Any New Practice Module

This lab is designed so that **adding a new topic = adding a new folder**.
You never touch `core-network/`. You never break existing modules.

---

## The Universal 4-Step Pattern

### Step 1 — Create the folder
```bash
# Replace 'my-topic' with your module name
# Examples: forensics, iot-lab, cloud-lab, malware-lab, blue-team
mkdir -p cyber-lab/my-topic
cd cyber-lab/my-topic
```

### Step 2 — Create `docker-compose.yml` with this exact header

```yaml
# ALWAYS start with this block — it connects to the core network
networks:
  lab_bridge:
    external: true   # owned by core-network, we just borrow it

services:

  my_service:
    image: some/image:latest
    container_name: lab_myservice   # prefix 'lab_' for easy filtering
    networks: [lab_bridge]
    restart: unless-stopped
    # ... rest of config
```

### Step 3 — Bring it up independently
```bash
# From YOUR module folder only — does NOT restart core-network
docker compose up -d

# Verify it joined the bridge
docker network inspect lab_bridge | grep -A3 '"Name"'
```

### Step 4 — Reach it from your attack box
```bash
# Every container on lab_bridge is reachable by container name as DNS
# From inside the kali container:
ping lab_myservice
nmap -sV lab_dvwa
curl http://lab_juiceshop:3000
```

---

## Real-World Examples

### Example A: Adding a CTF challenge server
```bash
mkdir -p cyber-lab/ctf-box
cat > cyber-lab/ctf-box/docker-compose.yml << 'EOF'
networks:
  lab_bridge:
    external: true

services:
  # CTFd — self-hosted CTF platform
  ctfd:
    image: ctfd/ctfd:latest
    container_name: lab_ctfd
    networks: [lab_bridge]
    ports: ["8000:8000"]
    environment:
      SECRET_KEY: "changeme-in-prod"
    restart: unless-stopped
EOF

docker compose -f cyber-lab/ctf-box/docker-compose.yml up -d
```

### Example B: Adding a cloud security practice environment
```bash
mkdir -p cyber-lab/cloud-lab
cat > cyber-lab/cloud-lab/docker-compose.yml << 'EOF'
networks:
  lab_bridge:
    external: true

services:
  # LocalStack — fake AWS for cloud hacking practice
  localstack:
    image: localstack/localstack:latest
    container_name: lab_localstack
    networks: [lab_bridge]
    ports: ["4566:4566"]
    environment:
      SERVICES: s3,iam,lambda,ec2,sts
      DEBUG: "1"
    restart: unless-stopped
EOF
```

### Example C: Adding an IoT/embedded target
```bash
mkdir -p cyber-lab/iot-lab
cat > cyber-lab/iot-lab/docker-compose.yml << 'EOF'
networks:
  lab_bridge:
    external: true

services:
  # Firmadyne — IoT firmware emulation
  mqtt-broker:
    image: eclipse-mosquitto:latest
    container_name: lab_mqtt
    networks: [lab_bridge]
    ports: ["1883:1883", "8883:8883"]
    restart: unless-stopped
    
  # Vulnerable MQTT device simulator
  iot-target:
    image: cmccambridge/mosquitto-unraid:latest
    container_name: lab_iot_target
    networks: [lab_bridge]
    restart: unless-stopped
EOF
```

---

## Teardown Without Affecting Others

```bash
# Only stops YOUR module — core-network and other modules keep running
docker compose -f cyber-lab/my-topic/docker-compose.yml down

# Nuclear option — remove everything including volumes
docker compose -f cyber-lab/my-topic/docker-compose.yml down -v
```

---

## Resource Limits (prevent one module from eating all RAM)

```yaml
services:
  heavy_service:
    image: some/image
    deploy:
      resources:
        limits:
          memory: 1g     # never uses more than 1 GB RAM
          cpus: "1.5"    # capped at 1.5 CPU cores
```
