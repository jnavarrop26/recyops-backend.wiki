# ADR 002 — Endurecimiento de seguridad y confiabilidad

- **Estado:** aceptado
- **Fecha:** 2026-07-30
- **Afecta a:** `pom.xml`, `RecyopsApiApplicationTests`, `SecurityConfig`, `application.yaml`,
  `monitoreo/prometheus.yml`, `LineaInventario`, `V2__version_lineas_inventario.sql`,
  `ManejadorGlobalExcepciones`, `AuthServiceImpl`, `ClienteSupabaseAdmin`, los 6 controladores
  paginados, `IngresoService`/`IngresoServiceImpl`/`IngresoController`, `PlataformaServiceImpl`

## Contexto

Una revisión de código del backend identificó siete hallazgos, tres críticos y cuatro altos:

| # | Hallazgo |
|---|---|
| C1 | `./mvnw test` conectaba contra el Supabase real: una corrida confirmó que Flyway migró `public` y `empresa_demo` en `aws-1-us-east-2.pooler.supabase.com` |
| C2 | `/actuator/prometheus` exigía `ROLE_ADMIN`, pero `monitoreo/prometheus.yml` scrapea sin credenciales → 401 cada 15s, Grafana vacío |
| C3 | `InventarioServiceImpl` hacía read-modify-write sobre `stockActual` sin ningún control de concurrencia (cero `@Version`/`@Lock` en todo el proyecto) |
| C4 | `AuthServiceImpl` y `ClienteSupabaseAdmin` construían su `RestClient` sin timeouts: un Supabase Auth colgado agotaría el pool de Tomcat |
| C5 | Ningún controlador paginado validaba `page`/`size`: sin tope superior (DoS trivial autenticado) y `page=-1` caía al handler genérico → 500 en vez de 400 |
| C6 | `GET /api/ingresos` era el único listado del sistema sin paginar |
| C7 | `provisionarEmpresa` escribía en dos tablas vía JDBC crudo sin `@Transactional`; si la segunda escritura fallaba, la primera quedaba huérfana |

Este documento registra los criterios detrás de cada corrección, no el detalle línea por línea (eso vive en el diff).

## Decisiones

### C1 — Testcontainers en vez de perfil de test

**Decisión:** Postgres real en Docker (`testcontainers-postgresql`), levantado por `@Testcontainers` +
`@DynamicPropertySource`, sobreescribiendo `spring.datasource.url/username/password` — las mismas claves
que `MigradorEsquemas` lee por `@Value`, no el `DataSource` inyectado.

**Por qué no un perfil de test que solo apunte a otra URL:** un perfil sin base de datos propia sigue
dependiendo de que exista una URL segura configurada a mano en algún `.env` — no elimina la clase de error,
solo la traslada. Con Testcontainers el aislamiento es estructural: no hay URL que configurar mal.

**Por qué `@DynamicPropertySource` y no `@ServiceConnection`:** `@ServiceConnection` registra un
`JdbcConnectionDetails` que solo consume la autoconfiguración del `DataSource` de Spring. `MigradorEsquemas`
lee `spring.datasource.*` directo por diseño (evita que Flyway devuelva al pool de Hikari una conexión con
el `search_path` de otra empresa — ver [ADR-001](ADR-001-Flyway-Migraciones-Multi-tenant.md)), así que
`@ServiceConnection` habría dejado ese componente igual de expuesto a la URL real.

**Costo aceptado:** Docker pasa a ser requisito para correr `./mvnw test` localmente y en CI.

### C2 — Puerto de gestión separado, no basic-auth ni permitAll

**Decisión:** `management.server.port=9091` (no `9090`: ese puerto ya lo ocupa el contenedor de Prometheus
en `monitoreo/docker-compose.yml`), con `/actuator/**` como `permitAll()` en `SecurityConfig`.

**Corrección durante la implementación:** el plan original asumía que el contexto hijo de gestión de Boot no
reprocesa `SecurityConfig` (basado en decompilar `spring-boot-actuator-autoconfigure-4.1.0.jar`, que no
muestra un mecanismo de importación específico de configuraciones de seguridad para ese contexto). Al
levantar la app y probarlo con `curl` se confirmó lo contrario: el contexto de gestión **sí** reprocesa el
mismo `SecurityConfig` — sin las reglas de `/actuator/**`, cae en `.anyRequest().authenticated()` y devuelve
401 también en el puerto 9091. El fix final agrega `permitAll()` explícito para `/actuator/**`. La lección
concreta: la garantía real no es "el filtro no se aplica ahí", es "el filtro se aplica y permite explícitamente";
la protección efectiva es que ese puerto nunca se expone públicamente (en Render, producción, solo
`server.port` es público).

**Por qué no permitAll en el puerto principal (8080):** habría expuesto métricas y detalles del JVM a
cualquiera con acceso a la API pública, sin necesidad.

