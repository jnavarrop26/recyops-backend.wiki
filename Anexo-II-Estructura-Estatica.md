# Anexo II · Grupos de interés, contexto y estructura estática

## 2. Diseño

### 2.1. Preocupación de los Grupos de Interés

Los principales grupos de interés de RecyOps y sus preocupaciones son:

- **Operarios de báscula y bodega (rol `OPERARIO`):** registrar ingresos de material de forma rápida y sin errores de cálculo, y consultar y avanzar sus tareas asignadas.
- **Administradores de la empresa (rol `ADMIN`):** controlar inventario, bodegas, materiales, proveedores, convenios, entregas, pagos y equipo de trabajo; revisar logs y actividad.
- **Superadministrador de la plataforma (rol `SUPERADMIN`):** dar de alta nuevas empresas cliente sin intervención manual sobre la base de datos.
- **Desarrolladores:** una arquitectura modular, con convenciones uniformes, migraciones versionadas y pruebas que no toquen datos reales.
- **Dirección técnica:** aislamiento real de datos entre empresas, trazabilidad de las operaciones y observabilidad del servicio.

### 2.2. Puntos de Vista Seleccionados

#### 2.2.1. Contexto

RecyOps se usa desde un navegador a través de una aplicación web (SPA) que consume la API REST del backend. El backend delega la identidad en Supabase Auth: el inicio de sesión, la renovación de tokens y la recuperación de contraseña pasan por la API hacia el servicio GoTrue de Supabase, y cada petición posterior se autentica validando la firma del JWT contra las llaves públicas (JWKS) de Supabase. Los datos residen en PostgreSQL (alojado en Supabase), con un esquema por empresa. Prometheus recolecta métricas por un puerto de gestión separado y Grafana las visualiza. El sistema no se integra con básculas electrónicas, facturación electrónica ni pasarelas de pago: los pesos y pagos se registran manualmente.

```mermaid
flowchart LR
    OP(("Operario")) --> FE
    AD(("Administrador<br/>de empresa")) --> FE
    SA(("Superadministrador<br/>de plataforma")) --> FE
    FE["Frontend SPA<br/>React 18 + TypeScript"] -->|"HTTPS + Bearer JWT"| API["RecyOps API<br/>Spring Boot 4.1 / Java 21"]
    FE -->|"login / refresh (vía API)"| API
    API -->|"GoTrue REST<br/>token, recover, admin/users"| AUTH["Supabase Auth"]
    API -->|"JWKS (ES256)"| AUTH
    API -->|"JDBC + search_path"| PG[("PostgreSQL (Supabase)<br/>public + un esquema por empresa")]
    PROM["Prometheus"] -->|"scrape :9091/actuator/prometheus"| API
    GRAF["Grafana"] --> PROM
```

*Figura 1: Diagrama de contexto de RecyOps*

#### 2.2.2. Composición: Estructura Estática

