# 06 — Pendientes de verificación

> [!WARNING]
> Ninguno de los ítems de este documento se afirma como hecho ni como defecto confirmado: representan información **no disponible localmente** durante esta auditoría de solo lectura.

## 1. Base de datos y datos reales en producción (piloto Railway)

| # | Aspecto pendiente | Por qué no se pudo verificar | Acción recomendada (solo lectura) |
|---|---|---|---|
| **V-01** | Esquema real de `/data/crm.db` en Railway vs DDL en `server/db.ts` | No existe ningún archivo `.db` en el workspace local y está prohibido acceder/operar sobre producción. | Ejecutar `sqlite3` / `node` en modo `readOnly: true` sobre una copia de respaldo verificando `sqlite_master`, `PRAGMA table_info`, `PRAGMA integrity_check`, `PRAGMA foreign_key_check` y tabla `migraciones`. |
| **V-02** | Existencia de filas en la tabla obsoleta `presupuestos` | Solo verificable en la base productiva. | Consultar `SELECT COUNT(*) FROM presupuestos;` y `SELECT COUNT(*) FROM movimientos WHERE id_presupuesto IS NOT NULL;` en una copia del respaldo antes de ejecutar la eliminación controlada (decisión #11). |
| **V-03** | Integridad de adjuntos en `/data/adjuntos` (huérfanos o faltantes) | No hay carpeta `data/adjuntos` en el repositorio local. | Cruzar `SELECT ruta FROM adjuntos` de la copia `.db` contra los archivos reales del volumen `/data/adjuntos`. |
| **V-04** | Estado de usuarios y roles actuales en producción | No accesible desde el repo local. | Revisar `SELECT rol, activo, COUNT(*) FROM usuarios GROUP BY rol, activo;` (sin exponer datos personales) en una copia local autorizada. |
| **V-05** | Cantidad real de registros y tamaño de la base/adjuntos | Necesario para dimensionar migración desde piloto Railway a PostgreSQL + S3/R2. | Medir conteos por tabla, tamaño de `crm.db`, tamaño total de `/data/adjuntos` y tasa de crecimiento mensual. |
| **V-06** | Existencia de copias de respaldo externas y prueba real de restauración | No es observable desde el código fuente. | Confirmar frecuencia, almacenamiento externo (fuera del volumen de Railway) y resultado de la última restauración de prueba. |

## 2. Infraestructura, entorno y seguridad operativa

| # | Aspecto pendiente | Por qué no se pudo verificar | Acción recomendada |
|---|---|---|---|
| **V-07** | Variables de entorno efectivas en Railway (`TRUST_PROXY`, `CRM_ADMIN_PASSWORD`, `CRM_DB`, `CRM_ADJUNTOS`, `NODE_ENV`) | Están configuradas en el panel del hosting, no en el repositorio. | Verificar que `TRUST_PROXY` coincida con el número real de proxies del hosting y que `CRM_ADMIN_PASSWORD` (si sigue definida) sea robusta o se retire tras el alta inicial. |
| **V-08** | Topología HTTPS/TLS y headers efectivos en el dominio público | No se realizaron peticiones a producción. | Verificar redirección HTTP→HTTPS, validez TLS y headers de respuesta reales desde el dominio público (sin enviar credenciales). |
| **V-09** | Historial de `git` en busca de posibles secretos o archivos sensibles antiguos | No se auditó el historial completo de commits (solo el árbol de trabajo actual). | Ejecutar escaneo de secretos (`gitleaks` o `trufflehog`) sobre todo el historial Git antes de abrir acceso a terceros. |
| **V-10** | Ejecución actual de la suite de 115 pruebas y `tsc -p tsconfig.json` | No se ejecutaron tests ni compilaciones para mantener el entorno estrictamente inalterado (y evitar posibles artefactos temporales). | Ejecutar `npm test` y `npx tsc -p tsconfig.json && npx tsc -p tsconfig.server.json` en un entorno CI o copia local limpia. |

## 3. Definiciones funcionales y de negocio pendientes para Etapa 3 (Diseño definitivo)

| # | Pregunta abierta | Impacto en el diseño del esquema |
|---|---|---|
| **D-01** | ¿Todos los `gastos` pertenecen estrictamente a una propiedad o una organización puede cargar **gastos corporativos compartidos** (ej. pauta global de Meta Ads)? | Define si `gastos.property_id` es `NOT NULL` o `nullable`. |
| **D-02** | ¿Las `listas` (canales, categorías de gasto, medios de pago, tipos de alquiler) son de **organización**, con o sin personalización por propiedad? | Define si `listas` lleva solo `organization_id` o también `property_id nullable`. |
| **D-03** | ¿El `doble control` (`P_DOBLE_CONTROL`) se configura por organización o por propiedad? | Ubica la configuración en `organization_settings` o `property_settings`. |
| **D-04** | Al cancelar una reserva con depósito en custodia o seña cobrada, ¿cuál es la regla contable exacta (retención, devolución, crédito a favor)? | Define transiciones y asientos en el libro financiero inmutable. |
| **D-05** | ¿Un cliente puede ser identificado por email o documento además de teléfono en mercados fuera de Argentina? ¿Cuál es la política de fusión de duplicados dentro de la organización? | Define claves únicas y restricciones de la nueva tabla `clientes`. |
| **D-06** | ¿Qué campos debe exponer el feed `.ics` externo (mínimo: solo ocupado/reservado vs nombre/tipo vs teléfono/saldos)? | Define configuración de privacidad por propiedad para el calendario externo. |
| **D-07** | ¿Los precios/montos deben soportarse con decimales (ej. USD/EUR/MXN) desde el esquema PostgreSQL inicial? | Define `BIGINT` (unidades mínimas/centavos) vs `NUMERIC(14,2)` en todas las columnas monetarias. |
| **D-08** | ¿Qué proveedor definitivo se utilizará para PostgreSQL gestionado, Object Storage (S3/R2), envío de emails transaccionales y billing (Mercado Pago / Stripe)? | Define integraciones y adaptadores de Etapa 4–5. |
| **D-09** | ¿Se requiere soporte de eliminación lógica/anonimización PII (derecho al olvido) compatible con la inmutabilidad de movimientos financieros? | Define estrategia de retención y anonimización de `clientes` y `users`. |
| **D-10** | ¿Se confirma la eliminación total de `DELETE` para `movimientos`, `gastos`, `reservas` y `consultas` con dinero, resolviendo las contradicciones de `README.md:96/126/216`? | Define el contrato final de endpoints y permisos en Etapa 3. |
