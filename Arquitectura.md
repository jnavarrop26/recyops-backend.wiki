# Arquitectura

Vista de punta a punta: cómo entra una petición HTTP, qué la intercepta antes de llegar al controller, cómo se resuelve el tenant, y cómo están organizados los módulos. Para el detalle de un módulo específico ve al índice en [Home](Home.md); para el porqué de una decisión concreta, a la sección de ADRs.

## Cadena de filtros — orden real por request

```mermaid
flowchart TD
    FE["Cliente / Frontend SPA\n(Bearer JWT)"] --> RL

    subgraph Filtros["Cadena de filtros — orden real por request"]
        RL["FiltroRateLimit\n@Order(HIGHEST_PRECEDENCE)\nsolo /api/**\nlímite global 120/min + auth 10/min por IP"]
        CORS["CORS\n(orígenes desde recyops.cors.origenes-permitidos)"]
        JWTV["oauth2ResourceServer.jwt()\nvalida firma/expiración contra JWKS Supabase (ES256)\nmapea app_metadata.rol → ROLE_X"]
        AUTHZ["AuthorizationFilter\nreglas hasRole/authenticated por path\n(SecurityConfig)"]
        TENANT["FiltroEsquemaEmpresa\nlee app_metadata.empresa_schema\nfija ContextoEmpresa (ThreadLocal) + MDC"]
    end

    RL -->|"429 si excede"| RL429["HTTP 429"]
    RL --> CORS --> JWTV -->|"401 si inválido/expirado"| JWTV401["HTTP 401"]
    JWTV --> AUTHZ -->|"403 si rol insuficiente"| AUTHZ403["HTTP 403"]
    AUTHZ --> TENANT -->|"401 si esquema-estricto y sin empresa_schema"| TENANT401["HTTP 401"]
    TENANT --> CTRL["Controller del módulo"]

    CTRL --> SVC["Service"]
    SVC --> REPO["Repository (Hibernate)"]
    REPO --> MTC["MultiTenantConnectionProvider\nSET search_path TO &lt;esquema&gt;\n(reset a public al liberar conexión)"]
    MTC --> PG[("PostgreSQL")]

    SVC -.->|"auth / platform / usuario"| SUPA["Supabase Auth (GoTrue)\nJWKS + Admin API (service_role)"]

    style RL429 fill:#f4d4d4
    style JWTV401 fill:#f4d4d4
    style AUTHZ403 fill:#f4d4d4
    style TENANT401 fill:#f4d4d4
```

Cada capa puede cortar la petición antes de que llegue al controller. En orden:

1. **`FiltroRateLimit`** (`@Order(HIGHEST_PRECEDENCE)`) — ventana fija de 1 minuto por IP, solo `/api/**`. Límite global (contención básica de abuso) + límite estricto adicional en `/api/auth/**` (anti fuerza bruta). La IP la resuelve `ResolutorIpCliente`, que solo confía en `X-Forwarded-For` si `recyops.rate-limit.confiar-en-proxy` está activo — en acceso directo usa la IP real del socket, que el cliente no puede falsificar.
2. **CORS** — orígenes permitidos vía `recyops.cors.origenes-permitidos`.
3. **`oauth2ResourceServer().jwt()`** — valida firma (ES256) y expiración contra el JWKS de Supabase; el `JwtAuthenticationConverter` custom mapea `app_metadata.rol` a `ROLE_ADMIN`/`ROLE_OPERARIO`.
4. **`AuthorizationFilter`** — reglas `hasRole(...)`/`authenticated()` por path, declaradas en `SecurityConfig`. Casi todos los módulos catálogo/admin exigen `ADMIN` aquí, no con `@PreAuthorize` en el controller (solo `Tarea`, `Ingreso` y `Plataforma` usan `@PreAuthorize` a nivel de método, para reglas más finas que una simple regla de URL).
5. **`FiltroEsquemaEmpresa`** — corre *después* de la autenticación. Lee `app_metadata.empresa_schema` del JWT y lo guarda en `ContextoEmpresa` (ThreadLocal) + MDC de logging. En producción (`recyops.esquema-estricto=true`) un JWT sin ese claim se rechaza con 401; en desarrollo cae a `empresa_demo`.

