# Fase 0 — Infraestructura VPS Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Dejar el VPS Hostinger (id 1782202, IP 187.127.32.55, Ubuntu 24.04, Campinas-BR) operativo como plataforma multi-cliente: Dokploy + PostgreSQL 17 + backups a Backblaze B2, con snapshot de seguridad y firewall.

**Architecture:** Dokploy (panel self-host sobre Docker) gestiona apps y bases de datos como stacks aislados. Postgres corre como servicio de Dokploy en red interna. Los backups salen por `pg_dump` programado hacia un bucket S3-compatible de B2.

**Tech Stack:** Dokploy (última estable), Docker, PostgreSQL 17, Backblaze B2, Hostinger API (vía MCP `hostinger-vps`).

**Spec:** `docs/superpowers/specs/2026-07-10-rediseno-cdmc-design.md` §2

**Nota de ejecución:** varios pasos usan el MCP de Hostinger (disponible en esta sesión) y otros requieren acción manual de Franco (crear cuentas). Los pasos manuales están marcados **[FRANCO]**.

---

### Task 1: Acceso SSH y snapshot de seguridad

**Files:** ninguno (infra).

- [ ] **Step 1: Verificar/crear clave SSH local**

Run: `ls ~/.ssh/id_ed25519.pub || ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -N "" -C "karim-liniersWebs"`
Expected: existe `~/.ssh/id_ed25519.pub`

- [ ] **Step 2: Registrar la clave en Hostinger (MCP)**

Llamar `mcp__hostinger-vps__VPS_createPublicKeyV1` con `{ name: "karim-liniersWebs", key: "<contenido de ~/.ssh/id_ed25519.pub>" }`.
Expected: respuesta con `id` de la clave. Anotar el id.

- [ ] **Step 3: Adjuntar la clave al VPS (MCP)**

Llamar `mcp__hostinger-vps__VPS_attachPublicKeyV1` con `{ virtualMachineId: 1782202, ids: [<id del paso 2>] }`.
Expected: action `state: success` (verificar con `VPS_getActionsV1` si queda pendiente).

- [ ] **Step 4: Verificar acceso SSH**

Run: `ssh -o StrictHostKeyChecking=accept-new root@187.127.32.55 'uname -a && free -h && df -h /'`
Expected: kernel Ubuntu 24.04, ~8 GB RAM, ~100 GB disco. Si falla el login con key, usar `VPS_setRootPasswordV1` como fallback y depurar.

- [ ] **Step 5: Snapshot previo a todo cambio (MCP)**

Llamar `mcp__hostinger-vps__VPS_createSnapshotV1` con `{ virtualMachineId: 1782202 }`.
**Ojo:** Hostinger guarda UN solo snapshot — este pisa cualquier anterior. Confirmar con `VPS_getSnapshotV1` que `created_at` es de hoy.

### Task 2: Firewall

**Files:** ninguno (infra).

- [ ] **Step 1: Crear firewall (MCP)**

`mcp__hostinger-vps__VPS_createNewFirewallV1` con `{ name: "liniersWebs-base" }`. Anotar `id`.

- [ ] **Step 2: Reglas de entrada (MCP)**

Llamar `mcp__hostinger-vps__VPS_createFirewallRuleV1` 4 veces con `firewallId` del paso 1:
1. `{ protocol: "TCP", port: "22", source: "any", source_detail: "any" }` (SSH)
2. `{ protocol: "TCP", port: "80", source: "any", source_detail: "any" }` (HTTP)
3. `{ protocol: "TCP", port: "443", source: "any", source_detail: "any" }` (HTTPS)
4. `{ protocol: "TCP", port: "3000", source: "any", source_detail: "any" }` (UI Dokploy — se cierra en el Step 4 de la Task 3 cuando la UI quede detrás de dominio)

- [ ] **Step 3: Activar firewall en el VPS (MCP)**

`mcp__hostinger-vps__VPS_activateFirewallV1` con `{ firewallId: <id>, virtualMachineId: 1782202 }`.
Expected: `VPS_getFirewallDetailsV1` muestra el firewall `synced` y adjunto. Verificar que SSH sigue funcionando ANTES de cerrar la sesión actual.

