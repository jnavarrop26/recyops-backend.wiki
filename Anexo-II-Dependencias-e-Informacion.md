# Anexo II · Dependencias, información y patrones

## 2.2.4. Dependencias

El backend se construye con Spring Boot 4.1.0 sobre Java 21, con coordenadas Maven `com.recyops:recyops-api:0.1.0`. Todos los starters excluyen el logging por defecto (Logback) para usar Log4j2. La Tabla 7 resume las dependencias.

**Cuadro 7:** Dependencias del backend

| **Dependencia** | **Uso** |
|---|---|
| `spring-boot-starter-webmvc` | API REST sobre Tomcat embebido |
| `spring-boot-starter-data-jpa` | Persistencia con Hibernate y HikariCP; multi-tenancy por esquema |
| `spring-boot-starter-security` y `oauth2-resource-server` | Validación de JWT ES256 de Supabase y reglas por rol |
| `spring-boot-starter-validation` | Bean Validation en DTOs y parámetros |
| `spring-boot-starter-restclient` | `RestClient.Builder` con timeouts para Supabase (en Boot 4.1 es un starter aparte, ADR-002) |
| `spring-boot-starter-actuator` y `micrometer-registry-prometheus` | Salud y métricas en el puerto de gestión |
| `spring-boot-starter-log4j2` y `com.lmax:disruptor` 4.0.0 | Logging asíncrono |
| `aspectjweaver` | Aspecto de log de transacciones de negocio |
| `flyway-core` y `flyway-database-postgresql` | Migraciones por esquema (ADR-001) |
| `postgresql` | Driver JDBC |
| `org.apache.pdfbox:pdfbox` 3.0.8 | Recibo PDF de entregas |
| `lombok` | Generación de getters, setters, builders y constructores |
| `spring-boot-devtools` | Recarga en desarrollo (opcional, fuera del JAR) |
| Starters de test, `spring-security-test`, Testcontainers (`postgresql`) | Pruebas unitarias con Mockito y de integración con PostgreSQL real en Docker |

La construcción usa Maven Wrapper. Los plugins configurados son `spring-boot-maven-plugin` (JAR ejecutable), `maven-compiler-plugin` (procesadores de Lombok y de metadatos de configuración), `maven-failsafe-plugin` (pruebas `*IT`) y `jacoco-maven-plugin` (cobertura). El frontend es un repositorio separado con React 18.3, TypeScript, Vite 6, Tailwind CSS 4, Axios, React Hook Form con Zod, Recharts, jsPDF y SheetJS (`xlsx`).

## 2.2.5. Información