## Multi-tenancy: una empresa, un esquema de Postgres

Cada empresa cliente tiene su propio esquema de PostgreSQL (`empresa_demo`, `empresa_ecoverde`, ...) dentro del **mismo** proyecto Supabase — aislamiento por esquema, no por fila. El detalle completo del modelo de datos está en [Multi-tenant y esquema Supabase](Multi-tenant-Esquema-Supabase.md); aquí el mecanismo de enrutado:

1. **`FiltroEsquemaEmpresa`** (filtro de seguridad) fija `ContextoEmpresa` tras autenticar.
2. **`ResolutorEsquemaEmpresa`** — `CurrentTenantIdentifierResolver` de Hibernate, lee de `ContextoEmpresa`.
3. **`ProveedorConexionesPorEsquema`** — `MultiTenantConnectionProvider` de Hibernate, ejecuta `SET search_path` en cada conexión JDBC.

Las migraciones de esquema las gestiona Flyway, pero **no** vía la autoconfiguración de Spring Boot (`spring.flyway.enabled=false`, porque esa autoconfig solo migra un esquema). `MigradorEsquemas` corre Flyway una vez por tenant, así cada esquema lleva su propio `flyway_schema_history`. Por qué esta decisión — [ADR-001](ADR-001-Flyway-Migraciones-Multi-tenant.md).

## Autenticación y roles

Supabase Auth emite los JWT (firma ES256). El API es un resource server OAuth2 stateless — no hay sesión de servidor, cada request se autentica de nuevo con el bearer token. El rol viaja en `app_metadata.rol` (`ADMIN` / `OPERARIO`); `PlataformaController` exige un rol adicional, `SUPERADMIN`, para provisionar empresas nuevas.

`UsuarioAutenticado` (helper estático) expone `nombreCompleto()`, `supabaseId()`, `esAdmin()` a partir del `SecurityContext` — lo usan los services para lógica de autorización fina (p. ej. `TareaServiceImpl` decide si un operario puede tocar una tarea según si es la suya).

## Estructura de cada módulo

Los 14 módulos (`auth`, `bodega`, `convenio`, `dashboard`, `entrega`, `ingreso`, `inventario`, `log`, `material`, `proveedor`, `tarea`, `usuario`, más `platform` y `tenant` como infraestructura) siguen el mismo layout:

```
<modulo>/
  controller/   # @RestController, solo mapeo de entrada
  dtos/         # Cuerpo* (request), Respuesta* (response)
  entity/       # @Entity (Lombok @Data/@Builder)
  enums/
  excepciones/  # extienden ExcepcionRecyOps con el HttpStatus objetivo
  interfaces/   # interfaz del service
  repository/   # @Repository (Spring Data JPA)
  service/      # *ServiceImpl implements la interfaz
```

Código transversal vive en `comun/` y `config/`. Todos los identificadores de dominio, DTOs, nombres de excepción y comentarios están en español — convención del proyecto.

## Manejo de excepciones

`ExcepcionRecyOps` es la base abstracta de toda excepción de negocio — cada subclase fija su `HttpStatus` objetivo en el constructor. `ManejadorGlobalExcepciones` (`@RestControllerAdvice`) las captura todas y devuelve un `ErrorApi` uniforme. El stack trace completo va a `logs/errores.log`, nunca a la respuesta HTTP.

Además de `ExcepcionRecyOps`, hay handlers dedicados para los fallos de *entrada del cliente* que Spring lanza por su cuenta antes de llegar al controller: validación de body (`MethodArgumentNotValidException`), validación de `@RequestParam`/`@PathVariable` (`HandlerMethodValidationException` / `MethodValidationException` — dos rutas distintas según si el controlador tiene `@Validated` a nivel de clase, ver nota en [Testing y coverage](Testing-y-Coverage.md)), tipo inválido (`MethodArgumentTypeMismatchException`, p. ej. un enum que no existe), parámetro obligatorio faltante (`MissingServletRequestParameterException`) y conflicto de concurrencia optimista (`ObjectOptimisticLockingFailureException`, ver [ADR-002](ADR-002-Endurecimiento-Seguridad.md)).

