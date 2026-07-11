# Fase 0 — Infraestructura VPS Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dejar el VPS Hostinger (id 1782202, IP 187.127.32.55, Ubuntu 24.04, Campinas-BR) listo para alojar CDMC (y futuros clientes) **reutilizando el stack Caddy existente** como reverse-proxy compartido, sin tocar el n8n en producción.

**Architecture (DECISIÓN: Opción A — Caddy compartido, sin Dokploy):** El VPS ya corre `n8n` + `Caddy` (proyecto compose en `/opt/n8n/`, red `n8n_default`) sirviendo `*.sbflows.com` en 80/443. En vez de instalar un segundo panel/proxy (Dokploy quería 80/443 y chocaba), cada sitio nuevo corre como su propio stack Docker Compose unido a la red `n8n_default`, y se le agrega un vhost al `/opt/n8n/Caddyfile`. Backups por cron (`pg_dump | gzip` + `rclone` a Backblaze B2).

**Tech Stack:** Docker Compose, Caddy 2 (existente), PostgreSQL 17 (por sitio), rclone, Backblaze B2, Hostinger API (MCP `hostinger-vps`).

**Spec:** `docs/superpowers/specs/2026-07-10-rediseno-cdmc-design.md` §2

**Estado del VPS verificado (2026-07-10):** SSH root funciona con `~/.ssh/id_hostinger` (clave ya registrada/adjunta). Disco 5.1 GB / 96 GB. RAM 8 GB (~1 GB en uso). Corriendo: `n8n-caddy-1` (Caddy plano, Caddyfile en `/opt/n8n/Caddyfile`) + `n8n-n8n-1`. Sitios Caddy actuales: `n8n.sbflows.com`, `demo.sbflows.com`, `terrandes.sbflows.com`.

**Comando SSH base:** `ssh -i ~/.ssh/id_hostinger -o BatchMode=yes -o StrictHostKeyChecking=accept-new root@187.127.32.55 '<cmd>'`

**[FRANCO]** = paso que requiere acción manual de una persona (cuenta/navegador).

---

### Task 1: SSH + snapshot de seguridad — ✅ COMPLETADO

- [x] SSH root operativo con `~/.ssh/id_hostinger` (no hizo falta crear clave nueva; ya estaba registrada como "HP Franco Key" y adjunta).
- [x] Snapshot de rollback creado: **id 299330**, `created_at` 2026-07-10T21:23Z, `restore_time` 1800. (Hostinger guarda UNO solo; el anterior era nulo.)

### Task 2: Firewall Hostinger — ✅ COMPLETADO

- [x] Firewall `liniersWebs-base` (**id 326479**) creado, activado y **sincronizado** (`is_synced: true`).
- [x] Reglas de entrada: TCP 22, 80, 443 (accept, any). Resto default-deny. (La regla temporal de 3000 para Dokploy se eliminó — ya no aplica.)
- [x] Verificado post-sync: SSH vivo, 80/443 abiertos (n8n intacto), 3000 bloqueado. Confirmado que los únicos puertos expuestos al exterior son 22/80/443 (`ss -tlnp`); UFW inactivo.

### Task 3: Preparar el patrón de proxy compartido

**Files:** ninguno en este repo (infra en el VPS).

- [x] **Step 1: Confirmar la red y el Caddyfile (solo lectura)** — ✅ red `n8n_default` contiene `n8n-caddy-1` + `n8n-n8n-1`; Caddyfile con los 3 sitios `*.sbflows.com`. El vhost de CDMC se agrega en Fase 1.

- [x] **Step 2: Backup del Caddyfile** — ✅ `/opt/n8n/Caddyfile.pre-cdmc.bak` creado.

- [x] **Step 3: DNS del subdominio de staging** — ✅ hecho por API (DNS de `sbflows.com` está en Hostinger, NS `solar/lunar.dns-parking.com`). Registro **A `cdmc.sbflows.com` → 187.127.32.55** (TTL 300) creado en modo append; verificado resolviendo, zona intacta.

### Task 4: Tooling de backups a Backblaze B2 — ✅ COMPLETADO

**Files:** `/opt/cdmc/backup.sh` + cron en el VPS. (Copia del script en scratchpad; versionar en `cdmc-web` como `ops/backup.sh` en Fase 1.)

- [x] **Step 1: Cuenta/bucket B2** — ✅ bucket **`liniersw-cdmc-backups`** (Private, Encrypted, id `5e24e78921894be693fe011e`, endpoint `s3.us-east-005.backblazeb2.com`). Application Key `cdmc-backup` (keyID `005e47919b63e1e0000000001`) restringida a ese bucket, Read+Write. *(applicationKey en el gestor de Franco, no acá.)*
- [x] **Step 2: rclone configurado** — remote `b2` (s3, provider Other, `no_check_bucket=true`). Verificado end-to-end: `lsd` OK + escritura/borrado real (`healthcheck.txt`) OK.
- [x] **Step 3: Script de backup** — `/opt/cdmc/backup.sh` instalado (pg_dump|gzip → `b2:.../pg/`, uploads → `b2:.../uploads`, retención 14 días).
- [x] **Step 4: Cron diario 03:00** — `0 3 * * * /opt/cdmc/backup.sh >> /var/log/cdmc-backup.log 2>&1` en crontab de root.
- [ ] **Step 5: Primer run real + verificación de restore** — pendiente hasta Fase 1 (necesita el contenedor `cdmc-db`). Restore: `gunzip -c dump.sql.gz | docker exec -i cdmc-db psql -U cdmc cdmc`.

---

## Criterio de cierre de Fase 0

- [x] SSH + snapshot de rollback
- [x] Firewall activo y sincronizado (22/80/443)
- [x] Patrón de proxy compartido confirmado + Caddyfile respaldado
- [x] `cdmc.sbflows.com` resolviendo a la IP (staging) — creado por API
- [x] rclone + B2 + script de backup + cron listos (primer run se valida en Fase 1)

**FASE 0 COMPLETA.** Sin gates pendientes. Único ítem diferido: primer backup real + verificación de restore (Fase 1, requiere `cdmc-db`).
