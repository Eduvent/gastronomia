# GastronomIA · Arquitectura del backend

La API gestiona la operación y la rentabilidad de cada restaurante. Este documento describe sus límites con la aplicación web, PostgreSQL y el servicio de IA. La [guía de desarrollo](README.md) explica cómo levantar los tres componentes.

## 1. Qué es el producto (mirada backend)

**GastronomIA** permite gestionar pedidos, costos y márgenes para varios restaurantes con datos aislados por negocio.

El backend aísla los datos de cada restaurante, calcula los costos y coordina las consultas al servicio de IA. Estas funciones responden a las [decisiones de producto y arquitectura](../docs/decisiones.md).

1. **Forecasting de demanda** — servicio Python expone predicciones con bandas P10/P90 por SKU.
2. **Chat analítico Text-to-SQL** — genera SQL seguro sobre el esquema multi-tenant y lo ejecuta con defense-in-depth.
3. **Gestión BOM y costeo dinámico por plato** — recalcula márgenes ante cambios de precio de insumos.

**Roles (claims del JWT):** `owner` (todo), `manager` (lectura amplia, sin escritura en settings), `staff` (POS/KDS/inventario lectura). Autorización fina con **CASL** en el backend.

---

## 2. Tecnologías

| Capa | Implementación |
| --- | --- |
| API | NestJS 11, Fastify y TypeScript estricto |
| Persistencia | Prisma 6 y PostgreSQL 17 con políticas RLS |
| Autenticación y autorización | JWT RS256 y permisos por rol con CASL |
| Procesamiento en segundo plano | BullMQ y Redis para trabajo asíncrono |
| IA | FastAPI en Python 3.12 |
| Contratos | Zod en `src/shared/` y modelos Pydantic en el servicio de IA |
| Pruebas | Vitest, Supertest y pytest |

## 3. Arquitectura — Modular Monolith + servicio IA separado (ADR-005)

**Estilo:** Modular Monolith en NestJS para la capa de negocio + servicio Python FastAPI separado para IA. Rechazados: microservicios día 1 (sobrecarga operativa para 2 personas), monolito clásico (no sostiene 12 bounded contexts), serverless (cold start incompatible con P95 < 2s).

**Reglas de módulo (boundaries explícitos):**
- Cada módulo se comunica vía **interfaces TypeScript**, nunca accede a entidades de otro módulo directo.
- `ESLint no-restricted-imports` impide imports cruzados entre módulos.
- Un bug se acota por módulo; tests por módulo + feature flags por módulo.
- La escalabilidad horizontal aplica al monolito completo (aceptable en piloto 1 tenant).

**Comunicación entre componentes**

- Nuxt recibe las peticiones del navegador y su BFF de Nitro llama a NestJS.
- NestJS realiza las operaciones de negocio y envía a FastAPI el histórico o el contexto necesario. Los contratos se publican en los routers de `core-ai`.
- Las pruebas y los contratos de la API viven en `backend/`. El [frontend](../frontend/README.md) y el [servicio de IA](../core-ai/README.md) comparten el repositorio y tienen sus propios procesos de compilación y despliegue.

## 4. Multi-tenancy y seguridad (CRÍTICO — riesgo R4)

Fuga cross-tenant = evento de mayor severidad del proyecto (prob. baja, impacto muy alto). **Defense-in-depth en 3 capas:**

**Capa 1 — JWT (origen de la verdad del tenant).**
- JWT **RS256**, claims `{ sub, tenant_id, roles: [owner|manager|staff] }`.
- **`tenant_id` SIEMPRE sale del JWT** — nunca del path, query ni body.
- El BFF de Nitro inyecta `Authorization: Bearer` hacia NestJS; el cliente nunca llama a NestJS directo.

**Capa 2 — RLS FORCE en PostgreSQL (ADR-004).**
- Toda tabla de negocio tiene `tenant_id UUID NOT NULL` indexado.
- Política por tabla:
  ```sql
  ALTER TABLE <tabla> ENABLE ROW LEVEL SECURITY;
  ALTER TABLE <tabla> FORCE ROW LEVEL SECURITY;
  CREATE POLICY tenant_isolation ON <tabla>
    USING (tenant_id = current_setting('app.tenant_id')::uuid)
    WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
  ```
- Para operar con los datos de un restaurante, [PrismaService.runInTenant](src/platform/prisma/prisma.service.ts) fija `app.tenant_id` con alcance de transacción a partir del identificador autenticado.
- Modo **FORCE** aplica el aislamiento incluso al owner del schema → elimina una clase entera de errores.
- Las políticas se versionan con el esquema en [las migraciones de Prisma](prisma/migrations/).

**Capa 3 — Validación de aplicación + tests.**
- La [suite de aislamiento](test/rls.e2e-spec.ts) verifica la lectura y escritura entre restaurantes, el acceso sin contexto autenticado y el acceso con el rol propietario de la tabla.
- Autorización por rol con **CASL** (gating de acciones, no solo de UI).
- Propagación incorrecta del `tenant_id` causa **403 en runtime** (preferible a fuga) → monitorear.

