# 02 — Arquitectura, flujo de datos y dependencias

## 1. Estructura completa del proyecto

```text
gestion-de-quintas/
├── server/                     # Backend Express + node:sqlite (TypeScript NodeNext -> build/)
│   ├── index.ts                # Arranque HTTP, apertura DB y admin inicial opcional
│   ├── app.ts                  # Creación de Express, middlewares, 48+ rutas API y static dist/
│   ├── db.ts                   # Carga runtime node:sqlite, ESQUEMA, MIGRACIONES v1-v11, helpers
│   ├── auth.ts                 # scryptSync, sesiones, cookies, parser de cookies
│   ├── setup.ts                # Puesta en marcha inicial (solo cuando count(usuarios) == 0)
│   ├── repo.ts                 # Repositorio monolítico (2.022 líneas: CRM, reservas, cal, config, usuarios)
│   ├── finanzas.ts             # Cobranza y movimientos
│   ├── finanzas-csv.ts         # Export/import CSV de movimientos y gastos
│   ├── depositos.ts            # Depósitos reembolsables y devoluciones
│   ├── gastos.ts               # CRUD/anulación/eliminación de gastos
│   ├── adjuntos.ts             # Validación magic bytes y escritura/lectura en disco local
│   ├── datos.ts                # Export/import CSV consultas, backup/restore JSON (1.114 líneas)
│   ├── reporte.ts              # Lectura de datos y exportación CSV del reporte ejecutivo
│   ├── reportes.ts             # Dashboard financiero y presupuesto mensual
│   ├── entrada.ts              # Normalización de consultas y limpieza oportuna de sesiones
│   ├── auditoria.ts            # Registro de auditoría campo por campo
│   ├── errores.ts              # Clase ErrorApi y helper lanzarErrores
│   └── scripts/                # backup.ts, respaldo-prod.ts, seed.ts, seed-finanzas.ts
├── shared/                     # Lógica pura compartida (sin DB ni red)
│   ├── types.ts, domain.ts, finanzas.ts, dates.ts, format.ts
│   ├── lists.ts, mensajes.ts, ics.ts, reporte.ts, reportes.ts
├── src/                        # SPA React 18 + Vite (hash routing -> dist/)
│   ├── main.tsx, App.tsx, api.ts, navegacion.ts, salida.ts, tema.ts, tipos.ts
│   ├── components/             # Modales (Adjuntos, Cobro, Deposito, Gasto, Perdida, Reserva), FormConsulta, Graficos, ui, Iconos
│   └── pages/                  # Hoy, Consultas, Ficha, Calendario, Cobranza, Gastos, Reporte, Datos, Config, Login
├── tests/                      # 12 archivos Vitest (115 tests declarados)
├── docs/                       # DESPLIEGUE.md, VERSION-1.0.md
├── Dockerfile                  # node:24-slim en 2 etapas, sin directiva USER
├── railway.json                # Hosting piloto Railway con healthcheck /api/health
└── Sistema_Gestion_Quinta_Las_Palmas.xlsx  # Planilla origen de referencia (no usada en runtime)
```

**Ausencias arquitectónicas relevantes:** No existen carpetas de `controllers/`, `services/`, `routes/` por dominio, ni interfaces abstractas de repositorio o storage. Tampoco hay cola de jobs, cache distribuido ni generador de PDF server-side.

---

## 2. Flujo de datos (Frontend → Base de datos)