RecyOps es una plataforma web multiempresa para la gestión operativa de empresas de reciclaje: registro de ingresos de material en báscula, inventario por bodega y material, entregas bajo convenios comerciales, catálogos de bodegas, materiales y proveedores, tareas del personal y un tablero de actividad. El código se distribuye en dos repositorios: `recyops-backend` y `recyops` (frontend) [(Navarro et al., 2026)](Anexo-II-Arquitectura.md#referencias).

La información se organiza en dos niveles de PostgreSQL:

- **Esquema `public`:** solo contiene el directorio de empresas (`empresas`: nombre, NIT único, nombre de esquema único, estado y fecha de creación).
- **Un esquema por empresa** (por ejemplo `empresa_demo`): contiene todas las tablas operativas de esa empresa. No existe una columna `empresa_id`; el aislamiento lo da el `search_path` de la conexión.

**Cuadro 8:** Tablas del esquema de cada empresa

| **Tabla (esquema de empresa)** | **Contenido** |
|---|---|
| `roles`, `usuarios` | Roles ADMIN y OPERARIO; trabajadores vinculados a su usuario de Supabase (`supabase_id`), con username, email y cédula únicos |
| `bodegas` | Bodegas propias, aliadas o tercerizadas, con ubicación y estado |
| `opciones_catalogo`, `materiales` | Catálogo de categorías, resinas y colores; materiales con unidad, empaque, precio base, factor de calidad y umbral de merma |
| `proveedores`, `convenios` | Proveedores y convenios de compra, venta, intercambio o servicio (código `CNV-000000` por secuencia) |
| `entregas`, `detalle_entregas` | Entregas bajo convenio (código `ENT-000000`) y sus líneas de material |
| `ingresos_material`, `detalles_ingreso` | Ingresos de báscula con pago, estado y líneas con peso bruto, tara, neto, precio y subtotal |
| `lineas_inventario`, `movimientos_inventario` | Stock por bodega y material (única por par, con columna `version`) y su historial de movimientos |
| `tareas`, `avances_tarea` | Tareas asignadas y su bitácora de avances |
| `flyway_schema_history` | Versión de migraciones aplicada a ese esquema |

Los estados y tipos se modelan como enumeraciones de Java persistidas como texto y protegidas con restricciones `CHECK` en la base de datos. La evolución del esquema está versionada con Flyway (Tabla 9).

**Cuadro 9:** Migraciones del esquema de empresa

| **Versión** | **Cambio (carpeta `db/migration/tenant`)** |
|---|---|
| V1 | Esquema base consolidado (reemplaza las migraciones manuales históricas) |
| V2 | Columna `version` en `lineas_inventario` para bloqueo optimista |
| V3 | Llave foránea `bodega_destino_id` en ingresos |
| V4 | Elimina la subcategoría de materiales |
| V5 | Elimina la calificación de proveedores |
| V6 | Cédula única en usuarios |
| V7 | Entregas con convenio, persona que entrega, total en kg y tabla `detalle_entregas` (con migración de datos existentes) |

La trazabilidad se apoya en tres mecanismos: el historial inmutable de movimientos de inventario (cantidad anterior, nueva, referencia y usuario), la bitácora de avances de las tareas y el log dedicado `TRANSACCIONES`, que registra cada operación de negocio con usuario, empresa, duración y resultado.

## 2.2.6. Patrones

El sistema aplica los siguientes patrones de arquitectura y diseño:

- **Monolito modular por dominio con capas internas.** Cada módulo separa controlador, servicio y repositorio; los módulos se comunican a través de las interfaces de servicio (por ejemplo, `IngresoServiceImpl` y `EntregaServiceImpl` usan `InventarioService`).
- **Multi-tenancy por esquema.** `CurrentTenantIdentifierResolver` y `MultiTenantConnectionProvider` de Hibernate, alimentados por un `ThreadLocal` (`ContextoEmpresa`) que llena un filtro.
- **Cadena de filtros** de Spring Security: rate limit, validación de JWT, autorización y resolución de empresa.
- **Repository** con Spring Data JPA, consultas derivadas y consultas `@Query` con `countQuery` para paginación.
- **DTO** con `record` de Java: las entidades nunca salen por la API. Las listas paginadas usan `RespuestaPagina<T>`.
- **Inyección de dependencias por constructor.**
- **Transacciones declarativas** (`@Transactional`, `readOnly` en consultas) y **programáticas** (`TransactionTemplate`) donde la autoinvocación anularía el proxy (ADR-002).
- **Bloqueo optimista** con `@Version` en `LineaInventario` (ADR-002).
- **Ledger / historial append-only** para movimientos de inventario y avances de tareas.
- **Compensación** ante fallos parciales con sistemas externos: si falla el guardado local, se elimina el usuario creado en Supabase; si falla el provisionamiento, además se elimina el esquema.
- **Aspecto (AOP)**: la anotación `@LogTransaccional` y `AspectoLogTransaccional` registran las operaciones de negocio sin mezclar logging con la lógica.
- **Manejador global de excepciones**: jerarquía `ExcepcionRecyOps` con estado HTTP propio y un único `@RestControllerAdvice`.
- **Builder** generado con Lombok.

---

[← Anterior](Anexo-II-Comportamiento-Dinamico.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Interfaz-y-Algoritmos.md)