**Cumplimiento:** Ley N° 29733 PDP + DS 016-2024-JUS. DPA por proveedor (5 proveedores externos).

---

## 5. Módulos y alcance inicial

Las [historias de usuario](Product%20Backlog.md) recogen las reglas de cada módulo y sus prioridades iniciales. El [mapa de cobertura](specs/TRACEABILITY.md) enlaza las implementaciones y pruebas.

| ID | Bounded Context / Módulo NestJS | MoSCoW | Tablas propias (núcleo) |
|---|---|---|---|
| **E01** | `auth` + `tenants` — Identity, Multi-Tenancy, Seguridad | MUST | `tenants`, `users`, `organizations`, `invitations` |
| **E02** | `catalog` + `bom` — Catálogo, Recetas y Menú | MUST | `ingredients`, `ingredient_price_history`, `recipes`, `recipe_items`, `units_of_measure` |
| **E03** | `pos` — POS, Salón y Cocina (KDS) | MUST | `tables`, `orders`, `kds_tickets` |
| **E04** | `billing` — Tickets, Cobros y Pagos | MUST | `sales`, `sale_items`, `payments`, `discounts` |
| **E05** | `inventory` — Inventario, Compras y Mermas | MUST | `purchases`, `purchase_items`, `inventory_movements`, `inventory_counts`, `inventory_count_lines` |
| **E06** | `costing` — Costeo Dinámico y Márgenes | MUST | (deriva de E02/E05; vistas de margen) |
| **E07** | `reports` — Reportes, Dashboards y KPIs | SHOULD | `weekly_reports`, vistas materializadas |
| **E08** | `forecasting-orchestrator` (NestJS) ↔ FastAPI | MUST | `forecasts` (yhat, yhat_lo, yhat_hi, target_date) |
| **E09** | `chat-orchestrator` (NestJS) ↔ FastAPI | MUST | `chat_conversations`, `chat_messages` (recuperación con pgvector prevista en el diseño) |
| **E10** | `notifications` — Notificaciones y Alertas | SHOULD | `notifications`, `alert_rules` |
| **E11** | `ingestion` — Migración desde ERPs Legacy (TumiSoft) | SHOULD | `ingestions`, `ingestion_errors` |
| **E12** | `platform` — Plataforma, DevOps, Observabilidad, `audit` | MUST | `audit_log` |

**Fuera del alcance inicial:** CRM, reservas de mesas, turnos de personal, marketing/cupones, billing del SaaS, delivery, app nativa, facturación SUNAT, multi-moneda, multi-sucursal, PWA offline.

El soporte de varias sucursales bajo un mismo restaurante requiere definir cómo se comparten inventario, caja y permisos.

---

## 6. Modelo de datos — convenciones

- **Naming:** `snake_case` en BD; `tenant_id UUID NOT NULL` en toda tabla de negocio.
- **Soft delete:** `deleted_at` (no borrado físico).
- **Moneda:** solo **S/ (PEN)**. **Timezone:** `America/Lima` (UTC-5).
- **Catálogo:** `recipes.kind ∈ {dish, sub_recipe}`, con `yield` y `sell_price`; `recipe_items` referencia ingrediente **o** sub-receta con `qty` y `waste_pct`; `units_of_measure` con conversiones.
- **Inventario:** `inventory_movements.source ∈ {purchase, sale, waste, adjustment, count_recon}`; `inventory_counts` produce varianza física vs sistema.
- **IA:** `forecasts` (yhat + banda yhat_lo/yhat_hi + target_date); `chat_messages` guarda el **SQL ejecutado**; `weekly_reports` en markdown narrativo.
- **Ingesta:** `ingestions.status ∈ {queued, processing, success, error}` + `ingestion_errors` (fila, campo, mensaje).

**Series temporales y reportes sin TimescaleDB (ADR-007):**
- Se usan tablas PostgreSQL. El volumen de `inventory_movements` debe medirse antes de considerar particionado.
- Agregaciones de reportes (E07) en **vistas materializadas** refrescadas por **pg_cron** o jobs **BullMQ** (reemplazan continuous aggregates).
- Índices **BRIN** sobre columnas de timestamp en tablas de eventos (ventas, kardex) — bajo costo, datos ordenados por tiempo.
- Forecasting lee series agregadas vía `SELECT` estándar (cientos de puntos por SKU/año); no requiere extensión TS.

---

## 7. Diseño de API y contrato con el frontend

- El diseño optó por REST y contempló SSE para entregar resultados incrementales. La aplicación accede a la API a través del BFF de Nitro.
- NestJS define el [formato de respuesta](src/shared/api/api-response.ts) y el frontend mantiene su [tipo correspondiente](../frontend/shared/types/api.ts).
  ```ts
  ApiResponse<T> {
    success: boolean
    data: T
    error?: { code: string; message: string }
    meta?: { totalCount: number; page: number }
  }
  ```