Esta sección describe la composición interna del sistema mediante la representación de su estructura estática. Para ello, se utilizan diagramas basados en el estándar UML [(Object Management Group, 2017)](Anexo-II-Arquitectura.md#referencias), que permiten responder las siguientes interrogantes clave sobre la arquitectura del sistema:

- **¿Qué hace el sistema?** → Diagramas de Casos de Uso
- **¿Cómo se organiza?** → Diagrama de Componentes
- **¿Cómo se agrupan los componentes?** → Diagrama de Paquetes
- **¿Qué objetos lo componen?** → Diagrama de Clases

Estos diagramas proporcionan diferentes perspectivas complementarias que facilitan la comprensión integral de la arquitectura del sistema.

##### Diagrama de Casos de Uso

Los siguientes diagramas representan las funcionalidades principales del sistema desde la perspectiva del usuario.

**Cuadro 5:** Listado de Casos de Uso

| **ID** | **Nombre del Caso de Uso** |
|---|---|
| UC01 | Registrar Ingreso de Material |
| UC02 | Emitir Factura de Lotes |
| UC03 | Registrar y Controlar Procesamiento |
| UC04 | Gestionar Inventario Multietapa |
| UC05 | Generar y Exportar Reportes |
| UC06 | Administrar Accesos y Roles (RBAC) |
| UC07 | Gestionar Notificaciones y Alertas |

*Nota.* Para ver los casos de uso detallados, revisar la wiki del repositorio del proyecto en [**GitHub**](https://github.com/jnavarrop26/sicofar-k/wiki/casos-de-uso).

> Nota: al convertir este documento, el enlace anterior respondió 404 sin autenticación; no se pudo comprobar si la página sigue disponible.

![CU-001 Registrar Ingreso de Material](images/anexos/anexo-ii-cu-001-registrar-ingreso-material.png)

*Figura 2: CU-001 Registrar Ingreso de Material*

Este caso de uso gestiona el proceso completo de registro cuando ingresa material al sistema. Permite al operador de báscula capturar la información del proveedor o entregante, realizar el pesaje del vehículo (peso bruto y tara), calcular automáticamente el peso neto, y registrar todos los datos relevantes del lote en el sistema. El caso de uso incluye validaciones de integridad de datos, verificación de identidad del proveedor, y generación automática del identificador único de lote para garantizar la trazabilidad desde el origen. Este proceso es el punto de entrada fundamental para todo el flujo de materiales en el sistema.

![CU-002 Emitir Recibo](images/anexos/anexo-ii-cu-002-emitir-recibo.png)

*Figura 3: CU-002 Emitir Recibo*

Este caso de uso permite al personal administrativo generar recibos basados en los lotes de material procesados. El sistema calcula automáticamente el monto a registrar en el recibo considerando el peso neto procesado, las tarifas aplicables según el tipo de material y acuerdos comerciales con el proveedor. Incluye la generación del documento con todos los datos legales requeridos, y el registro de la transacción en el sistema contable. Este caso de uso asegura la correcta emisión del comprobante y mantiene la trazabilidad económica de cada lote procesado.

![CU-003 Controlar Material Procesado](images/anexos/anexo-ii-cu-003-controlar-material-procesado.png)

*Figura 4: CU-003 Controlar Material Procesado*

Este caso de uso gestiona el registro y seguimiento del material durante su procesamiento en las diferentes etapas de ingreso. Permite al operador de planta registrar las transformaciones del material, capturar pesos en cada etapa, calcular y registrar la merma (pérdida de peso), y actualizar el estado del lote conforme avanza en el proceso productivo. El sistema mantiene un historial completo de todas las operaciones realizadas sobre cada lote para garantizar trazabilidad total del proceso.

![CU-004 Gestionar Inventario MultiEtapa](images/anexos/anexo-ii-cu-004-gestionar-inventario-multietapa.png)

*Figura 5: CU-004 Gestionar Inventario MultiEtapa*

Este caso de uso proporciona funcionalidades para gestionar y consultar el inventario en sus múltiples etapas: materia prima sin procesar, material en proceso en diferentes fases, y producto terminado. Permite a los usuarios autorizados consultar. El sistema mantiene actualización en tiempo real de las cantidades, calcula automáticamente los valores de inventario.

![CU-005 Generar Reportes](images/anexos/anexo-ii-cu-005-generar-reportes.png)

*Figura 6: CU-005 Generar Reportes*

Este caso de uso permite a usuarios autorizados generar y exportar diversos tipos de reportes del sistema según sus necesidades de información. Los usuarios pueden seleccionar entre reportes predefinidos (inventario, facturación, merma, trazabilidad, etc.) o crear consultas personalizadas aplicando filtros por fecha, proveedor, tipo de material, etapa de proceso, entre otros. El sistema extrae y consolida información de múltiples fuentes, aplica cálculos y agregaciones necesarias, presenta los datos en formato tabular o gráfico, y permite la exportación en diferentes formatos (PDF, Excel, CSV) para análisis posterior o presentación a dirección.

![CU-006 Administrar Acceso y Roles (RBAC)](images/anexos/anexo-ii-cu-006-administrar-accesos-y-roles.png)

*Figura 7: CU-006 Administrar Acceso y Roles (RBAC)*

Este caso de uso implementa el control de acceso basado en roles (Role-Based Access Control) permitiendo al administrador del sistema gestionar usuarios, definir roles con permisos específicos, y asignar roles a los usuarios. El sistema controla qué funcionalidades puede acceder cada usuario según su rol (operador de báscula, operador de planta, administrador, supervisor, etc.), registra todas las acciones realizadas en un log de auditoría, y permite activar o desactivar cuentas de usuario. Este caso de uso es fundamental para mantener la seguridad del sistema, garantizar la segregación de funciones, y cumplir con requisitos de auditoría y trazabilidad de acciones.

![CU-007 Gestionar Notificaciones y Alertas](images/anexos/anexo-ii-cu-007-gestionar-notificaciones-y-alertas.png)

*Figura 8: CU-007 Gestionar Notificaciones y Alertas*

Este caso de uso gestiona el sistema de notificaciones y alertas automáticas del sistema. Permite configurar reglas de negocio que disparan notificaciones ante eventos específicos como: merma excesiva en procesamiento, niveles críticos de inventario, facturas pendientes, anomalías en registros de peso, intentos de acceso no autorizados, entre otros. Los usuarios autorizados pueden configurar destinatarios, canales de notificación (email, SMS, notificaciones en pantalla), y umbrales para cada tipo de alerta. El sistema registra historial de todas las notificaciones enviadas y permite consultar y gestionar alertas pendientes o resueltas.

##### Diagrama de Componentes

Cada petición atraviesa una cadena de filtros antes de llegar al módulo de negocio: limitación de tasa por IP, CORS, validación del JWT, reglas de autorización por ruta y, por último, la resolución de la empresa. Los repositorios no conocen la empresa: Hibernate obtiene el identificador del esquema desde `ResolutorEsquemaEmpresa` y `ProveedorConexionesPorEsquema` fija el `search_path` de la conexión. Las migraciones las ejecuta `MigradorEsquemas` con un `DataSource` propio, fuera del pool de la aplicación.

```mermaid
flowchart TD
    FE["Cliente SPA<br/>(Bearer JWT)"] --> RL
    subgraph SEG["Cadena de filtros"]
        RL["FiltroRateLimit<br/>120/min global · 10/min auth por IP"]
        CORS["CORS"]
        JWT["OAuth2 Resource Server<br/>valida ES256 contra JWKS Supabase"]
        AUTHZ["Reglas de autorización<br/>SecurityConfig por ruta y rol"]
        TEN["FiltroEsquemaEmpresa<br/>empresa_schema → ContextoEmpresa + MDC"]
        RL --> CORS --> JWT --> AUTHZ --> TEN
    end
    TEN --> CTRL
    subgraph APP["Módulos de dominio"]
        CTRL["Controladores REST<br/>DTO Cuerpo*/Respuesta*"] --> SVC["Servicios *ServiceImpl<br/>@Transactional"]
        SVC --> REPO["Repositorios Spring Data JPA"]
    end
    SVC -.-> ASP["AspectoLogTransaccional<br/>logger TRANSACCIONES"]
    CTRL -.-> MAN["ManejadorGlobalExcepciones<br/>ErrorApi"]
    REPO --> RES["ResolutorEsquemaEmpresa"] --> PROV["ProveedorConexionesPorEsquema<br/>SET search_path"]
    PROV --> PG[("PostgreSQL")]
    MIG["MigradorEsquemas<br/>Flyway por esquema"] --> PG
    SVC -.-> SUPA["ClienteSupabaseAdmin / AuthService<br/>RestClient (3s / 10s)"] --> EXT["Supabase Auth"]
```

*Figura 9: Diagrama de componentes del backend*

##### Diagrama de Paquetes

El código se organiza por dominio (arquitectura *screaming*): el paquete raíz `com.recyops.api` contiene un paquete por módulo de negocio, más los paquetes transversales. Todos los módulos de dominio repiten la misma estructura interna, lo que permite ubicar cualquier clase por convención.

```mermaid
flowchart LR
    ROOT["com.recyops.api"]
    ROOT --> INFRA["Transversal"]
    ROOT --> DOM["Dominio de negocio"]
    ROOT --> PLAT["Plataforma"]
    INFRA --> config["config<br/>SecurityConfig, CORS, rate limit"]
    INFRA --> comun["comun<br/>excepciones, ErrorApi, RespuestaPagina, AOP"]
    INFRA --> tenant["tenant<br/>ContextoEmpresa, filtro, Flyway"]
    INFRA --> auth["auth"]
    INFRA --> log["log"]
    PLAT --> platform["platform"]
    DOM --> bodega["bodega"]
    DOM --> material["material"]
    DOM --> proveedor["proveedor"]
    DOM --> convenio["convenio"]
    DOM --> ingreso["ingreso"]
    DOM --> entrega["entrega"]
    DOM --> inventario["inventario"]
    DOM --> tarea["tarea"]
    DOM --> usuario["usuario"]
    DOM --> dashboard["dashboard"]
    subgraph CAPAS["Estructura interna de cada módulo"]
        direction TB
        c1["controller"] --> c2["interfaces"] --> c3["service"] --> c4["repository"] --> c5["entity"]
        c6["dtos"] ~~~ c7["enums"] ~~~ c8["excepciones"]
    end
    DOM -.->|"cada módulo"| CAPAS
```

*Figura 10: Diagrama de paquetes*

**Cuadro 6:** Estructura interna de un módulo de dominio

| **Subpaquete** | **Responsabilidad** |
|---|---|
| `controller` | `@RestController`; solo mapea la entrada HTTP a DTOs y delega al servicio |
| `dtos` | `Cuerpo*` (petición, con Bean Validation) y `Respuesta*` (respuesta) |
| `entity` | Entidades JPA (Lombok `@Data`/`@Builder`) |
| `enums` | Enumeraciones del dominio (estados, tipos) |
| `excepciones` | Subclases de `ExcepcionRecyOps` con su estado HTTP |
| `interfaces` | Contrato del servicio |
| `repository` | Repositorios Spring Data JPA |
| `service` | `*ServiceImpl`: lógica de negocio y límites transaccionales |

##### Diagrama de Clases

El diagrama muestra las entidades de dominio del esquema de cada empresa y sus asociaciones. Las composiciones (rombo relleno) indican entidades que no existen sin su contenedor: las líneas de una entrega, los detalles de un ingreso, los movimientos de una línea de inventario y los avances de una tarea. La entidad `Empresa` vive en el esquema `public` y no aparece aquí.

```mermaid
classDiagram
    direction TB
    class Bodega {
        +UUID id
        +String nombre
        +String nit
        +TipoOrganizacion tipoOrganizacion
        +EstadoBodega estado
    }
    class Material {
        +UUID id
        +String nombre
        +UnidadMedida unidadMedida
        +UnidadEmpaque unidadEmpaque
        +BigDecimal precioBase
        +BigDecimal factorCalidad
        +BigDecimal umbralMerma
        +boolean activo
    }
    class OpcionCatalogo {
        +UUID id
        +TipoCatalogo tipo
        +String codigo
        +String nombre
    }
    class Proveedor {
        +UUID id
        +String nombre
        +String nit
        +EstadoProveedor estado
    }
    class Convenio {
        +UUID id
        +String codigo
        +TipoConvenio tipo
        +LocalDate fechaInicio
        +LocalDate fechaFin
        +BigDecimal valorTotal
        +EstadoConvenio estado
    }
    class Entrega {
        +UUID id
        +String codigo
        +BigDecimal totalKg
        +EstadoEntrega estado
        +LocalDateTime fechaRecepcion
    }
    class LineaEntrega {
        +UUID id
        +BigDecimal pesoKg
    }
    class IngresoMaterial {
        +Long id
        +UUID uuid
        +String cliente
        +BigDecimal pesoNetoTotal
        +BigDecimal total
        +EstadoIngreso estado
        +EstadoPago estadoPago
        +MetodoPago metodoPago
    }
    class DetalleIngreso {
        +BigDecimal pesoBruto
        +BigDecimal tara
        +BigDecimal pesoNeto
        +BigDecimal precioKilo
        +BigDecimal subtotal
    }
    class LineaInventario {
        +UUID id
        +BigDecimal stockActual
        +BigDecimal stockMinimo
        +BigDecimal stockMaximo
        +Long version
    }
    class MovimientoInventario {
        +TipoOperacion tipoOperacion
        +BigDecimal cantidad
        +BigDecimal cantidadAnterior
        +BigDecimal cantidadNueva
        +String referencia
    }
    class Usuario {
        +UUID id
        +String supabaseId
        +String username
        +String email
        +String cedula
        +EstadoUsuario estado
    }
    class Rol {
        +UUID id
        +String nombre
    }
    class Tarea {
        +UUID id
        +String titulo
        +Prioridad prioridad
        +EstadoTarea estado
        +LocalDate fechaLimite
    }
    class AvanceTarea {
        +BigDecimal cantidad
        +String descripcion
    }
    Material "*" --> "1" OpcionCatalogo : categoria
    Material "*" --> "0..1" OpcionCatalogo : resina / color
    Convenio "*" --> "0..1" Proveedor
    Convenio "*" --> "0..1" Bodega
    Entrega "*" --> "1" Convenio
    Entrega "*" --> "1" Bodega
    Entrega "*" --> "1" Usuario : personaEntrega
    Entrega "1" *-- "1..*" LineaEntrega
    LineaEntrega "*" --> "1" Material
    IngresoMaterial "*" --> "1" Bodega : destino
    IngresoMaterial "1" *-- "1..*" DetalleIngreso
    DetalleIngreso "*" --> "1" Material
    LineaInventario "*" --> "1" Bodega
    LineaInventario "*" --> "1" Material
    LineaInventario "1" *-- "*" MovimientoInventario
    Usuario "*" --> "1" Rol
    Usuario "*" --> "0..1" Bodega
    Tarea "*" --> "1" Usuario : asignado
    Tarea "*" --> "0..1" Bodega
    Tarea "1" *-- "*" AvanceTarea
```

*Figura 11: Diagrama de clases del dominio*

---

[← Anterior](Anexo-II-Introduccion.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Comportamiento-Dinamico.md)