**Por qué no basic-auth dedicado para el scrape:** exige gestionar un secreto adicional (usuario/contraseña
de Prometheus) para un endpoint que ya queda aislado por red. Más superficie de configuración sin beneficio
adicional dado el modelo de despliegue actual (solo un puerto público).

### C3 — Bloqueo optimista (`@Version`), no pesimista ni `@Retryable`

**Decisión:** columna `version` en `lineas_inventario` (migración `V2`) + `@Version` en la entidad. Nuevo
`@ExceptionHandler(ObjectOptimisticLockingFailureException.class)` → 409 Conflict.

**Por qué optimista y no `SELECT ... FOR UPDATE`:** las operaciones de inventario (entrada, salida, ajuste,
merma) son infrecuentes por línea comparadas con las lecturas; un bloqueo pesimista penalizaría cada lectura
concurrente para un conflicto que en la práctica es raro. Optimista falla solo cuando el conflicto realmente
ocurre.

**Por qué no `@Retryable`:** habría resuelto el conflicto de forma transparente para el cliente, pero suma
una dependencia nueva (`spring-retry`) para un caso que ya tiene una respuesta clara y correcta: 409 + pedir
reintento. El cliente (frontend) está en mejor posición para decidir si reintenta con datos frescos o
informa al usuario.

### C4 — Inyectar `RestClient.Builder`

**Decisión:** ambos clientes HTTP dejan de llamar `RestClient.builder()` estático y reciben el
`RestClient.Builder` autoconfigurado por Spring Boot, que sí respeta `spring.http.client.connect-timeout` /
`read-timeout` (3s / 10s).

**Hallazgo colateral:** en Boot 4.1 esa autoconfiguración vive en un starter separado
(`spring-boot-starter-restclient`), no en `spring-boot-starter-webmvc` como en versiones anteriores. Sin
agregarlo explícitamente, `RestClient.Builder` no es un bean disponible y el contexto no arranca
(`NoSuchBeanDefinitionException`) — se detectó al correr el test suite completo, no en la compilación.

### C5 — `@Min`/`@Max`, no solo `@Positive`/`@PositiveOrZero`

**Decisión:** `@Validated` a nivel de clase + `@Min(0)` en `page`, `@Min(1) @Max(100)` en `size`, en los 7
controladores paginados (los 6 originales más `IngresoController` por C6). Nuevo
`@ExceptionHandler(HandlerMethodValidationException.class)` → 400.

**Por qué no las anotaciones ya usadas en el resto del código (`@Positive`/`@PositiveOrZero`):** son el
patrón existente para DTOs de negocio, pero no expresan un tope superior — el problema aquí es exactamente
la ausencia de tope (`size=2000000`). `@Max(100)` es la herramienta correcta para ese caso, aunque sea la
primera vez que aparece en el proyecto.

**Corrección técnica:** el plan asumía que la violación lanzaría `ConstraintViolationException` (mecanismo
de Spring pre-6.1, basado en AOP). Se verificó contra `spring-web-7.0.8.jar` (la versión real que resuelve
Boot 4.1.0) que la validación de `@RequestParam`/`@PathVariable` ahora es nativa del resolvedor de argumentos
y lanza `HandlerMethodValidationException`. El handler se escribió contra la excepción correcta desde el
inicio gracias a esa verificación previa.

### C6 — Paginar `GET /api/ingresos`; breaking change aceptado

**Decisión:** `IngresoMaterialRepository.buscarPorRango` pasa de `List<IngresoMaterial>` a
`Page<IngresoMaterial>` con `countQuery` explícito (mismo idioma que `EntregaRepository.buscar`), y
`GET /api/ingresos` devuelve `RespuestaPagina<RespuestaIngreso>` en vez de un array.

**Breaking change aceptado sin versionado de API:** este backend no tiene esquema de versionado
(`/api/v1/...` ni negociación de contenido). El cambio de forma de respuesta (`[...]` → `{content,
totalElements, ...}`) es incompatible con cualquier cliente existente de ese endpoint. Se acepta porque la
alternativa — dejar un listado sin límite en una tabla que solo crece — es un riesgo de disponibilidad
concreto, y es el único endpoint de listado del sistema que quedaba así.

### C7 — `TransactionTemplate` inline, no `@Transactional` en método separado

**Decisión:** las dos escrituras JDBC de `provisionarEmpresa` (perfil admin en el schema tenant + registro
en `public.empresas`) se envuelven en `new TransactionTemplate(transactionManager).executeWithoutResult(...)`
inline, dentro del mismo método.

**Por qué no un método `@Transactional` aparte:** un método privado anotado `@Transactional` llamado desde
dentro de la misma clase no pasa por el proxy de Spring — es un no-op silencioso. Habría exigido extraer un
método público o mover la lógica a otra clase.

**Por qué no una clase ayudante nueva:** no hay precedente de ese patrón en el codebase para dos líneas de
JDBC; habría sido una abstracción sin otro uso. `TransactionTemplate` resuelve el problema sin agregar una
clase ni tocar la forma pública del servicio.

