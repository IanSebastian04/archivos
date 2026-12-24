# 03 — Identidad, autorización y seguridad

## 1. Estado actual de identidad, sesiones y contraseñas

| Componente | Implementación actual | Archivo y líneas | Evaluación |
|---|---|---|---|
| Hashing de contraseñas | `scryptSync` + salt 16 bytes + `timingSafeEqual`. Formato `scrypt$salt$hash` sin parámetros versionados (`N/r/p`). | [server/auth.ts:8-21](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/auth.ts#L8-L21) | Aceptable en 1 nodo; pasar a `scrypt` async (o Argon2id) con parámetros explícitos. |
| Política de contraseñas | Mínimo 8 caracteres en `crearUsuario`/`actualizarUsuario`. **No validada** en `asegurarAdminInicial`. Literal `'quinta2026'` muerto en `index.ts`. | [server/repo.ts:1753,1836,1915](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1753), [server/index.ts:13](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/index.ts#L13) | Insuficiente para SaaS comercial (falta reset/invitación/bloqueo). |
| Tokens de sesión | `randomBytes(32).toString('hex')` guardados **en texto plano** en `sesiones.token`. | [server/auth.ts:23-37](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/auth.ts#L23-L37) | **Riesgo crítico** ante filtración de DB o backups `.db`. |
| Duración y revocación | 7 días (`DURACION_MS`). Logout borra fila en `sesiones`. Desactivar usuario (`activo=0`) o cambiar `rol` surte efecto inmediato (re-lectura en cada request). **Cambiar contraseña NO revoca sesiones existentes.** | [server/auth.ts:6,39-54](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/auth.ts#L6), [server/repo.ts:1834-1855](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1834-L1855) | **Riesgo alto** tras compromiso de credenciales. |
| Cookies | `crm_sesion`, `Path=/`, `HttpOnly`, `SameSite=Lax`, `Secure` si `esHttps(req)`. `cookieBorrar()` omite `Secure`. `parsearCookies` usa `decodeURIComponent` sin `try/catch`. | [server/auth.ts:60-87](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/auth.ts#L60-L87) | Cookie malformada provoca 500 (`URIError`). |
| Rate limiting | `Map` en memoria por IP (`<= 20` cada 10 min) solo en `/api/setup` y `/api/auth/login`. **Nunca purga entradas expiradas**. | [server/app.ts:118-128,224-243](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L118-L128) | Fuga de memoria bajo ataque + inútil en multi-instancia + sin límite por usuario ni en `.ics`. |
| CSRF / Cabeceras | Solo `SameSite=Lax`. Faltan `CSP`, `HSTS`, `Permissions-Policy` y verificación `Origin`/`Referer`. | [server/app.ts:146-151](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L146-L151) | Defensa en profundidad incompleta para SaaS. |

---

## 2. Dónde se comprueba hoy la identidad y los permisos

### Backend (`server/app.ts`)
1. **Guardia global `/api` ([líneas 198-210](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L198-L210)):** Exime `/health`, `/setup`, `/auth/login` y `/calendario/*.ics`. El resto llama `exigirSesion`.
2. **`usuarioActual(req)` ([líneas 153-164](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L153-L164)):** Lee cookie `crm_sesion` → `usuarioDeSesion(db, token, reloj())` → `normalizarRol(sesion.rol)`.
3. **`exigirCapacidad(cap)` ([líneas 176-184](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L176-L184)):** Evalúa `puede(req.usuario.rol, cap)` contra `CAPACIDADES_POR_ROL` en [shared/finanzas.ts:66-96](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/finanzas.ts#L66-L96).
4. **`puedeAdjunto(usuario, entidad, accion)` ([líneas 187-196](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L187-L196)):** Verifica `cobros.ver`/`cobros.registrar` para `movimiento` y `gastos.ver`/`gastos.registrar` para `gasto`.
5. **Filtrado de payload en `/api/bootstrap` ([líneas 290-339](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L290-L339)):** Recorta listas, mensajes, parámetros y resumen según capacidades.
6. **Validaciones dentro de negocio:**
   - Doble control (`P_DOBLE_CONTROL === 1`) en `anularMovimiento` ([finanzas.ts:339](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/finanzas.ts#L339)) y `anularGasto` ([gastos.ts:195](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/gastos.ts#L195)).
   - **Ausencia de doble control** en `eliminarMovimiento` y `eliminarGasto`.
   - Protección de auto-desactivación / auto-borrado y "último administrador activo" en [repo.ts:1814-1833,1873-1891](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1814-L1833).
   - Validación de `calendario_token` con `timingSafeEqual` ([repo.ts:1063-1067](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1063-L1067)).

### Frontend (`src/`)
Usa `puede(usuario.rol, ...)` únicamente para visibilidad/UX en `App.tsx`, `Hoy.tsx`, `Consultas.tsx`, `Ficha.tsx`, `Cobranza.tsx`, `Gastos.tsx`, `Reporte.tsx`, `Datos.tsx`, `Config.tsx` y `AdjuntosModal.tsx`. El servidor es la autoridad real.

---

## 3. Riesgos de autorización, IDOR, acceso cruzado y exposición

| Riesgo | Evidencia concreta | Impacto en modelo actual y multi-tenant |
|---|---|---|
| **Bypass de doble control y borrado físico financiero** | `crm_cobros` posee `cobros.eliminar` sin `cobros.anular` ([shared/finanzas.ts:86-93](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/finanzas.ts#L86-L93)). `eliminarMovimiento` y `eliminarGasto` no chequean `P_DOBLE_CONTROL`. | Un operador puede destruir asientos financieros para eludir anulación auditada y doble control. Contradice la decisión #10. |
| **IDOR sistemático al introducir multi-tenancy** | Todas las rutas por `:id` (`/consultas/:id`, `/reservas/:id`, `/movimientos/:id`, `/gastos/:id`, `/depositos/:id`, `/adjuntos/:id`, `/papelera/:id`, `/usuarios/:id`, `/config/listas/:id`) consultan solo por PK sin filtro de organización ni propiedad. | En una base compartida, cualquier usuario autenticado podría leer, modificar o eliminar recursos de **otra organización o propiedad** cambiando el ID en la URL. |
| **Manipulación de IDs cruzados en creación/adjuntos** | `POST /api/adjuntos` recibe `entidad` + `id_entidad` del body; `POST /api/reservas/:id/cobros` recibe `id_reserva` del path; `PATCH /api/config/listas/:id` recibe `id` numérico secuencial. | Sin validación de pertenencia (`resource.organization_id === ctx.orgId && resource.property_id === ctx.propId`), permite adjuntar archivos o cargar cobros sobre registros ajenos. |
| **Exposición PII/financiera en feed público ICS** | [shared/ics.ts:111-162](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/shared/ics.ts#L111-L162) incluye teléfono, precio, seña y saldo. [server/app.ts:376](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L376) envía `Cache-Control: public, max-age=60`. No existe rotación de token. | Fuga de datos personales y financieros si el enlace se filtra. Riesgo agravado si el token no se aísla por propiedad. |
| **Descarga de base completa con sesiones activas** | `GET /api/datos/base` ([server/app.ts:848-868](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/app.ts#L848-L868)) descarga todo el `.db` (usuarios, hashes, sesiones activas). | En multi-tenant sería una fuga masiva entre todos los clientes. **Debe eliminarse de la API de tenant** y quedar solo como backup de infraestructura. |
| **Importación/restauración sin scope** | `POST /api/datos/restaurar` borra tablas globales sin `WHERE`. `POST /api/datos/importar` no valida `property_id`. | Un tenant podría borrar a todos los demás tenants. |
| **Trazabilidad defectuosa en `crearUsuario`** | [server/repo.ts:1772-1779](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1772-L1779) guarda el nombre del usuario *creado* en vez del administrador ejecutor y omite `idUsuario`. | Imposible auditar quién otorgó acceso. |
| **Contradicción de `adjuntos` al borrar** | `DELETE /api/adjuntos/:id` exige permiso `'crear'` (`cobros.registrar` / `gastos.registrar`) en lugar de una capacidad específica de borrado o permiso de administrador. | Un usuario que puede subir un comprobante también puede borrar comprobantes ajenos de su área. |
| **Sesiones zombis de backup** | [server/scripts/respaldo-prod.ts](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/scripts/respaldo-prod.ts) no ejecuta `/api/auth/logout`. | Acumulación de sesiones Admin activas por 7 días. |

---

## 4. Diseño objetivo de identidad y autorización multi-tenant

Alineado estrictamente con las decisiones de negocio #2 a #8:

```mermaid
flowchart TD
  U["users (global: id UUID, email UNIQUE, password_hash, active)"]
  S["sessions (token_hash PK, user_id FK, expires_at)"]
  O["organizations (id UUID, name, slug, timezone, currency, locale, status)"]
  M["organization_memberships (user_id, organization_id, org_role, status)"]
  P["properties (id UUID, organization_id, name, timezone, status)"]
  A["property_user_assignments (organization_id, property_id, user_id, role_id, status)"]
  R["roles / role_permissions (alcance: org o property)"]
  U --> S
  U --> M
  M --> O
  O --> P
  U --> A
  P --> A
  A --> R
```

### Reglas de diseño seguras

1. **Usuarios globales (`users`):** Identidad única por email verificado (normalizado en minúsculas). Sin columna `rol` global de negocio (separar `is_platform_admin` solo para soporte interno SaaS con auditoría estricta).
2. **Membresías por organización (`organization_memberships`):** Definen si el usuario pertenece a la organización y su rol de nivel organización (ej. `org_owner`, `org_admin`, `org_member`). **Nunca** otorgan acceso operativo implícito si no existe asignación — ver regla 4.
3. **Asignaciones explícitas por propiedad (`property_user_assignments`):**
   - **Propietario (decisión #6):** Puede administrar todas sus propiedades mediante **filas explícitas** en `property_user_assignments` (al crear una nueva propiedad en su organización, el servicio crea automáticamente su asignación de propietario dentro de la misma transacción).
   - **Empleado (decisión #7):** Solo accede a las propiedades donde tenga una asignación activa (`status = 'active'`).
   - **Roles y permisos (decisión #8):** Se evalúan **siempre** sobre el par `(organization_id, property_id)` resuelto para el request. Un usuario puede ser `crm_cobros` en Quinta A y `compras` en Quinta B (o no tener acceso a Quinta B).
4. **Resolución de contexto por request (fail-closed):**
   - El cliente envía el alcance deseado (ej. rutas `/api/orgs/:orgId/properties/:propertyId/...` o headers/parámetros validados).
   - El middleware verifica: (a) sesión válida por `SHA-256(cookie)`, (b) membresía activa en `:orgId`, (c) asignación activa en `:propertyId` (y que `property.organization_id === :orgId`), (d) capacidad requerida dentro de ese rol.
   - Si falla cualquier verificación → `403` o `404` (preferir `404` para recursos de otro tenant para evitar enumeración de IDs).
5. **Clientes compartidos por organización (decisión #3):** Endpoints de `clientes` verifican membresía en `:orgId` (y opcionalmente permiso `clientes.ver`/`clientes.editar`), **pero** al ver historial de consultas/reservas de un cliente, se filtran estrictamente a las propiedades asignadas al usuario.
6. **Segregación de funciones y operaciones financieras (decisión #10):**
   - Eliminar endpoints de hard-delete sobre `movimientos`, `gastos`, `depositos` y `reservas` en operación normal.
   - Reemplazar por anulación/reversa auditada con motivo obligatorio y `double_control` configurable por organización/propiedad.
7. **Defensa en profundidad en PostgreSQL:**
   - Activar **RLS** en tablas con `organization_id` y `property_id` usando variables de sesión transaccionales (`SET LOCAL app.current_org_id = ...`, `SET LOCAL app.allowed_property_ids = ...`).
   - Usar **FKs compuestas** `(organization_id, property_id, recurso_id)` para que ni un bug de aplicación pueda cruzar registros entre tenants.