```mermaid
sequenceDiagram
  participant UI as React SPA (src/pages/*)
  participant API as src/api.ts (fetch /api/*)
  participant MW as Express (server/app.ts)
  participant AUTH as auth.ts + shared/finanzas.ts
  participant MOD as repo.ts / finanzas.ts / gastos.ts / datos.ts
  participant SH as shared/domain.ts / finanzas.ts / reporte.ts
  participant DB as SQLite (node:sqlite síncrono)
  participant FS as Disco local (CRM_ADJUNTOS)

  UI->>API: acción usuario (JSON + cookie crm_sesion)
  API->>MW: HTTP request (same-origin)
  MW->>AUTH: usuarioActual() -> SELECT sesiones JOIN usuarios
  AUTH-->>MW: UsuarioSesion (id, usuario, nombre, rol)
  MW->>MW: exigirCapacidad(cap)
  MW->>MOD: llamada síncrona pasando db + req.usuario + reloj()
  MOD->>SH: validaciones y cálculos puros
  MOD->>DB: db.prepare(...).get/all/run (dentro o fuera de BEGIN IMMEDIATE)
  opt adjuntos / base
    MOD->>FS: fs.readFileSync / writeFileSync / unlinkSync / sendFile
  end
  MOD-->>MW: resultado
  MW-->>API: JSON / CSV / ICS / archivo binario
  API-->>UI: estado actualizado (si 401 -> evento sesion-vencida)
```

**Observación clave:** En el servidor **no hay capa de contexto de tenant/propiedad** ni `AsyncLocalStorage`; `db` se pasa directamente como primer parámetro a todas las funciones.

---

## 3. Inventario completo de endpoints API ([server/app.ts](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts))

| Dominio | Método y ruta | Permiso exigido | Módulo destino |
|---|---|---|---|
| Público / Sistema | `GET /api/health` | Público | `db.ts` (`leerParametros`) |
| Puesta en marcha | `GET /api/setup`, `POST /api/setup` | Público (rate limit IP) | `setup.ts` |
| Auth | `POST /api/auth/login` | Público (rate limit IP) | `auth.ts` + query directa `usuarios` |
| Auth | `POST /api/auth/logout`, `GET /api/auth/me` | Sesión | `auth.ts` |
| Bootstrap | `GET /api/bootstrap` | Sesión (filtra por rol) | `db.ts`, `repo.ts` |
| Hoy / Calendario | `GET /api/hoy`, `GET /api/calendario`, `GET /api/calendario/feed` | `comercial.ver` | `repo.ts` |
| Feed público ICS | `GET /api/calendario/:archivo` | Token en URL (sin sesión) | `repo.ts`, `shared/ics.ts` |
| Consultas | `GET /api/consultas`, `/telefono/:telefono`, `/:id`, `/:id/auditoria`, `/:id/ver` | `comercial.ver` | `repo.ts` |
| Consultas | `POST /api/consultas`, `PATCH /:id`, `POST /:id/respuesta`, `/:id/seguimiento`, `/:id/perdida`, `DELETE /:id` | `comercial.editar` | `repo.ts` |
| Reservas | `POST /api/consultas/:id/reserva`, `POST /api/reservas/:id/cancelar`, `DELETE /api/reservas/:id`, `POST /api/reservas/:id/realizada` | `comercial.editar` | `repo.ts` |
| Papelera | `GET /api/papelera`, `POST /:id/restaurar`, `DELETE /:id` | `comercial.editar` | `repo.ts` |
| Cobranza | `GET /api/finanzas/cobranza`, `/cobranza/:id`, `/movimientos` | `cobros.ver` | `finanzas.ts` |
| Cobranza | `POST /api/reservas/:id/cobros`, `/deposito`, `POST /api/depositos/:id/devolver` | `cobros.registrar` | `finanzas.ts`, `depositos.ts` |
| Cobranza | `POST /api/movimientos/:id/anular` | `cobros.anular` | `finanzas.ts` |
| Cobranza | `DELETE /api/movimientos/:id` | `cobros.eliminar` | `finanzas.ts` |
| Gastos | `GET /api/finanzas/gastos` | `gastos.ver` | `gastos.ts` |
| Gastos | `POST /api/finanzas/gastos` | `gastos.registrar` | `gastos.ts` |
| Gastos | `POST /api/gastos/:id/anular` | `gastos.anular` | `gastos.ts` |
| Gastos | `DELETE /api/gastos/:id` | `gastos.eliminar` | `gastos.ts` |
| CSV Finanzas | `GET /api/finanzas/movimientos.csv`, `/gastos.csv` | `finanzas.ver` | `finanzas-csv.ts` |
| CSV Finanzas | `POST /api/finanzas/gastos/importar` | `datos.restaurar` | `finanzas-csv.ts` |
| Adjuntos | `GET /api/adjuntos`, `POST /api/adjuntos`, `GET /:id`, `DELETE /:id` | `puedeAdjunto()` (según entidad) | `adjuntos.ts` |
| Reportes | `GET /api/reporte`, `/reporte/export.csv`, `/finanzas/dashboard`, `/finanzas/presupuesto-mensual` | `finanzas.ver` | `reporte.ts`, `reportes.ts` |
| Reportes | `PUT /api/finanzas/presupuesto-mensual` | `config.editar` | `reportes.ts` |
| Config | `GET /api/config`, `PUT /config/parametros`, `POST/PATCH/DELETE /config/listas` | `config.editar` | `db.ts`, `repo.ts` |
| Config | `PUT /api/config/mensajes` | `config.mensajes` | `repo.ts` |
| Datos / Backup | `GET /api/datos/consultas.csv`, `/respaldo`, `/base`, `POST /importar`, `/restaurar` | `datos.restaurar` | `datos.ts`, `app.ts` |
| Usuarios | `GET/POST/PATCH/DELETE /api/usuarios` | `usuarios.gestionar` | `repo.ts` |

