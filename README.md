# Logística & Ruteo DB

Base de datos para **gestión de envíos, centros de distribución y ruteo** con soporte de métricas operativas y analíticas. Diseñada para **SQL Server 2019+**, con esquema analítico (**hechos y dimensiones/OLAP**), **ETL incremental con staging** y **índices columnstore** para consultas de alto volumen.

---

## Tabla de contenidos
- [Objetivo y Alcance](#objetivo-y-alcance)
- [Requisitos](#requisitos)
- [Modelo de Datos (visión general)](#modelo-de-datos-visión-general)
- [Principios de Diseño](#principios-de-diseño)
- [Diagrama](#diagrama)
- [Tablas Clave](#tablas-clave)
- [Reglas de Negocio](#reglas-de-negocio)
- [ETL (Ingesta y Transformación)](#etl-ingesta-y-transformación)
- [Índices, Particionado y Rendimiento](#índices-particionado-y-rendimiento)
- [KPIs y Reporting](#kpis-y-reporting)
- [Seguridad y Cumplimiento](#seguridad-y-cumplimiento)
- [Operación y Mantenimiento](#operación-y-mantenimiento)
- [Roadmap](#roadmap)
- [Cómo empezar](#cómo-empezar)
- [Licencia](#licencia)

---

## Objetivo y Alcance
**Objetivo:** soportar la operación logística end-to-end (recepción, planificación de rutas, despacho, tracking y entrega), habilitando análisis de desempeño y costos.

**Incluye:** centros de distribución, zonas, clientes/direcciones, transportistas, vehículos y conductores, órdenes de envío, paquetes, eventos de tracking, ruteo, costos/tarifas y auditoría.

**Fuera de alcance:** WMS/ERP completos y facturación fiscal (integrables vía ETL).

---

## Requisitos
- **Motor:** SQL Server **2019+** (on-prem o Azure SQL).
- **Compatibilidad:** nivel 150+ recomendado.
- **Collation:** `SQL_Latin1_General_CP1_CI_AS` (o el de tu org).
- **TZ:** almacenar en UTC; convertir en la capa de aplicación.
- **Backups:** FULL + DIFF + LOG para PITR.

---

## Modelo de Datos (visión general)
Módulos y relaciones principales:
- **Maestros:** `distribution_center`, `zone`, `customer`, `address`, `carrier`, `vehicle`, `driver`, `service_level`.
- **Operación:** `shipment` (orden/envío) → `shipment_item` (líneas/paquetes) → `route` / `route_stop` (planificación) → `tracking_event`.
- **Costos:** `rate_card`, `shipment_cost`, `surcharge`.
- **Inventario en tránsito (opcional):** `in_transit_inventory`.
- **Analítico (OLAP):** `fact_shipment`, `fact_tracking_event` + dimensiones: `dim_date`, `dim_time`, `dim_center`, `dim_zone`, `dim_carrier`, `dim_vehicle`, `dim_customer`.

---

## Principios de Diseño
- Normalización **3FN** en operación y modelo **estrella** en analítica.
- Claves **IDENTITY** o **sequences**; claves compuestas donde aporten unicidad natural (p. ej., `(route_id, stop_seq)`).
- Timestamps `created_at`/`updated_at` y `planned_at`/`actual_at` para comparar plan vs real.
- **Snapshot** de datos tarifarios y atributos en el momento del despacho (evita reprocesos por cambios futuros).
- Soft-delete con `deleted_at` solo donde sea necesario (maestros).

---

## Diagrama
> Coloca la imagen en `img/Skills/bd/logistica_diagrama.png` dentro del repo.

![Diagrama ER](img/Skills/bd/logistica_diagrama.png)

---

## Tablas Clave
- **Maestros:** `distribution_center`, `zone`, `carrier`, `vehicle`, `driver`, `service_level`, `customer`, `address`.
- **Operación:** `shipment` (cabecera), `shipment_item` (paquetes/líneas), `route` (plan), `route_stop` (secuencia), `tracking_event` (escaneos: pickup, in_transit, arrived, delivered, failed, return).
- **Costos:** `rate_card` (tabla de tarifas/zonas/peso/SLAs), `shipment_cost`, `surcharge`.
- **OLAP:** `fact_shipment`, `fact_tracking_event` con dimensiones `dim_date`, `dim_time`, `dim_center`, `dim_zone`, `dim_carrier`, `dim_vehicle`, `dim_customer`.

---

## Reglas de Negocio
1. Todo **shipment** debe tener **origen** y **destino** válidos (centro/cliente/dirección) y un **service_level** vigente.
2. El **estado** del envío sigue flujo: `created → planned → picked_up → in_transit → delivered` (ramas `failed`/`returned`).
3. Los **eventos de tracking** son **append-only**, ordenados por `event_time`; el último evento define el estado actual.
4. La **planificación de ruta** ordena `route_stop` por `stop_seq`; cambios quedan historizados.
5. El **costo** se calcula por **rate_card** (peso/volumen/zona/SLAs) + **surcharge** (combustible, peajes, extra-handling).
6. Métricas de puntualidad calculan **on-time** vs **ETA** por service level.

---

## ETL (Ingesta y Transformación)
- **Esquemas sugeridos:** `stg` (raw), `ods` (operacional depurado), `dbo` (canon), `dw` (analítico).
- **Estrategia incremental:** `watermarks` por `updated_at`/`event_time` y detección de **upserts**.
- **CDC/CT:** usar **Change Data Capture (CDC)** o **Change Tracking** para fuentes SQL Server.
- **Validaciones:** llaves obligatorias, dominios de `status`, pesos/volúmenes > 0, SLA vigente.
- **Carga a DW:** conformar dimensiones (SCD1/SCD2 según atributo) y poblar `fact_*`.

---

## Índices, Particionado y Rendimiento
- **Columnstore:** `CLUSTERED COLUMNSTORE INDEX` en `fact_shipment` y `fact_tracking_event` (consultas analíticas).
- **Índices no cluster:** cubrir búsquedas operativas (`shipment(order_number)`, `tracking_event(shipment_id, event_time DESC)`).
- **Índices filtrados:** por registros activos (equivalente a “parciales”): `WHERE deleted_at IS NULL` o `WHERE status = 'in_transit'`.
- **Particionado por rango de fechas** (mensual/trimestral) en `tracking_event` y facts (función/esquema de partición por `event_date`/`ship_date`).
- **Mantenimiento:** `UPDATE STATISTICS`, `INDEX REORGANIZE/REBUILD` según fragmentación; evitar scans grandes en OLTP.

---

## KPIs y Reporting
- **OTD/OTIF:** entregas **On-Time Delivery** / **On-Time In-Full**.
- **Lead time** por tramo (origen→hub, hub→destino).
- **Fill rate** y utilización de vehículos (carga vs capacidad).
- **Costo por envío** y **costo por km**; **cost-to-serve** por cliente.
- **Tasa de fallas/devoluciones** y reintentos.
- **Backlog** en tránsito y aged shipments.
- Vistas/materializadas o tablas agregadas para dashboards diarios.

---

## Seguridad y Cumplimiento
- Roles de BD: `app_read`, `app_write`, `ops_admin`, `report_read`.
- **TDE** (Transparent Data Encryption) para cifrado en reposo; **Always Encrypted** o cifrado app-side para PII sensible.
- **Row-Level Security (RLS)** opcional por centro/transportista.
- **Auditoría:** SQL Server Audit para cambios críticos (costos, SLAs, estados).
- **Mascaramiento dinámico** en vistas de reporting cuando corresponda.

---

## Operación y Mantenimiento
- **Agente SQL Server:** jobs de ETL, refresco de agregados, housekeeping.
- **Backups:** FULL semanal, DIFF diario, LOG cada 15–30 min; pruebas de restore.
- **Observabilidad:** Query Store, wait stats, tiempos P95 en endpoints/consultas clave.
- **Cargas iniciales:** catálogos de centros/zonas/SLAs y tarifarios (`rate_card`) versionados.

---

## Roadmap
- Optimización de ruteo (VRP) y puntuación de rutas con telemetría (GPS).
- Predicción de ETA con ML (features: histórico, clima, hora, zona).
- Multi-moneda para costos, con tasas históricas.
- Eventos IoT (temperatura/choques) por paquete.
- Más particionado en `audit` para alto volumen.

---

## Cómo empezar
1. **Requisitos:** SQL Server 2019+.
2. **Estructura del repo:** incluye el diagrama en `img/Skills/bd/logistica_diagrama.png` y el script en `logistica.sql`.
3. **Importar el esquema:** ejecuta `logistica.sql` con SSMS o `sqlcmd` en tu entorno.
4. **Configurar ETL:** crea esquemas `stg/ods/dw`, define watermarks y (opcional) habilita **CDC/CT** en origen.

> **Nota:** Este README documenta el modelo y reglas de *Logística & Ruteo DB* **sin incluir el código SQL** del esquema.

---

## Licencia
Define aquí la licencia del proyecto (por ejemplo, MIT, Apache-2.0, etc.).