- El chat responde en `POST /api/chat/query`. La respuesta puede contener SQL, una tabla o un pronóstico. [Controlador del chat](src/chat/chat.controller.ts)
- El histórico de ventas se carga en `POST /api/sales-history/import`. Para cartas y documentos de insumos, el restaurante revisa una vista previa antes de confirmar los datos. [Importación de ventas](src/ingestion/sales-history.controller.ts) · [Importación de documentos](src/ingestion/document-import.controller.ts)
- Los puntos del pronóstico en `GET /api/forecasting/predictions` incluyen `yhat` y los límites `yhat_lo` y `yhat_hi`. [Controlador de pronósticos](src/forecasting/forecasting.controller.ts)

---

## 8. IA en el backend

### Pronóstico de demanda

NestJS prepara el histórico de ventas y envía la serie a `POST /forecast/run`. El servicio Python devuelve las predicciones, los intervalos y, cuando hay datos suficientes, las métricas de validación. La comparación con una referencia estacional ayuda a decidir si el pronóstico sirve para planificar compras.

El motor `auto` puede elegir LightGBM cuando se solicita contexto y existe suficiente histórico. También están disponibles StatsForecast y una referencia estacional explícita. Consulta la [tabla de motores y sus requisitos](../core-ai/README.md#pluggable-engines).

### Chat y extracción

El chat recibe preguntas en español. NestJS coordina con FastAPI la generación de consultas y respuestas y controla el acceso a los datos del restaurante. La importación inteligente utiliza `POST /extract/document` para proponer campos a partir de un documento. Los contratos están en `src/shared/` y en los routers de `core-ai`.

## 9. Infraestructura

Docker Compose levanta PostgreSQL, Redis, NestJS y FastAPI. Los nombres de variables disponibles están en [la plantilla local](.env.example). La [guía de despliegue](docs/deploy-safe-demo.md) describe la configuración de referencia y cómo comprobar la salud de los servicios.

El diseño inicial eligió R2 para almacenar archivos de importación, Resend para correo transaccional, OpenTelemetry y Sentry para seguir fallos entre servicios y LangSmith para trazar llamadas a modelos de lenguaje. Estas elecciones explican qué necesidades motivaron cada integración. [Diseño de infraestructura y observabilidad](https://github.com/Eduvent/gastronomia/blob/c72708c82ba7e07250da8bca7890209384381523/backend.md#L205-L235)

## 10. Objetivos de calidad

Estos valores son objetivos de diseño. Para evaluar una instalación hay que medirlos con su carga y su histórico.

| Métrica | Objetivo | Medición propuesta |
|---|---|---|
| Latencia chat | **P95 < 2 s** (round-trip) | OpenTelemetry traces Node↔Python |
| Reportes E07 (vistas materializadas) | **P95 < 2 s** con 12 meses de datos | EXPLAIN ANALYZE + Neon Insights |
| Lectura serie histórica `/forecast/run` | **< 200 ms** para 12–24 meses/SKU | benchmark interno |
| Forecasting | **sMAPE < 20%** semanal | DeepEval / harness propio |
| Text-to-SQL | **precisión ≥ 85%** (golden 20) | golden dataset + ejecución |
| Aislamiento | **0 fugas** en suite RLS (4 vectores) | [Pruebas de aislamiento](test/rls.e2e-spec.ts) |
| Jobs de mantenimiento | **0 fallos en silencio** en demo | sin jobs TimescaleDB (ADR-007) |

- Los indicadores de precisión se contrastan con datos observados. El seguimiento operativo debe incluir errores de API y fallos de los trabajos en cola.

---

## 11. Desarrollo y pruebas

Una corrección puede ir directamente con su prueba de regresión. Si cambia una regla de negocio, usa un ejemplo concreto para acordar el resultado esperado. Si cambia un contrato que consumen Nuxt o FastAPI, comprueba también el consumidor.

- **Naming TS:** camelCase variables/funciones, PascalCase tipos/clases, **kebab-case archivos**. Código en inglés, docs en español.
- **Prohibido:** `any`, `console.log` (usar logger estructurado), catch silencioso, magic strings/numbers, credenciales hardcodeadas, `tenant_id` desde path/query/body, imports cruzados entre módulos.
- **Zod** como única fuente de verdad de tipos (TS infiere del schema; Pydantic espeja en Python).

---

## 12. Referencias de implementación

- [Esquema de datos](prisma/schema.prisma) y [migraciones versionadas](prisma/migrations/)
- [Contratos de dominio](src/shared/) y [módulos de la API](src/)
- [Historias de usuario](Product%20Backlog.md) y [cobertura de las especificaciones](specs/TRACEABILITY.md)

## 13. Desarrollo local

La [guía de arranque](README.md#desarrollo-local) cubre las claves de desarrollo, los servicios de Compose y sus comprobaciones de salud.