### Task 3: Instalar Dokploy

**Files:** ninguno (infra).

- [ ] **Step 1: Actualizar el sistema e instalar**

Run (por SSH):
```bash
apt-get update && apt-get upgrade -y
curl -sSL https://dokploy.com/install.sh | sh
```
Expected: al final imprime la URL de acceso `http://187.127.32.55:3000`. Verifica que Docker y los contenedores `dokploy` estén corriendo: `docker ps` → contenedores `dokploy`, `dokploy-postgres`, `dokploy-redis`, `dokploy-traefik`.

- [ ] **Step 2 [FRANCO]: Crear cuenta admin de Dokploy**

Abrir `http://187.127.32.55:3000`, registrar el usuario admin (email de Franco + password fuerte). Guardar credenciales en el gestor de contraseñas.

- [ ] **Step 3 [FRANCO]: Dominio para el panel (opcional pero recomendado)**

En Dokploy → Settings → Server → asignar un dominio propio al panel (ej. `deploy.<dominio-de-karim>`) con certificado Let's Encrypt, apuntando un registro A a `187.127.32.55`. Si todavía no hay dominio propio, saltear — queda por IP:3000.

- [ ] **Step 4: Cerrar el puerto 3000 (solo si se hizo el Step 3)**

`mcp__hostinger-vps__VPS_deleteFirewallRuleV1` con la regla del puerto 3000 y `VPS_syncFirewallV1`. Verificar que el panel responde por el dominio con HTTPS.

### Task 4: PostgreSQL 17 para CDMC

**Files:** ninguno (infra).

- [ ] **Step 1: Crear proyecto y base**

En Dokploy (UI o API): Project `cdmc` → Create Service → Database → PostgreSQL, imagen `postgres:17`, database `cdmc`, user `cdmc`, password generada (guardar). **No** habilitar puerto externo (la app llega por red interna Docker).

- [ ] **Step 2: Verificar conexión desde dentro del VPS**

Run (por SSH):
```bash
docker ps --format '{{.Names}}' | grep -i cdmc   # nombre real del contenedor
docker exec -it <contenedor-postgres-cdmc> psql -U cdmc -d cdmc -c 'select version();'
```
Expected: `PostgreSQL 17.x`. Anotar el hostname interno del servicio (Dokploy lo muestra en la pestaña del servicio, formato `<proyecto>-<servicio>-<hash>`), se usa en `DATABASE_URL` de la Fase 1.

### Task 5: Backups a Backblaze B2

**Files:** ninguno (infra).

- [ ] **Step 1 [FRANCO]: Crear cuenta/bucket B2**

En backblaze.com: bucket privado `liniersw-cdmc-backups` + Application Key con acceso solo a ese bucket. Anotar: `keyID`, `applicationKey`, endpoint S3 (formato `s3.<region>.backblazeb2.com`) y nombre del bucket.

- [ ] **Step 2: Configurar destino S3 en Dokploy**

Dokploy → Settings → S3 Destinations → Add: nombre `b2-cdmc`, Access Key = keyID, Secret Key = applicationKey, Bucket = `liniersw-cdmc-backups`, Region = la del endpoint, Endpoint = `https://s3.<region>.backblazeb2.com`. Botón "Test connection" → OK.

- [ ] **Step 3: Programar backup diario**

En el servicio Postgres `cdmc` → Backups → Add: destino `b2-cdmc`, schedule `0 3 * * *` (03:00), prefix `pg/cdmc/`, retención 14. Guardar.

- [ ] **Step 4: Backup manual + verificación de restore**

Disparar "Backup now". Verificar en B2 que apareció `pg/cdmc/<timestamp>.sql.gz`. Descargarlo y probar restore local:
```bash
gunzip -c <archivo>.sql.gz | head -50   # dump válido con CREATE TABLE
```
Expected: SQL legible. (Restore completo se prueba en Fase 1 cuando haya schema real.)

- [ ] **Step 5: Registrar en SOP**

Agregar a `docs/SOP.md` del repo CarnesDeMiCampo: cómo restaurar un backup (2-3 líneas) y dónde viven las credenciales.
