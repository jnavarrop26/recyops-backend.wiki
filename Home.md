<p align="center">
  <img src="https://raw.githubusercontent.com/jnavarrop26/recyops-backend/main/logo-repo-recyops.svg" alt="RecyOps" width="360">
</p>

<p align="center"><i>Backend del sistema de gestión para centros de acopio y reciclaje — multi-tenant, Spring Boot 4 + Java 21.</i></p>

---

**RecyOps** es un monolito modular multi-tenant: cada empresa cliente vive en su propio esquema de PostgreSQL dentro de un único proyecto Supabase, con autenticación JWT (Supabase Auth, ES256) y autorización por rol (`ADMIN` / `OPERARIO` / `SUPERADMIN`). Esta wiki documenta cómo está construido, por qué se tomaron las decisiones que se tomaron, y qué mirar primero si algo se rompe.

## Información general

Para entender el proyecto sin leer código:

| Si necesitas... | Ve a |
|---|---|
| Saber qué es RecyOps, qué problema resuelve y en qué estado está | **[El proyecto](Proyecto.md)** |
| Ver qué debe hacer el sistema y qué está implementado | **[Requerimientos](Requerimientos.md)** |
| Leer las historias de usuario (HU-001 a HU-007) | **[Historias de usuario](Historias-de-Usuario.md)** |
| Saber qué puede hacer cada rol | **[Roles y permisos](Roles-y-Permisos.md)** |
| Levantar backend, frontend y monitoreo en tu máquina | **[Puesta en marcha](Puesta-en-Marcha.md)** |
| Entender un término del dominio (ingreso, entrega, merma…) | **[Glosario](Glosario.md)** |

El frontend tiene su propia wiki: **[jnavarrop26/recyops/wiki](https://github.com/jnavarrop26/recyops/wiki)**.

## Documentación del proyecto

Trabajo académico y de negocio detrás de RecyOps, con sus versiones en PDF y Excel en `archivos/`:

| Si necesitas... | Ve a |
|---|---|
| Leer el documento completo del proyecto | **[Documento principal](Documento-Principal.md)** |
| Consultar la especificación de requerimientos | **[Anexo I](Anexo-I-Requerimientos.md)** |
| Consultar el diseño del sistema y sus diagramas | **[Anexo II](Anexo-II-Diseno-del-Sistema.md)** y **[Diagramas de software](Anexo-Diagramas-Software.md)** |
| Ver localización, tamaño, ingeniería e inversiones | **[Estudio técnico](Estudio-Tecnico.md)** |
| Ver la operación con una sola persona | **[Diagramas con 1 persona](Estudio-Diagramas-1-Persona.md)** |
| Revisar requerimientos, presupuestos y estados proyectados | **[Estudio financiero](Estudio-Financiero.md)** |
| Ver el artículo, la sustentación y las pantallas | **[Artículo](Divulgacion-Articulo.md)**, **[Presentación](Divulgacion-Presentacion.md)** y **[Capturas](Divulgacion-Capturas.md)** |

## Información técnica

| Si necesitas... | Ve a |
|---|---|
| Entender la arquitectura de punta a punta (filtros, multi-tenant, seguridad) | **[Arquitectura](Arquitectura.md)** |
| Ver qué hace cada módulo del API, sus endpoints y su flujo de negocio | **Módulos** (índice abajo) |
| Saber por qué se tomó una decisión técnica concreta | **Decisiones de arquitectura (ADR)** (índice abajo) |
| Resolver una duda operativa (observabilidad, esquema de datos, testing) | **Documentación temática** (índice abajo) |

## Módulos del API

Dos diagramas Mermaid por módulo: flujo de negocio end-to-end y secuencia HTTP del endpoint más relevante. Generados leyendo el código directamente (controllers, services, entities, `SecurityConfig`), no por inferencia.

| Módulo | Rol requerido | Qué hace |
|---|---|---|
| [Auth](Modulo-Auth.md) | público | Login/refresh/recuperación — delegado 100% a Supabase Auth |
| [Plataforma](Modulo-Plataforma.md) | `SUPERADMIN` | Provisión de nuevas empresas (tenants) |
| [Tenant](Modulo-Tenant.md) | — (infra) | Resolución de esquema por request, migraciones Flyway |
| [Usuario](Modulo-Usuario.md) | `ADMIN` | Alta/edición/bloqueo de trabajadores, sincronizado con Supabase |
| [Bodega](Modulo-Bodega.md) | `ADMIN` (lectura: cualquiera) | Catálogo de bodegas/almacenes |
| [Material](Modulo-Material.md) | `ADMIN` (lectura: cualquiera) | Catálogo de materiales reciclables |
| [Proveedor](Modulo-Proveedor.md) | `ADMIN` | Catálogo de proveedores |
| [Ingreso](Modulo-Ingreso.md) | autenticado | Pesaje, pago y recibo del material que trae un cliente — **suma al inventario** |
| [Entrega](Modulo-Entrega.md) | `ADMIN` | Entregas bajo convenio, con líneas de material y flujo de estados — **suma al recibir, resta al despachar** |
| [Convenio](Modulo-Convenio.md) | `ADMIN` | Contratos de compra/venta/intercambio/servicio que respaldan las entregas — **no toca inventario** |
| [Inventario](Modulo-Inventario.md) | `ADMIN` | Ledger de stock por bodega alimentado por ingresos y entregas; ajustes, mermas, bloqueo optimista |
| [Tarea](Modulo-Tarea.md) | autenticado (fino en service) | Tareas asignadas a trabajadores, con avances |
| [Dashboard](Modulo-Dashboard.md) | autenticado | Agregados de lectura cruzando 5 módulos |
| [Log](Modulo-Log.md) | `ADMIN` | Lectura de logs (general/transacciones/errores) |

## Decisiones de arquitectura (ADR)

| ADR | Decisión |
|---|---|
| [ADR-001](ADR-001-Flyway-Migraciones-Multi-tenant.md) | Flyway para las migraciones multi-tenant (un historial por esquema) |
| [ADR-002](ADR-002-Endurecimiento-Seguridad.md) | Endurecimiento de seguridad y confiabilidad (rate limiting, timeouts, bloqueo optimista) |

## Documentación temática

| Doc | Tema |
|---|---|
| [Multi-tenant y esquema Supabase](Multi-tenant-Esquema-Supabase.md) | Cómo se aísla cada empresa a nivel de base de datos |
| [Observabilidad: Grafana + Prometheus](Observabilidad-Grafana-Prometheus.md) | Qué métricas vigilar y por qué, dado el diseño multi-tenant |
| [Testing y coverage](Testing-y-Coverage.md) | Suites unitarias (service + controller), JaCoCo, gaps conocidos |
| [Bodies de prueba (Bruno)](Bodies-de-Prueba-Bruno.md) | JSON de ejemplo para probar cada endpoint manualmente |
| [Integrar un servicio en Python](Integracion-Servicios-Python.md) | Guía de referencia para comunicar otro lenguaje con este backend |
| [Postmortem: creación de materiales](Postmortem-Creacion-Materiales.md) | Diagnóstico y fix de un bug real de julio 2026 (ya corregido) |

## Comandos rápidos

```bash
./mvnw spring-boot:run          # levantar la app
./mvnw test                     # tests unitarios (rápido, sin Docker)
./mvnw verify                   # + tests de integración (Testcontainers, necesita Docker)
cd monitoreo && docker compose up -d   # Prometheus (:9090) + Grafana (:3000, admin/recyops)
```

Guía paso a paso en [Puesta en marcha](Puesta-en-Marcha.md); convenciones de código en el `CLAUDE.md` del repo.
