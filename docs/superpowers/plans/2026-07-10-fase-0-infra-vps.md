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

- [ ] **Step 1: Confirmar la red y el Caddyfile (solo lectura)**

Run:
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'docker network inspect n8n_default --format "{{.Name}}: {{range .Containers}}{{.Name}} {{end}}"; echo "---"; cat /opt/n8n/Caddyfile'
```
Expected: la red `n8n_default` existe y contiene `n8n-caddy-1` y `n8n-n8n-1`; el Caddyfile tiene los 3 sitios actuales. **No modificar todavía** — el vhost de CDMC se agrega en Fase 1 (Task 6) cuando exista el contenedor `cdmc-app`.

- [ ] **Step 2: Backup del Caddyfile antes de cualquier edición futura**

Run:
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'cp -n /opt/n8n/Caddyfile /opt/n8n/Caddyfile.pre-cdmc.bak && ls -la /opt/n8n/Caddyfile*'
```
Expected: existe `Caddyfile.pre-cdmc.bak`. (Red de seguridad para revertir el vhost si algo sale mal.)

- [ ] **Step 3 [FRANCO]: DNS del subdominio de staging**

En el panel donde se administra `sbflows.com` (el mismo que resuelve `n8n.sbflows.com` → 187.127.32.55), crear registro **A `cdmc.sbflows.com` → 187.127.32.55** (sin proxy naranja si fuera Cloudflare, para que Caddy pueda emitir el cert Let's Encrypt). Verificar:
```bash
dig +short cdmc.sbflows.com
```
Expected: `187.127.32.55`. (Necesario para que el deploy de Fase 1 obtenga HTTPS.)

### Task 4: Tooling de backups a Backblaze B2

**Files:** Create en el VPS: `/opt/cdmc/backup.sh`, entrada de cron. (Se versionará una copia en el repo `cdmc-web` como `ops/backup.sh` en Fase 1.)

- [ ] **Step 1 [FRANCO]: Cuenta/bucket B2**

En backblaze.com: bucket privado `liniersw-cdmc-backups` + Application Key restringida a ese bucket. Anotar `keyID`, `applicationKey`, endpoint S3 (`s3.<region>.backblazeb2.com`).

- [ ] **Step 2: Instalar y configurar rclone en el VPS**

Run:
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'curl -s https://rclone.org/install.sh | bash && rclone version | head -1'
```
Luego configurar el remote `b2` (no-interactivo, con los datos del Step 1):
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'rclone config create b2 s3 provider=Other access_key_id=<keyID> secret_access_key=<applicationKey> endpoint=s3.<region>.backblazeb2.com'
```
Verificar: `ssh ... 'rclone lsd b2:liniersw-cdmc-backups'` → sin error (bucket vacío OK).

- [ ] **Step 3: Script de backup (parametrizado; se activa en Fase 1 cuando exista la DB)**

`/opt/cdmc/backup.sh` (crear con heredoc por SSH):
```bash
#!/usr/bin/env bash
set -euo pipefail
STAMP=$(date +%Y%m%d-%H%M%S)
OUT=/tmp/cdmc-$STAMP.sql.gz
# el nombre del contenedor Postgres de CDMC se define en Fase 1 (docker-compose de /opt/cdmc)
docker exec cdmc-db pg_dump -U cdmc cdmc | gzip > "$OUT"
rclone copyto "$OUT" "b2:liniersw-cdmc-backups/pg/cdmc-$STAMP.sql.gz"
rclone copy /opt/cdmc/uploads "b2:liniersw-cdmc-backups/uploads" --update
rm -f "$OUT"
# retención: borrar dumps de más de 14 días en B2
rclone delete "b2:liniersw-cdmc-backups/pg" --min-age 14d
echo "backup $STAMP OK"
```
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 'mkdir -p /opt/cdmc && chmod +x /opt/cdmc/backup.sh'   # tras crear el archivo
```

- [ ] **Step 4: Programar cron diario (03:00)**

Run:
```bash
ssh -i ~/.ssh/id_hostinger root@187.127.32.55 '(crontab -l 2>/dev/null; echo "0 3 * * * /opt/cdmc/backup.sh >> /var/log/cdmc-backup.log 2>&1") | crontab - && crontab -l'
```
Expected: la línea aparece en el crontab. **Nota:** el primer run real y la verificación de restore se hacen en Fase 1, cuando el contenedor `cdmc-db` exista (hasta entonces el script fallaría en el `docker exec` — está OK, es esperado).

- [ ] **Step 5: Documentar en SOP**

Agregar a `docs/SOP.md`: comando de restore (`gunzip -c dump.sql.gz | docker exec -i cdmc-db psql -U cdmc cdmc`) y dónde viven las credenciales B2.

---

## Criterio de cierre de Fase 0

- [x] SSH + snapshot de rollback
- [x] Firewall activo y sincronizado (22/80/443)
- [ ] Patrón de proxy compartido confirmado + Caddyfile respaldado
- [ ] `cdmc.sbflows.com` resolviendo a la IP (staging)
- [ ] rclone + B2 + script de backup + cron listos (primer run se valida en Fase 1)

**Gates que dependen de Franco:** cuenta Backblaze B2 (Task 4.1) y registro DNS `cdmc.sbflows.com` (Task 3.3).
