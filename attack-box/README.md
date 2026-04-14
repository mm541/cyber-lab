# attack-box

Offensive toolkit containers (Kali, ParrotOS, custom tooling, C2 frameworks, etc.)

## Usage

Attach to the core network before bringing this stack up:

```yaml
networks:
  lab_bridge:
    external: true
```

Then run:
```bash
docker compose up -d
```
