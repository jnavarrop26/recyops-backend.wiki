# Anexo II · Arquitectura y referencias

## 3. Arquitectura

### 3.1. Estilo Arquitectónico

RecyOps sigue una arquitectura cliente-servidor: una SPA en React consume una API REST sin estado. El backend es un **monolito modular** organizado por dominio, en el que cada módulo aplica internamente una arquitectura por capas:

1. **Capa de presentación:** controladores REST y DTOs. Validan la entrada y no contienen lógica de negocio.
2. **Capa de servicio:** interfaces e implementaciones con las reglas de negocio y los límites transaccionales.
3. **Capa de persistencia:** repositorios Spring Data JPA y entidades.
4. **Infraestructura transversal:** seguridad, resolución de empresa, migraciones, manejo de errores y logging.

El frontend replica la misma división: cada módulo del backend tiene su carpeta en `src/app/modules/` con sus vistas y su cliente de API, sobre una instancia única de Axios que renueva la sesión automáticamente.

### 3.2. Aislamiento Multiempresa

Se eligió un esquema de PostgreSQL por empresa en lugar de una columna `empresa_id` con políticas RLS, o de un proyecto de Supabase por empresa. El esquema por empresa da aislamiento a nivel de base de datos sin repetir filtros en cada consulta y sin multiplicar los pools de conexión. El costo es que las migraciones deben aplicarse N+1 veces, lo que resuelve ADR-001.

### 3.3. Decisiones de Arquitectura Registradas

**Cuadro 14:** Resumen de decisiones de arquitectura

| **ADR** | **Decisión** | **Motivo principal** |
|---|---|---|
| ADR-001 | Flyway con autoconfiguración desactivada; `MigradorEsquemas` lo ejecuta por esquema con `DataSource` propio | Elimina la sincronización manual entre plantilla y migraciones, da versión por empresa y evita devolver al pool conexiones con el `search_path` de otra empresa |
| ADR-002 C1 | Testcontainers para las pruebas | Las pruebas conectaban al Supabase real |
| ADR-002 C2 | Actuator en puerto de gestión separado (9091) | Prometheus no podía hacer scrape y no se deben exponer métricas en el puerto público |
| ADR-002 C3 | Bloqueo optimista con `@Version` en inventario | Evita actualizaciones perdidas sin penalizar las lecturas |
| ADR-002 C4 | `RestClient.Builder` inyectado con timeouts | Un Supabase lento podía agotar los hilos de Tomcat |
| ADR-002 C5–C6 | `@Min`/`@Max` en paginación y paginar ingresos | Evita consultas sin tope (denegación de servicio) |
| ADR-002 C7 | `TransactionTemplate` en el provisionamiento | Las dos escrituras deben ser atómicas y `@Transactional` en un método privado no aplica |

### 3.4. Vista de Despliegue

Hoy el sistema se ejecuta en entorno de desarrollo: la API con `./mvnw spring-boot:run`, el frontend con Vite y el monitoreo con Docker Compose, mientras que la base de datos y la autenticación están en Supabase. El despliegue objetivo expone públicamente solo el puerto de la API; el puerto de gestión queda en la red interna. Con `RECYOPS_MIGRAR_AL_ARRANCAR=false` las migraciones pueden sacarse del arranque y ejecutarse como un paso del despliegue.

### 3.5. Limitaciones Conocidas y Trabajo Futuro

- Cambiar un ingreso a `DESPACHADO` o `RECHAZADO` no revierte su entrada de inventario.
- Al registrar una entrega no se valida que el convenio esté activo ni que su bodega coincida con la de la entrega.
- El tipo de operación `TRANSFORMACION` existe en el modelo, pero ningún flujo lo usa.
- Una ruta no mapeada responde 500 en lugar de 404 (ADR-002, pendiente).
- Faltan pruebas de integración para el bloqueo optimista y para el rollback del provisionamiento (ADR-002, pendiente).
- Planificado y aún no implementado: la integración con un servicio Python de clasificación de material y el catálogo de indicadores (KPI) de negocio.

## Referencias

- Equipo RecyOps. (2026a). *ADR-001: Flyway para las migraciones multi-tenant*.
- Equipo RecyOps. (2026b). *ADR-002: Endurecimiento de seguridad y confiabilidad*.
- Navarro, J. (2025). *Sistema de control y facturación para empresas dedicadas a la recolección, compra y tratamiento de residuos sólidos plásticos en la localidad de Kennedy* [Proyecto inicial SICOFAR-K].
- Navarro, J., Castellanos, J., López, K., Cruz, N., & Palencia, B. (2026). *RecyOps: plataforma de gestión operativa para empresas de reciclaje* [Código fuente, versión 0.1.0]. https://github.com/jnavarrop26/recyops-backend
- Object Management Group. (2017). *Unified Modeling Language (UML), Version 2.5.1* (inf. téc.) (Especificación formal). Object Management Group. https://www.omg.org/spec/UML/2.5.1/

---

[← Anterior](Anexo-II-Interfaz-y-Algoritmos.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md)