**Documentos y PDF:** No existe generación de PDF en el backend. La opción "Imprimir / PDF" en [src/pages/Reporte.tsx:363](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/src/pages/Reporte.tsx#L363) ejecuta exclusivamente `window.print()` en el navegador.

**Middleware global ([server/app.ts:141-210](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L141-L210)):**
- `trust proxy` numérico opcional (`TRUST_PROXY`).
- `express.json({ limit: '20mb' })` aplicado globalmente (incluso antes de auth).
- Headers: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Cache-Control: no-store` en `/api`.
- Falta: `Content-Security-Policy`, `Strict-Transport-Security`, `Permissions-Policy`, validación `Origin`/CSRF.

---

## 4. Dependencias directas de SQLite

| Aspecto | Evidencia | Impacto en migración a PostgreSQL |
|---|---|---|
| Driver síncrono `node:sqlite` | [server/db.ts:8-37](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L8-L37) | Obliga a convertir **todas** las firmas de repositorio/app a `async/await`. |
| `BEGIN IMMEDIATE` | [server/db.ts:569](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L569) | No existe en PG; reemplazar por transacciones `BEGIN` + `SELECT ... FOR UPDATE` / `SERIALIZABLE`. |
| `INTEGER PRIMARY KEY AUTOINCREMENT` | `usuarios`, `listas`, `auditoria`, `deposito_devoluciones` | Migrar a `UUID` o `BIGINT GENERATED ALWAYS AS IDENTITY`. |
| `PRAGMA table_info(...)`, `PRAGMA foreign_keys`, `PRAGMA journal_mode` | [server/db.ts:427,462,508,511](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L427) | Sintaxis exclusiva SQLite. |
| `VACUUM INTO` | [server/app.ts:857](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L857) | Reemplazar por backups nativos PG (`pg_dump` / PITR de plataforma). |
| `INSERT OR IGNORE` / `INSERT OR REPLACE` | `db.ts`, `repo.ts` | Migrar a `INSERT ... ON CONFLICT ... DO NOTHING/UPDATE`. |
| `substr(datetime(fecha_hora_ingreso, '-3 hours'), 1, 7)` | [server/repo.ts:939](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L939) | Sintaxis SQLite + offset fijo UTC-3; migrar a `AT TIME ZONE tenant.timezone` con `TIMESTAMPTZ`. |
| `substr(col, 1, 7)` | `repo.ts`, `gastos.ts` | Reemplazar por rangos indexables (`>=` / `<`) sobre columnas `DATE`. |
| Placeholders `?` | Todos los archivos `server/*.ts` | En `pg` se usan `$1, $2, ...` (o query builder/ORM). |
| `lastInsertRowid` | `repo.ts` (`crearUsuario`, `agregarItemLista`) | Usar `RETURNING id` en PostgreSQL. |
| `DatabaseSync` estático en script | [server/scripts/respaldo-prod.ts:17](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/scripts/respaldo-prod.ts#L17) | Script específico de SQLite (dejará de aplicar en PG). |

---

## 5. Acoplamientos a una sola quinta / región

- **Marca hardcodeada:** `P_NOMBRE_QUINTA: 'Quinta Las Palmas'` ([shared/lists.ts:91](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/lists.ts#L91)), `app: 'quinta-las-palmas-crm'` en respaldo JSON ([server/datos.ts:539](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/datos.ts#L539)).
- **URL productiva hardcodeada:** `https://gestion-de-quintas-production.up.railway.app` ([server/scripts/respaldo-prod.ts:21](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/scripts/respaldo-prod.ts#L21)).
- **Zona horaria y región fijas:** `ZONA_HORARIA = 'America/Argentina/Buenos_Aires'` y `OFFSET_MS = 3 * 60 * 60 * 1000` ([shared/dates.ts:7-8](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/dates.ts#L7-L8)); `ZONA` en [shared/ics.ts:11](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/ics.ts#L11); `'-3 hours'` en SQL (`resumenMes`).
- **Moneda y locale fijos:** `es-AR`, `$ `, enteros sin decimales ([shared/format.ts:3-54](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/format.ts#L3-L54)).
- **Identidad en `/api/health` y `/api/setup`:** Devuelven `quinta: leerParametros(db).P_NOMBRE_QUINTA` asumiendo una única quinta global (en multi-tenant `/api/health` no debe revelar nombres de clientes).
- **Calendario único global:** Un único `calendario_token` en `ajustes` y UIDs `@gestion-de-quintas` en `shared/ics.ts`.
- **Backup/Restore global destructivo:** `restaurarRespaldo` hace `DELETE FROM ...` sin `WHERE`, lo cual borraría los datos de **todos** los tenants si se ejecutara en una base compartida.
- **Almacenamiento plano sin prefijo:** Todos los adjuntos se guardan en una sola carpeta `${CRM_ADJUNTOS}/ADI-XXXX.ext`.
- **Limpieza global de sesiones:** Variable `ultimaLimpieza` de módulo en [server/entrada.ts:98](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/entrada.ts#L98).
- **Frontend single-property:** `src/App.tsx`, `src/api.ts`, `src/pages/*` no manejan selector de organización ni de propiedad; rutas hash (`#/hoy`, `#/consultas`, `#/consulta/:id`) carecen de contexto `/org/:orgId/prop/:propId` (o estado activo sincronizado con backend).

---

## 6. Obstáculos para incorporar `organization_id` y `property_id`

1. **Funciones de negocio reciben `db` directamente** sin un objeto `Scope` (`{ organizationId, propertyId, userId, permissions }`).
2. **Carga completa en memoria** (`listarConsultas`, `historialTelefono`, `leerReporte`, `dashboardFinanciero`): sin filtros SQL obligatorios por `organization_id`/`property_id` el riesgo de fuga cruzada y OOM es altísimo.
3. **IDs correlativos como PK global:** `CON-2026-0001`, `RES-2026-0001`, `MOV-00001`, `ADI-0001` colisionarían entre organizaciones/propiedades. Deben migrar a `UUID` interno + `codigo` visible con `UNIQUE (organization_id, property_id, codigo)`.
4. **Regex fija en backups:** `/^ADI-\d{4}\.(png|jpg|pdf)$/` ([server/datos.ts:744](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/datos.ts#L744)) falla al superar 9.999 adjuntos.
5. **Ausencia de entidad `clientes`:** hoy el teléfono se repite como texto libre en `consultas`; impediría compartir clientes de forma consistente dentro de una organización (decisión #3).
6. **Controles de concurrencia fuera de transacción (TOCTOU):** en `confirmarReserva`, `registrarCobro`, `registrarDevolucionDeposito`, `actualizarUsuario`/`eliminarUsuario`.
