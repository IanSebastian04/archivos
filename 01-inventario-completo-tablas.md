# 01 — Inventario completo de tablas y esquema SQLite

> [!IMPORTANT]
> **Fuente verificada:** [server/db.ts](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts) (esquema base `ESQUEMA` + `MIGRACIONES` v1–v11 + `ALTER TABLE` previos en `migrar()`).
> **Nota de verificación:** No existe ningún archivo `.db` local en el repositorio ni en `data/`. Por lo tanto, este inventario refleja exactamente el DDL declarado en código y **no** pudo contrastarse contra la instancia productiva en Railway (ver [06-pendientes-de-verificacion.md](file:///C:/Users/PC%20Ryzen/.gemini/antigravity/brain/debb1e44-4265-4cbc-8f5b-70cdf29ceab4/auditoria-etapa-2/06-pendientes-de-verificacion.md)).

## 1. Resumen cuantitativo del esquema declarado

| Métrica | Cantidad | Detalle |
|---|---|---|
| Tablas totales | **19** | 10 en `ESQUEMA` + 9 creadas en `MIGRACIONES` |
| Tablas activas en código | **18** | Todas excepto `presupuestos` |
| Tablas obsoletas / sin uso | **1** | `presupuestos` (solo backup/restore/cascade `DELETE`) |
| Claves foráneas formales (`REFERENCES`) | **8** | Ver sección 3 |
| Restricciones `UNIQUE` (no PK) | **4** | `usuarios.usuario`, `listas(grupo, valor)`, `reservas.id_consulta`, `depositos.id_reserva` |
| Restricciones `CHECK` | **0** | Ninguna restricción `CHECK` en todo el esquema |
| Índices explícitos (`CREATE INDEX`) | **17** | Ver sección 4 |
| Migraciones versionadas | **11** | Versiones `1` a `11` en `MIGRACIONES` (+ 2 columnas legacy en `migrar()`) |

**Configuración de conexión (`abrirDb`, [server/db.ts:502-518](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L502-L518)):**
- `PRAGMA foreign_keys = ON;`
- `PRAGMA journal_mode = WAL;` (si `ruta !== ':memory:'`)
- **Ausente:** `PRAGMA busy_timeout`.

---

## 2. Inventario detallado por tabla

### 2.1 `usuarios` — `ESQUEMA` ([db.ts:40-48](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L40-L48))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id` | `INTEGER` | NO | AUTOINCREMENT | `PRIMARY KEY` |
| `usuario` | `TEXT` | NO | — | `UNIQUE` |
| `nombre` | `TEXT` | NO | — | — |
| `password_hash` | `TEXT` | NO | — | — |
| `rol` | `TEXT` | NO | `'crm_cobros'` | — (sin `CHECK`) |
| `activo` | `INTEGER` | NO | `1` | — |
| `creado_en` | `TEXT` | NO | — | — |

- **Backup JSON:** No incluida (intencional). **Backup `.db`:** Sí.
- **Alcance futuro:** **Global de plataforma / Autenticación**.
- **Claves multi-tenant:** **Ninguno** en `usuarios` (la columna `rol` actual debe moverse a membresías/asignaciones).

### 2.2 `sesiones` — `ESQUEMA` ([db.ts:50-55](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L50-L55))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `token` | `TEXT` | NO | — | `PRIMARY KEY` |
| `id_usuario` | `INTEGER` | NO | — | `REFERENCES usuarios(id)` (sin `ON DELETE`) |
| `creado_en` | `TEXT` | NO | — | — |
| `expira_en` | `TEXT` | NO | — | — |

- **Backup JSON:** No incluida. **Backup `.db`:** Sí (expone tokens planos).
- **Alcance futuro:** **Autenticación / Global de plataforma**.
- **Claves multi-tenant:** **Ninguno** (opcionalmente `active_organization_id` / `active_property_id` solo como contexto de UI no autoritativo, siempre re-validado contra membresías/asignaciones).

### 2.3 `parametros` — `ESQUEMA` ([db.ts:57-61](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L57-L61))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `clave` | `TEXT` | NO | — | `PRIMARY KEY` |
| `valor` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |

- **Backup JSON:** Sí. **Restore JSON:** Sí (borra y reinserta; luego `migrar()` completa faltantes).
- **Alcance futuro:** **Configuración** (dividir: marca/moneda/locale/doble control a nivel organización; `P_SENA`, `P_HS_RESPUESTA`, `P_DIAS_*`, `P_MAX_SEG`, `P_HS_BLOQUEO`, `P_MAX_RES_DIA`, `P_NOMBRE_QUINTA`, `P_ENLACE_RESENA` a nivel propiedad).
- **Claves multi-tenant:** **`organization_id`** y **`property_id` nullable** (o tablas separadas `organization_settings` y `property_settings`).

### 2.4 `listas` — `ESQUEMA` ([db.ts:63-70](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L63-L70))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id` | `INTEGER` | NO | AUTOINCREMENT | `PRIMARY KEY` |
| `grupo` | `TEXT` | NO | — | `UNIQUE (grupo, valor)` |
| `valor` | `TEXT` | NO | — | `UNIQUE (grupo, valor)` |
| `orden` | `INTEGER` | NO | `0` | — |
| `activo` | `INTEGER` | NO | `1` | — |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Configuración / Organización** (catálogos base compartibles por organización, con opción de override por propiedad para `tipo_alquiler` si se requiere).
- **Claves multi-tenant:** **`organization_id`** (y opcional `property_id` nullable según necesidad de negocio). `UNIQUE` debe incluir `organization_id`.

### 2.5 `mensajes` — `ESQUEMA` ([db.ts:72-76](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L72-L76))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `clave` | `TEXT` | NO | — | `PRIMARY KEY` |
| `texto` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Configuración / Propiedad** (plantillas de WhatsApp personalizables por quinta, con fallback opcional de organización).
- **Claves multi-tenant:** **`organization_id` + `property_id` nullable** (PK compuesta).

### 2.6 `consultas` — `ESQUEMA` ([db.ts:78-108](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L78-L108))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_consulta` | `TEXT` | NO | — | `PRIMARY KEY` |
| `fecha_hora_ingreso` | `TEXT` | NO | — | — |
| `nombre` | `TEXT` | NO | — | — |
| `apellido` | `TEXT` | SÍ | `NULL` | — |
| `telefono` | `TEXT` | NO | — | — (hoy actúa como clave implícita de cliente) |
| `medio_contacto` | `TEXT` | NO | — | — |
| `canal_origen` | `TEXT` | NO | — | — |
| `detalle_origen` | `TEXT` | SÍ | `NULL` | — |
| `fecha_solicitada` | `TEXT` | SÍ | `NULL` | — |
| `tipo_alquiler` | `TEXT` | SÍ | `NULL` | — |
| `hora_inicio` | `TEXT` | SÍ | `NULL` | — |
| `hora_fin` | `TEXT` | SÍ | `NULL` | — |
| `personas_estimadas` | `INTEGER` | SÍ | `NULL` | — |
| `motivo_evento` | `TEXT` | SÍ | `NULL` | — |
| `disponibilidad` | `TEXT` | SÍ | `NULL` | — |
| `fecha_alternativa` | `TEXT` | SÍ | `NULL` | — |
| `estado_comercial` | `TEXT` | NO | `'Nueva'` | — |
| `fecha_hora_primera_respuesta` | `TEXT` | SÍ | `NULL` | — |
| `fecha_presupuesto` | `TEXT` | SÍ | `NULL` | — |
| `monto_presupuestado` | `INTEGER` | SÍ | `NULL` | — |
| `fecha_ultimo_seguimiento` | `TEXT` | SÍ | `NULL` | — |
| `cant_seguimientos` | `INTEGER` | NO | `0` | — |
| `vence_bloqueo` | `TEXT` | SÍ | `NULL` | — |
| `motivo_perdida` | `TEXT` | SÍ | `NULL` | — |
| `fecha_cierre_comercial` | `TEXT` | SÍ | `NULL` | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Comercial / Propiedad**. *Además, los datos de cliente (`nombre`, `apellido`, `telefono`) deberán extraerse a una tabla nueva `clientes` con alcance de **Organización** (decisión #3: clientes compartidos dentro de cada organización), referenciada mediante `client_id`.*
- **Claves multi-tenant:** **`organization_id` + `property_id`** (ambas `NOT NULL`).

### 2.7 `reservas` — `ESQUEMA` ([db.ts:113-128](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L113-L128)) + `ALTER` legacy ([db.ts:464-472](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L464-L472))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_reserva` | `TEXT` | NO | — | `PRIMARY KEY` |
| `id_consulta` | `TEXT` | NO | — | `UNIQUE`, `REFERENCES consultas(id_consulta)` |
| `fecha_confirmacion` | `TEXT` | NO | — | — |
| `fecha_alquiler` | `TEXT` | NO | — | — |
| `tipo` | `TEXT` | SÍ | `NULL` | — |
| `hora_inicio` | `TEXT` | SÍ | `NULL` | — |
| `hora_fin` | `TEXT` | SÍ | `NULL` | — |
| `personas` | `INTEGER` | SÍ | `NULL` | — |
| `precio_base` | `INTEGER` | NO | — | — |
| `sena_requerida` | `INTEGER` | NO | — | — |
| `sena_recibida_verificada` | `INTEGER` | NO | `0` | Columna legacy desnormalizada (no se actualiza tras el alta) |
| `estado_reserva` | `TEXT` | NO | `'Confirmada'` | — |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `fecha_cancelacion` | `TEXT` | SÍ | `NULL` | Agregada por `ALTER TABLE` en `migrar()` |
| `motivo_cancelacion` | `TEXT` | SÍ | `NULL` | Agregada por `ALTER TABLE` en `migrar()` |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Comercial / Propiedad**.
- **Claves multi-tenant:** **`organization_id` + `property_id`** (ambas `NOT NULL`), con FK compuesta `(organization_id, property_id, id_consulta)` hacia `consultas`.

### 2.8 `contadores` — `ESQUEMA` ([db.ts:131-134](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L131-L134))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `clave` | `TEXT` | NO | — | `PRIMARY KEY` |
| `valor` | `INTEGER` | NO | — | — |

- **Backup JSON:** No (se recalcula en `recalcularContadores`). **Restore JSON:** Se borra y recalcula.
- **Alcance futuro:** **Comercial / Organización o Propiedad** (para generar códigos legibles `CON-AAAA-NNNN`, `RES-AAAA-NNNN`, etc., sin colisión entre tenants ni dentro de una propiedad; PK interna debe migrar a UUID).
- **Claves multi-tenant:** **`organization_id` + `property_id` nullable** (o secuencia por tenant).

### 2.9 `auditoria` — `ESQUEMA` ([db.ts:136-147](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L136-L147))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id` | `INTEGER` | NO | AUTOINCREMENT | `PRIMARY KEY` |
| `entidad` | `TEXT` | NO | — | — |
| `id_entidad` | `TEXT` | NO | — | — |
| `accion` | `TEXT` | NO | — | — |
| `campo` | `TEXT` | SÍ | `NULL` | — |
| `valor_anterior` | `TEXT` | SÍ | `NULL` | — |
| `valor_nuevo` | `TEXT` | SÍ | `NULL` | — |
| `id_usuario` | `INTEGER` | SÍ | `NULL` | Sin FK formal |
| `usuario` | `TEXT` | SÍ | `NULL` | — |
| `creado_en` | `TEXT` | NO | — | — |

- **Backup JSON:** Sí. **Restore JSON:** Sí (borra y reinserta).
- **Alcance futuro:** **Auditoría** (con alcance flexible: plataforma, organización o propiedad según `entidad`).
- **Claves multi-tenant:** **`organization_id` nullable + `property_id` nullable** (nullable solo para eventos globales de plataforma como auth/admin SaaS; `NOT NULL` para eventos de tenant).

### 2.10 `migraciones` — `ESQUEMA` ([db.ts:150-154](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L150-L154))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `version` | `INTEGER` | NO | — | `PRIMARY KEY` |
| `nombre` | `TEXT` | NO | — | — |
| `aplicada_en` | `TEXT` | NO | — | — |

- **Backup JSON:** No. **Backup `.db`:** Sí.
- **Alcance futuro:** **Global de plataforma** (control técnico de esquema).
- **Claves multi-tenant:** **Ninguno**.

### 2.11 `movimientos` — Migración v1 ([db.ts:167-185](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L167-L185)) + v11 (drop condicional)
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_movimiento` | `TEXT` | NO | — | `PRIMARY KEY` |
| `fecha` | `TEXT` | NO | — | — |
| `tipo` | `TEXT` | NO | `'Cobro'` | — |
| `concepto` | `TEXT` | NO | — | — |
| `medio_pago` | `TEXT` | NO | — | — |
| `monto` | `INTEGER` | NO | — | — |
| `id_reserva` | `TEXT` | SÍ | `NULL` | `REFERENCES reservas(id_reserva)` |
| `id_consulta` | `TEXT` | SÍ | `NULL` | `REFERENCES consultas(id_consulta)` |
| `id_presupuesto` | `TEXT` | SÍ | `NULL` | Sin FK formal (referencia legacy a `presupuestos`) |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `estado` | `TEXT` | NO | `'Registrado'` | — |
| `motivo_anulacion` | `TEXT` | SÍ | `NULL` | — |
| `anulado_en` | `TEXT` | SÍ | `NULL` | — |
| `id_usuario_anulacion` | `INTEGER` | SÍ | `NULL` | Sin FK formal |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Nota v11:** Elimina `conciliado_en` e `id_usuario_conciliacion` si existían en bases previas.
- **Backup JSON:** Sí. **Restore JSON:** Sí (compatibilidad hacia atrás si falta la sección).
- **Alcance futuro:** **Comercial (Financiero) / Propiedad**.
- **Claves multi-tenant:** **`organization_id` + `property_id`** (`NOT NULL`), con FKs compuestas hacia `reservas`/`consultas`.

### 2.12 `presupuestos` — Migración v4 ([db.ts:253-267](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L253-L267))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_presupuesto` | `TEXT` | NO | — | `PRIMARY KEY` |
| `id_consulta` | `TEXT` | NO | — | `REFERENCES consultas(id_consulta)` |
| `fecha` | `TEXT` | NO | — | — |
| `valido_hasta` | `TEXT` | SÍ | `NULL` | — |
| `monto` | `INTEGER` | NO | — | — |
| `estado` | `TEXT` | NO | `'Borrador'` | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `motivo_anulacion` | `TEXT` | SÍ | `NULL` | — |
| `anulado_en` | `TEXT` | SÍ | `NULL` | — |
| `id_usuario_anulacion` | `INTEGER` | SÍ | `NULL` | Sin FK formal |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Uso real verificado en código:** **Ninguno** (sin endpoints, sin UI, sin `INSERT`/`SELECT` de negocio). Solo referenciada en `datos.ts` (backup/restore/recalcularContadores), `repo.ts` (`DELETE` al eliminar consulta) y `seed.ts --forzar`.
- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Candidata a eliminación** (decisión de negocio aprobada #11: eliminación controlada en etapa posterior, junto con `movimientos.id_presupuesto`).
- **Claves multi-tenant:** **No agregar** si se elimina antes de migrar a PostgreSQL (solo migrar si existieran datos históricos reales que preservar en archivo frío).

### 2.13 `gastos` — Migración v4 ([db.ts:272-288](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L272-L288)) + v10 (`canal_asociado`) + v11 (drop condicional)
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_gasto` | `TEXT` | NO | — | `PRIMARY KEY` |
| `fecha` | `TEXT` | NO | — | — |
| `categoria` | `TEXT` | NO | — | — |
| `concepto` | `TEXT` | NO | — | — |
| `proveedor` | `TEXT` | SÍ | `NULL` | — |
| `medio_pago` | `TEXT` | NO | — | — |
| `monto` | `INTEGER` | NO | — | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `estado` | `TEXT` | NO | `'Registrado'` | — |
| `motivo_anulacion` | `TEXT` | SÍ | `NULL` | — |
| `anulado_en` | `TEXT` | SÍ | `NULL` | — |
| `id_usuario_anulacion` | `INTEGER` | SÍ | `NULL` | Sin FK formal |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |
| `canal_asociado` | `TEXT` | SÍ | `NULL` | Agregada en migración v10 |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Comercial (Financiero) / Propiedad** (eventualmente `property_id` nullable solo si se habilitan gastos corporativos compartidos entre varias quintas — pendiente de definición).
- **Claves multi-tenant:** **`organization_id` + `property_id`**.

### 2.14 `presupuestos_mensuales` — Migración v5 ([db.ts:300-307](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L300-L307))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `mes` | `TEXT` | NO | — | `PRIMARY KEY` (`YYYY-MM`) |
| `monto` | `INTEGER` | NO | `0` | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Configuración / Comercial (Presupuesto de gastos por propiedad)**.
- **Claves multi-tenant:** **`organization_id` + `property_id`** (PK compuesta con `mes`).

### 2.15 `adjuntos` — Migración v6 ([db.ts:316-326](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L316-L326))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_adjunto` | `TEXT` | NO | — | `PRIMARY KEY` |
| `entidad` | `TEXT` | NO | — | — (`'movimiento'` o `'gasto'`, validado solo en app) |
| `id_entidad` | `TEXT` | NO | — | — (polimórfico, sin FK) |
| `nombre` | `TEXT` | NO | — | — |
| `tipo` | `TEXT` | NO | — | — |
| `tamano` | `INTEGER` | NO | — | — |
| `ruta` | `TEXT` | NO | — | — (nombre en disco local `ADI-0001.ext`) |
| `creado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Backup JSON:** Solo metadatos (binarios excluidos). **Restore JSON:** Solo metadatos (regex `^ADI-\d{4}\.(png|jpg|pdf)$` falla con >= 10.000 adjuntos).
- **Alcance futuro:** **Comercial / Propiedad** (metadatos + `storage_provider`, `object_key` al migrar a almacenamiento externo).
- **Claves multi-tenant:** **`organization_id` + `property_id`**.

### 2.16 `papelera_consultas` — Migración v7 ([db.ts:336-347](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L336-L347))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_papelera` | `TEXT` | NO | — | `PRIMARY KEY` |
| `id_consulta` | `TEXT` | NO | — | — |
| `datos` | `TEXT` | NO | — | — (JSON serializado de `ConsultaBase`) |
| `nombre` | `TEXT` | NO | — | — |
| `telefono` | `TEXT` | NO | — | — |
| `estado_comercial` | `TEXT` | NO | — | — |
| `fecha_hora_ingreso` | `TEXT` | NO | — | — |
| `eliminada_en` | `TEXT` | NO | — | — |
| `expira_en` | `TEXT` | NO | — | — |
| `usuario` | `TEXT` | SÍ | `NULL` | — |

- **Backup JSON:** **No incluida**. **Restore JSON:** **No se limpia** al restaurar.
- **Alcance futuro:** **Comercial / Propiedad** (o reemplazar por `deleted_at` / soft-delete directo en `consultas`).
- **Claves multi-tenant:** **`organization_id` + `property_id`**.

### 2.17 `ajustes` — Migración v8 ([db.ts:357-360](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L357-L360))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `clave` | `TEXT` | NO | — | `PRIMARY KEY` |
| `valor` | `TEXT` | NO | — | — |

- **Uso real verificado:** Almacena únicamente `calendario_token` ([server/repo.ts:1052-1061](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/repo.ts#L1052-L1061)).
- **Backup JSON:** **No incluida**. **Restore JSON:** **No se limpia**.
- **Alcance futuro:** **Configuración / Propiedad** (cada quinta necesita su propio feed `.ics` revocable/rotable).
- **Claves multi-tenant:** **`organization_id` + `property_id`** (idealmente mover `ics_token_hash` o `ics_token` a columna de `properties` o tabla `property_calendar_feeds`).

### 2.18 `depositos` — Migración v10 ([db.ts:391-402](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L391-L402))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_deposito` | `TEXT` | NO | — | `PRIMARY KEY` |
| `id_reserva` | `TEXT` | NO | — | `UNIQUE`, `REFERENCES reservas(id_reserva)` |
| `id_consulta` | `TEXT` | NO | — | `REFERENCES consultas(id_consulta)` |
| `monto` | `INTEGER` | NO | — | — |
| `fecha` | `TEXT` | NO | — | — |
| `medio_pago` | `TEXT` | NO | — | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `creado_en` | `TEXT` | NO | — | — |
| `actualizado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Comercial (Financiero) / Propiedad**.
- **Claves multi-tenant:** **`organization_id` + `property_id`**.

### 2.19 `deposito_devoluciones` — Migración v10 ([db.ts:406-415](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L406-L415))
| Columna | Tipo | Nulo | Default | Restricción |
|---|---|---|---|---|
| `id_devolucion` | `INTEGER` | NO | AUTOINCREMENT | `PRIMARY KEY` |
| `id_deposito` | `TEXT` | NO | — | `REFERENCES depositos(id_deposito)` |
| `fecha` | `TEXT` | NO | — | — |
| `monto` | `INTEGER` | NO | — | — |
| `medio_pago` | `TEXT` | NO | — | — |
| `observaciones` | `TEXT` | SÍ | `NULL` | — |
| `creado_en` | `TEXT` | NO | — | — |
| `id_usuario_creador` | `INTEGER` | SÍ | `NULL` | Sin FK formal |

- **Backup JSON:** Sí. **Restore JSON:** Sí.
- **Alcance futuro:** **Comercial (Financiero) / Propiedad**.
- **Claves multi-tenant:** **`organization_id` + `property_id`**.

---

## 3. Mapa de relaciones formales y lógicas

### Relaciones formales (enforced por SQLite)
1. `sesiones.id_usuario` → `usuarios.id`
2. `reservas.id_consulta` → `consultas.id_consulta` (`1:0..1` por `UNIQUE`)
3. `movimientos.id_reserva` → `reservas.id_reserva` (nullable)
4. `movimientos.id_consulta` → `consultas.id_consulta` (nullable)
5. `presupuestos.id_consulta` → `consultas.id_consulta` (tabla obsoleta)
6. `depositos.id_reserva` → `reservas.id_reserva` (`1:0..1` por `UNIQUE`)
7. `depositos.id_consulta` → `consultas.id_consulta`
8. `deposito_devoluciones.id_deposito` → `depositos.id_deposito` (`1:N`)

### Relaciones lógicas (NO enforced por SQLite)
- `*.id_usuario_creador`, `*.id_usuario_anulacion`, `auditoria.id_usuario` → `usuarios.id` (sin FK).
- `movimientos.id_presupuesto` → `presupuestos.id_presupuesto` (sin FK, obsoleto).
- `adjuntos.(entidad, id_entidad)` → `movimientos.id_movimiento` o `gastos.id_gasto` (polimórfica, sin FK).
- `auditoria.(entidad, id_entidad)` → cualquier entidad (polimórfica, sin FK).
- `papelera_consultas.id_consulta` → `consultas.id_consulta` (referencia histórica a fila eliminada).
- `consultas.telefono` → identificador implícito de cliente (sin tabla `clientes`).
- `consultas.(medio_contacto, canal_origen, tipo_alquiler, disponibilidad, estado_comercial, motivo_perdida)`, `movimientos.(concepto, medio_pago)`, `gastos.(categoria, canal_asociado, medio_pago)` → `listas(grupo, valor)` (copias de texto, sin FK).

```mermaid
flowchart LR
  usuarios --> sesiones
  consultas --> reservas
  consultas --> movimientos
  reservas --> movimientos
  consultas --> depositos
  reservas --> depositos
  depositos --> deposito_devoluciones
  consultas --> presupuestos["presupuestos (OBSOLETA)"]
  movimientos -. "polimórfica sin FK" .-> adjuntos
  gastos -. "polimórfica sin FK" .-> adjuntos
```

---

## 4. Índices existentes (17 explícitos)

| Tabla | Índice | Columnas |
|---|---|---|
| `consultas` | `ix_consultas_ingreso` | `(fecha_hora_ingreso)` |
| `consultas` | `ix_consultas_telefono` | `(telefono)` |
| `consultas` | `ix_consultas_estado` | `(estado_comercial)` |
| `reservas` | `ix_reservas_fecha` | `(fecha_alquiler)` |
| `auditoria` | `ix_auditoria_entidad` | `(entidad, id_entidad)` |
| `movimientos` | `ix_mov_reserva` | `(id_reserva)` |
| `movimientos` | `ix_mov_fecha` | `(fecha)` |
| `movimientos` | `ix_mov_estado` | `(estado)` |
| `presupuestos` | `ix_pre_consulta`, `ix_pre_estado`, `ix_pre_fecha` | obsoletos |
| `gastos` | `ix_gas_fecha`, `ix_gas_categoria`, `ix_gas_estado` | `(fecha)`, `(categoria)`, `(estado)` |
| `adjuntos` | `ix_adj_entidad` | `(entidad, id_entidad)` |
| `papelera_consultas` | `ix_papelera_expira` | `(expira_en)` |
| `depositos` | `ix_dep_reserva`, `ix_dep_fecha` | `(id_reserva)`, `(fecha)` |
| `deposito_devoluciones` | `ix_depdev_deposito`, `ix_depdev_fecha` | `(id_deposito)`, `(fecha)` |

**Índices faltantes notables:** `sesiones(id_usuario)`, `sesiones(expira_en)`, `consultas(fecha_solicitada)`, `consultas(vence_bloqueo)`, `reservas(estado_reserva)`, `movimientos(id_consulta)`, `movimientos(tipo)`, `auditoria(creado_en)`, `auditoria(id_usuario)`.

---

## 5. Historial de migraciones ([server/db.ts:161-474](file:///c:/Users/PC%20Ryzen/.gemini/antigravity/scratch/gestion-de-quintas/server/db.ts#L161-L474))

| Versión | Nombre | Efecto |
|---|---|---|
| Pre-v1 | Columnas en `migrar()` | Agrega `fecha_cancelacion` y `motivo_cancelacion` a `reservas` si faltan |
| v1 | `movimientos-de-cobranza` | Crea `movimientos` + 3 índices |
| v2 | `roles-financieros` | Renombra `admin` → `administracion`, `operador` → `comercial` |
| v3 | `cobros-historicos` | Migra `reservas.sena_recibida_verificada > 0` a `movimientos` |
| v4 | `presupuestos-y-gastos` | Crea `presupuestos` (sin uso) y `gastos` + 6 índices |
| v5 | `presupuesto-mensual` | Crea `presupuestos_mensuales` |
| v6 | `adjuntos` | Crea `adjuntos` + índice |
| v7 | `papelera-consultas` | Crea `papelera_consultas` + índice |
| v8 | `ajustes-calendario` | Crea `ajustes` |
| v9 | `roles-por-area` | Normaliza roles a `administrador`, `crm_cobros`, `compras` |
| v10 | `depositos-reembolsables-y-marketing` | Agrega `gastos.canal_asociado`; crea `depositos` y `deposito_devoluciones` |
| v11 | `quitar-conciliacion` | Elimina `conciliado_en` e `id_usuario_conciliacion` de `movimientos` y `gastos` si existen |

---

## 6. Clasificación consolidada para arquitectura multi-tenant

| Alcance futuro | Tablas actuales | Tablas nuevas requeridas |
|---|---|---|
| **Global de plataforma** | `migraciones` | `plans` / catálogo de planes |
| **Autenticación (Global)** | `usuarios`, `sesiones` | `password_reset_tokens`, `invitations` |
| **Organización (`organization_id`)** | `listas` *(base org)* | `organizations`, `organization_memberships`, `organization_subscriptions`, `clientes`, `roles` / `permissions` |
| **Propiedad (`organization_id` + `property_id`)** | `consultas`, `reservas`, `movimientos`, `gastos`, `presupuestos_mensuales`, `depositos`, `deposito_devoluciones`, `adjuntos`, `papelera_consultas`, `ajustes` *(feed ICS)*, `mensajes`, `contadores` | `properties`, `property_user_assignments` (acceso explícito para dueños y empleados) |
| **Configuración mixta (Org / Prop)** | `parametros` *(separar global org vs por quinta)* | `organization_settings`, `property_settings` |
| **Auditoría (`org`/`prop` nullable)** | `auditoria` | — |
| **Candidata a eliminación** | `presupuestos` *(decisión #11)* | — |