## Logging

Log4j2 con LMAX Disruptor — logging asíncrono, el hilo de la petición nunca espera al disco. Tres archivos rotativos en `logs/`:

- `recyops-api.log` — INFO+ general
- `transacciones.log` — logger dedicado `TRANSACCIONES` para operaciones de negocio (aspecto AOP)
- `errores.log` — WARN+ con stack trace completo

Cada línea de log lleva los campos MDC `usuario` y `empresa` (los fija `FiltroEsquemaEmpresa`), así que cualquier incidente se puede filtrar por empresa afectada sin tocar código.

## Quién toca realmente el inventario

De los tres módulos que "mueven material" (`ingreso`, `entrega`, `convenio`), **solo `entrega` escribe en `inventario`**:

```mermaid
flowchart LR
    PROVEEDOR(("Proveedor externo")) -->|"entrega material"| ENTREGA_REG["Entrega.registrar()\nestado = RECIBIDA"]
    ENTREGA_REG -->|"registrarEntrada()"| INV_ENTRADA["Inventario +stock\nTipoOperacion.ENTRADA"]
    ENTREGA_REG --> EP["EN_PROCESO"] --> PR["PROCESADA"] --> DESP["DESPACHADA"]
    DESP -->|"registrarSalida()"| INV_SALIDA["Inventario -stock\nTipoOperacion.SALIDA"]
    ENTREGA_REG -.->|"eliminar() si no está DESPACHADA"| INV_REV["registrarSalida() reversión"]

    CLIENTE(("Cliente / reciclador\nwalk-in en báscula")) --> INGRESO_REG["Ingreso.registrar()"]
    INGRESO_REG -.->|"SIN llamada a InventarioService"| ISLA1["inventario"]

    CONVENIO_REG["Convenio.crear()\nCOMPRA / VENTA / INTERCAMBIO / SERVICIO"] -.->|"SIN llamada a InventarioService"| ISLA1

    INV_ENTRADA & INV_SALIDA --> LINEA["LineaInventario\nstockActual / Minimo / Maximo\n@Version (bloqueo optimista)"]
    ADMIN(("Admin")) -->|"POST /ajuste"| AJUSTE["registrarAjuste (AJUSTE)"] --> LINEA
    ADMIN -->|"POST /merma"| MERMA["registrarMerma (MERMA)"] --> LINEA

    style ISLA1 fill:#f4d4d4,stroke:#b33
    style INGRESO_REG fill:#fde9c8
    style CONVENIO_REG fill:#fde9c8
```

- `Entrega.registrar()` → `InventarioService.registrarEntrada()` al quedar en estado `RECIBIDA` (no al despachar).
- `Entrega.cambiarEstado(DESPACHADA)` → `InventarioService.registrarSalida()`.
- `Entrega.eliminar()` → `InventarioService.registrarSalida()` como reversión (si no está `DESPACHADA`).

`ingreso` (material que trae un cliente/reciclador y se pesa) y `convenio` (contratos de compra/venta/intercambio) **nunca invocan `InventarioService`** — son islas de datos administrativos sin efecto de stock. Esto explica por qué el módulo de Inventario se siente desconectado del resto de la operación: a nivel de backend, ya lo está.

## Convenciones de los diagramas por módulo

- `-->` : llamada/flujo síncrono directo.
- `-.->` : ausencia de relación (resaltada explícitamente) o dependencia débil/indirecta.
- Rombos `{}` en los flowcharts: puntos de decisión de negocio (validaciones, excepciones).
- Relleno rojo (`#f4d4d4`): rutas de error / islas sin conexión.
- Relleno naranja (`#fde9c8`): puntos de atención (comportamiento que puede sorprender).
