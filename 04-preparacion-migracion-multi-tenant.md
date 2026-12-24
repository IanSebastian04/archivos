# 04 — Preparación para migración multi-tenant

## 1. Matriz de cambios técnicos requeridos (Decisiones #1–#14)

| Requisito aprobado | Estado actual | Cambios técnicos requeridos | Complejidad |
|---|---|---|---|
| **Organizaciones** (#1, #2) | Inexistente | Nueva tabla `organizations` (`id UUID`, `name`, `slug UNIQUE`, `timezone`, `currency`, `locale`, `status`, timestamps). | Alta |
| **Propiedades / Quintas** (#2, #4) | Inexistente (1 quinta implícita) | Nueva tabla `properties` (`id UUID`, `organization_id`, `name`, `slug`, `timezone`, `currency`, `status`, `ics_token_hash`, timestamps) con `UNIQUE (organization_id, slug)`. | Alta |
| **Clientes compartidos por organización** (#3) | Inexistente (texto en `consultas`) | Nueva tabla `clientes` (`id UUID`, `organization_id`, `nombre`, `apellido`, `telefono_normalizado`, `email`, etc.) con `UNIQUE (organization_id, telefono_normalizado)`. Migrar referencias desde `consultas`. | Alta |
| **Usuarios globales** (#5) | Parcial (`usuarios` global con `rol` único) | Renombrar/evolucionar a `users` sin `rol` de negocio. Email único global verificado. Flujo de invitación y reset de clave por token hasheado. | Media |
| **Membresías por organización** (#2, #6) | Inexistente | Nueva tabla `organization_memberships` (`id`, `organization_id`, `user_id`, `org_role`, `status`, `UNIQUE (organization_id, user_id)`). | Media |
| **Asignaciones por propiedad** (#5, #6, #7, #8) | Inexistente | Nueva tabla `property_user_assignments` (`organization_id`, `property_id`, `user_id`, `role_id`, `status`) con FK compuesta hacia `properties` y `organization_memberships`. | Alta |
| **Roles y permisos en alcance** (#8) | Roles fijos en código (`shared/finanzas.ts`) | Mantener catálogo de capacidades en código y persistir `role_id` / `role_key` en `property_user_assignments` (y opcionalmente roles custom más adelante). Corregir `cobros.eliminar`/`gastos.eliminar`. | Media |
| **Configuración por organización y propiedad** (#12) | `parametros`, `listas`, `mensajes` globales | Separar `organization_settings` (moneda por defecto, locale, doble control, branding, límites) y `property_settings` (`P_SENA`, plazos, `P_MAX_RES_DIA`, `P_ENLACE_RESENA`, mensajes WhatsApp). `listas` a nivel org con override opcional por propiedad. | Media |
| **Suscripciones por organización** (#9) | Inexistente | Tablas `plans` (global) y `organization_subscriptions` (`organization_id`, `plan_id`, `status`, `current_period_end`, `trial_ends_at`, `external_provider_id`, cuotas de propiedades/usuarios/storage). Enforcement en backend. | Alta |
| **Sin borrado físico financiero** (#10) | Contradicción actual (`DELETE` en movimientos/gastos/reservas/consultas) | Eliminar borrados físicos operativos; usar `estado = 'Anulado'` o asientos reversa inmutables. Dejar solo purga técnica/cumplimiento bajo procedimiento controlado. | Media |
| **Eliminación controlada de `presupuestos`** (#11) | Tabla presente sin uso | Etapa de limpieza controlada: verificar que no haya filas en producción, archivar si hubiera, quitar referencias en `datos.ts`, `repo.ts`, `seed.ts` y eliminar `presupuestos` + `movimientos.id_presupuesto`. | Baja |
| **Internacionalización futura** (#12) | Hardcoded `es-AR`, UTC-3, `$ ` | Guardar `timezone` (IANA), `currency` (ISO 4217), `locale` (BCP 47) por org/propiedad. Almacenar instantes en `TIMESTAMPTZ` y fechas calendario en `DATE`. Reemplazar `OFFSET_MS` fijo y `'-3 hours'`. | Media |
| **Adjuntos en almacenamiento externo** (#13) | Disco local (`fs.*` + Base64) | `StorageAdapter` (S3/R2/GCS), bucket privado, prefijo `orgs/{org_id}/props/{prop_id}/{adjunto_id}.{ext}`, subida multipart o presigned URL, descarga firmada o con `sandbox`. | Media |
| **Hosting independiente de Railway** (#14) | `railway.json` + URL fija en script | Parametrizar URLs y secretos por entorno; usar Postgres gestionado + Object Storage externo + contenedor stateless (`USER node`, graceful shutdown). | Baja |

---

## 2. Evaluación de transición: SQLite síncrono → PostgreSQL asíncrono

| Dimensión | SQLite actual | PostgreSQL objetivo | Esfuerzo / Impacto |
|---|---|---|---|
| Modelo de ejecución | Síncrono (`DatabaseSync`) | Asíncrono (`pg` Pool / driver async) | **Muy alto:** cambia firmas de casi todo `server/*.ts` y tests. |
| Concurrencia y locking | 1 escritor global (`BEGIN IMMEDIATE`), sin `busy_timeout` | MVCC multi-escritor + `SELECT ... FOR UPDATE` / `EXCLUDE` | **Alto:** exige corregir todos los TOCTOU (`INT-01`). |
| Claves primarias | Strings correlativos (`CON-2026-0001`) y `AUTOINCREMENT` | `UUID` interno (`gen_random_uuid()`) + `codigo` visible único por `(org, prop)` | **Alto:** afecta API, backups, adjuntos, frontend y tests. |
| Tipos de datos | `TEXT` para fechas/timestamps, `INTEGER` para booleanos | `TIMESTAMPTZ`, `DATE`, `TIME`, `BOOLEAN`, `BIGINT` (o `NUMERIC(14,2)` si habrá monedas con centavos) | **Medio-Alto.** |
| Consultas y agregaciones | Filtrado en memoria JS en `repo.ts` y `reporte.ts` | Filtrado, paginación y agregaciones en SQL indexado | **Medio-Alto:** indispensable para escalar. |
| Migraciones | `MIGRACIONES` dentro de `abrirDb()` al arrancar | CLI/job de migración separado del arranque web con advisory lock | **Medio.** |
| Dependencia `respaldo-prod.ts` | Descarga `.db` completo por HTTP | **Se reemplaza** por backups nativos PG (PITR + `pg_dump`) y export lógico por organización. | **Bajo.** |

**¿Qué se puede conservar intacto o casi intacto?**
- Lógica pura de negocio en `shared/domain.ts`, `shared/finanzas.ts` (corrigiendo permisos de borrado), `shared/reporte.ts`, `shared/reportes.ts`, `shared/mensajes.ts`, `shared/ics.ts` (reduciendo PII y parametrizando timezone/moneda).
- Estructura y componentes visuales React en `src/` (adaptando rutas, selector org/propiedad y quitando botones de hard-delete financiero).
- Casos de prueba de reglas de negocio (`tests/domain.test.ts`, parte de `finanzas.test.ts` y `reporte.test.ts`).

---

## 3. Evaluación de patrones y controles técnicos necesarios

### 3.1 Repository Pattern — **Indispensable**
Hoy `repo.ts`, `finanzas.ts`, `gastos.ts`, `depositos.ts`, `datos.ts`, `reporte.ts` y `app.ts` ejecutan SQL directo sobre `db`. Separar interfaces (`ConsultaRepository`, `ReservaRepository`, `MovimientoRepository`, etc.) que exijan un `TenantScope` obligatorio en cada método:
- Elimina el acoplamiento a SQLite/PostgreSQL.
- Impide olvidar el filtro `organization_id` / `property_id` en un endpoint.
- Facilita testing unitario e integración.

### 3.2 Unit of Work y Transacciones — **Indispensable**
Reemplazar `enTransaccion(db, fn)` síncrono por `withTransaction(scope, async (uow) => ...)`:
- En PostgreSQL, ejecuta `BEGIN`, configura contexto RLS (`SET LOCAL app.current_org_id`, `app.current_property_ids`), pasa repositorios enlazados a la **misma conexión**, y ejecuta `COMMIT`/`ROLLBACK`.
- Permite corregir los TOCTOU (`confirmarReserva`, `registrarCobro`, `registrarDevolucionDeposito`, cambios de membresías/último propietario).
- Evita mezclar side-effects externos (ej. escritura en S3) dentro de transacciones largas de DB.

### 3.3 `StorageAdapter` para archivos — **Indispensable**
Interfaz mínima desacoplada:
- `putObject({ key, contentType, streamOrBuffer, size })`
- `getSignedDownloadUrl({ key, filename, contentType, expiresInSeconds })` (o `getObjectStream`)
- `deleteObject({ key })`
- Implementación `S3StorageAdapter` (compatible con AWS S3, Cloudflare R2, Backblaze B2, MinIO local) y `LocalDiskStorageAdapter` solo para dev/test.
- **Claves aisladas:** `orgs/{org_id}/props/{prop_id}/adjuntos/{adjunto_uuid}.{ext}` (evita colisión y quita el bug `ADI-\d{4}`).

### 3.4 Restricciones compuestas y Claves foráneas — **Indispensable**
- En tablas de negocio, definir `UNIQUE (organization_id, property_id, id)` para habilitar FKs compuestas desde tablas hijas:
  - `reservas(organization_id, property_id, consulta_id)` → `consultas`
  - `movimientos(organization_id, property_id, reserva_id)` → `reservas`
  - `depositos(organization_id, property_id, reserva_id)` → `reservas`
  - `deposito_devoluciones(organization_id, property_id, deposito_id)` → `depositos`
  - `property_user_assignments(organization_id, property_id)` → `properties`
  - `property_user_assignments(organization_id, user_id)` → `organization_memberships`
- Agregar `CHECK` constraints (`monto > 0`, `precio_base > 0`, `estado IN (...)`, `saldo >= 0` donde aplique).
- Agregar `EXCLUDE` o lock + índice parcial para `max_reservas_por_dia` (cuando es `1`: `UNIQUE (property_id, fecha_alquiler) WHERE estado_reserva <> 'Cancelada'`).

### 3.5 PostgreSQL Row-Level Security (RLS) — **Altamente recomendado (segunda barrera)**
- Usar rol de aplicación **sin `BYPASSRLS`** y no superusuario.
- Activar `ENABLE ROW LEVEL SECURITY` y `FORCE ROW LEVEL SECURITY` en todas las tablas con `organization_id` / `property_id`.
- Las políticas validan `organization_id = current_setting('app.current_org_id')::uuid` y, en tablas operativas, `property_id = ANY(string_to_array(current_setting('app.allowed_property_ids'), ',')::uuid[])`.
- **Importante:** RLS complementa, no reemplaza, las validaciones explícitas en la capa de aplicación y las pruebas automatizadas.

### 3.6 Migraciones versionadas — **Indispensable**
- Desacoplar migraciones del arranque de Express.
- Adoptar herramienta estándar con soporte PostgreSQL (ej. Kysely migrations, Drizzle Kit o `node-pg-migrate`).
- Separar migraciones *expand* (aditivas) y *contract* (eliminación como `presupuestos` o `sena_recibida_verificada`) para despliegues sin downtime.

### 3.7 Backups recuperables — **Indispensable**
- **Infraestructura (plataforma):** backups automáticos diarios + PITR en PostgreSQL gestionado + versionado en bucket S3/R2.
- **Lógico por organización (export para cliente):** endpoint asíncrono/job que exporte **solo** los datos de esa `organization_id` (con opción de incluir adjuntos empaquetados), **sin** usuarios globales ni sesiones, y **sin** permitir restauraciones destructivas globales.
- **Simulacros periódicos:** verificar restauración real + checks de integridad referencial.

### 3.8 Pruebas de aislamiento multi-tenant — **Bloqueante para lanzamiento**
Suite automatizada obligatoria que cree al menos 2 organizaciones (Org A con Prop A1, Prop A2; Org B con Prop B1) y usuarios con distintos roles/asignaciones, verificando:
- Usuario de Org A recibe `404`/`403` al intentar leer/editar/borrar/adjuntar cualquier ID de Org B (en **todos** los endpoints).
- Empleado asignado solo a Prop A1 **no** ve consultas, reservas, cobros, gastos, reportes ni adjuntos de Prop A2.
- Propietario con asignaciones explícitas en A1 y A2 sí accede a ambas, pero no a B1.
- Un cliente compartido en Org A se visualiza en A1 y A2, pero el historial mostrado al empleado de A1 no filtra reservas de A2.
- Consultas SQL directas bajo RLS sin `app.current_org_id` devuelven 0 filas.
- Pruebas de concurrencia reales en PostgreSQL (doble reserva simultánea, sobrecobro simultáneo, sobre-devolución de depósito).