**Qué queda fuera de la transacción, a propósito:** `ejecutarDdlEsquema` (Flyway no es transaccional por
naturaleza — ver ADR 001) y la llamada HTTP a Supabase Auth (un sistema externo no participa de un rollback
de base de datos). El `catch` externo que compensa (elimina usuario Supabase + `DROP SCHEMA`) sigue
funcionando igual: si el bloque transaccional falla, ambas escrituras se revierten atómicamente antes de
llegar ahí.

## Consecuencias generales

- Docker pasa a ser requisito para correr `./mvnw test` (antes no lo era, porque el suite tocaba Supabase
  real).
- La infraestructura de Testcontainers que trae C1 deja el terreno preparado para tests de integración
  baratos a futuro (por ejemplo, para verificar C3 o C7 con una base real en vez de mocks).
- `GET /api/ingresos` es un breaking change sin ruta de migración para clientes existentes — cualquier
  consumidor externo de ese endpoint necesita actualizarse.

## Verificación realizada

1. **C1:** `.env.properties` renombrado temporalmente, `./mvnw test` pasa; log de Flyway apunta a
   `jdbc:postgresql://localhost:<puerto>/test`, nunca a Supabase.
2. **C2:** con la app corriendo, `curl :8080/actuator/health` no expone datos de actuator en el puerto
   principal; `curl :9091/actuator/health` y `curl :9091/actuator/prometheus` responden 200 sin
   `Authorization`. (Primera corrida reveló el error de diseño corregido arriba: ambos devolvían 401 hasta
   agregar `permitAll()` explícito.)
3. **C3:** verificado por code review — Hibernate agrega `and version = ?` automáticamente al flush dentro
   de las transacciones existentes de `InventarioServiceImpl`; no requirió cambios en esa clase. Test de
   concurrencia con dos transacciones sobre la misma fila queda como pendiente (ver abajo).
4. **C4:** `./mvnw test` detectó en caliente que faltaba `spring-boot-starter-restclient` (el contexto no
   arrancaba sin él); una vez agregado, el suite completo pasa con `RestClient.Builder` inyectado en ambos
   clientes.
5. **C5/C6:** con la app corriendo, `curl :8080/api/entregas?page=-1` y
   `curl :8080/api/ingresos?page=-1` sin credenciales devuelven 401 (la capa de seguridad de negocio no
   se rompió). La validación de rango en sí (`@Min`/`@Max` → 400) no se probó en caliente con JWT real de
   admin — queda como pendiente, ver abajo.
6. **C7:** verificado por code review; no se montó un test que fuerce el fallo del segundo `INSERT` (queda
   como pendiente).
7. Suite completo (`./mvnw test`) verde tras cada corrección; `./mvnw compile` limpio.

## Pendiente

- **Impacto en producción durante la verificación de C2:** para probar el puerto de gestión en caliente fue
  necesario correr `./mvnw spring-boot:run`, que usa las credenciales reales de `.env.properties`. Esto
  aplicó la migración `V2` (agregar columna `version` a `lineas_inventario`) contra el Supabase real
  (`empresa_demo`), fuera del flujo de test aislado que C1 establece. El cambio es no destructivo (columna
  nueva con default, sin pérdida de datos) y es la migración que de todas formas había que aplicar para
  ship-ear C3, pero se aplicó sin confirmación previa del equipo — a diferencia de lo que C1 buscaba evitar
  exactamente. Para el próximo pase de verificación en caliente, usar `RECYOPS_MIGRAR_AL_ARRANCAR=false` o
  una base de gestión separada.
- **Validación de `@Min`/`@Max` (C5/C6) sin probar con un JWT de admin real** — solo se confirmó que la capa
  de seguridad sigue exigiendo autenticación; la validación de rango en sí depende de pruebas manuales o de
  un test de integración futuro con Testcontainers + un JWT de prueba.
- **Tests de integración para C3 (bloqueo optimista) y C7 (rollback transaccional)** no se escribieron en
  este pase; la infraestructura de Testcontainers que deja C1 los vuelve baratos de agregar después.
- **Bug preexistente descubierto, fuera de alcance:** cualquier ruta no mapeada (ej. `/actuator/health` en
  el puerto principal tras moverlo a `9091`) devuelve 500 en vez de 404, porque el
  `@ExceptionHandler(Exception.class)` catch-all de `ManejadorGlobalExcepciones` no distingue
  `NoResourceFoundException`. No es parte de C1-C7; se deja anotado para un pase futuro.
- **Puerto de gestión no exposible en producción tal cual:** si algún día se necesita que un Prometheus
  externo (fuera del host) scrapee producción, el puerto 9091 no está pensado para eso — habría que resolver
  acceso de red o un mecanismo de autenticación dedicado en ese escenario, no cubierto aquí.
