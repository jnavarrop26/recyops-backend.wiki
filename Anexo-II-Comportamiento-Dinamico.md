# Anexo II · Comportamiento dinámico

## 2.2.3. Composición: Comportamiento Dinámico

Esta sección describe el comportamiento del sistema durante su ejecución, mostrando cómo interactúan los componentes y cómo fluyen los procesos.

### Diagrama de Actividad

El diagrama general presenta el flujo principal de RecyOps: el rol del JWT determina qué puede hacer cada usuario; los ingresos y las entregas alimentan el inventario por bodega y material; los ajustes y mermas corrigen diferencias físicas; y el despacho de entregas descuenta existencias.

```mermaid
flowchart TD
    I([Inicio]) --> L["Usuario inicia sesión<br/>(Supabase Auth vía /api/auth/login)"]
    L --> R{"¿Rol en el JWT?"}
    R -->|SUPERADMIN| P["Provisionar empresa<br/>(esquema + Flyway + admin)"] --> F([Fin])
    R -->|OPERARIO| O["Registrar ingreso de material<br/>y avanzar tareas propias"]
    R -->|ADMIN| A["Gestionar catálogos: bodegas,<br/>materiales, proveedores, convenios, usuarios"]
    O --> ING["Ingreso registrado<br/>→ entrada de inventario"]
    A --> ENT["Registrar entrega bajo convenio<br/>→ entrada de inventario"]
    A --> ING
    ING --> INV["Inventario por bodega y material<br/>(ledger de movimientos)"]
    ENT --> INV
    INV --> AJ{"¿Diferencia física?"}
    AJ -->|Sí| AM["Ajuste o merma con motivo"] --> INV
    AJ -->|No| DES["Despachar entrega<br/>→ salida de inventario"]
    DES --> DASH["Dashboard, recibos PDF<br/>y exportación a Excel"]
    DASH --> F
```

*Figura 12: Actividad: flujo general*

El registro de ingreso es el punto de entrada del material que trae un cliente o reciclador a la báscula. El servidor calcula el peso neto y los subtotales de cada línea, recalcula los totales ignorando los que envía el cliente y, en la misma transacción, registra la entrada de inventario de cada línea en la bodega destino. Si falla el inventario, el ingreso tampoco se guarda.

```mermaid
flowchart TD
    I([Inicio]) --> D["Capturar cliente, cédula, placa,<br/>bodega destino y líneas de material"]
    D --> V{"¿Bodega y material<br/>informados?"}
    V -->|No| E1["400 Bad Request"] --> F([Fin])
    V -->|Sí| L["Por cada línea: pesoNeto = max(0, bruto − tara)"]
    L --> P{"¿Precio por kilo<br/>explícito o precio base?"}
    P -->|Ninguno| E2["400 ReglaNegocio"] --> F
    P -->|Sí| S["subtotal = pesoNeto × precioKilo"]
    S --> T["Servidor recalcula pesoNetoTotal y total<br/>(ignora totales del cliente)"]
    T --> G["Guardar ingreso en estado POR_CLASIFICAR / POR_PAGAR"]
    G --> INV["registrarEntrada(bodega, material, pesoNeto, 'Ingreso #id')<br/>en la misma transacción"]
    INV --> LOG["Log TRANSACCIONES: INGRESO_REGISTRADO"]
    LOG --> R["201 Created + recibo imprimible en el frontend"] --> F
```

*Figura 13: Actividad: registro de ingreso de material*

Las entregas registran material recibido bajo un convenio comercial, con una o varias líneas de material y un trabajador responsable. El stock se suma al registrar la entrega y se descuenta al despacharla. Eliminar una entrega no despachada revierte su efecto en el inventario.

```mermaid
flowchart TD
    I([Inicio]) --> D["Seleccionar convenio, bodega,<br/>persona que entrega y líneas de material"]
    D --> V{"¿Datos obligatorios y<br/>pesos mayores a 0?"}
    V -->|No| E1["400 Bad Request"] --> F([Fin])
    V -->|Sí| C["Generar código ENT-000000<br/>totalKg = suma de líneas"]
    C --> R["Estado RECIBIDA<br/>registrarEntrada por cada línea"]
    R --> N{"Acción del administrador"}
    N -->|Avanzar estado| S{"¿Es el estado siguiente?"}
    S -->|No| E2["400 TransicionEstadoInvalida"] --> N
    S -->|Sí| X{"¿Nuevo estado DESPACHADA?"}
    X -->|No| N
    X -->|Sí| OUT["registrarSalida por cada línea<br/>referencia 'Despacho …'"] --> F
    N -->|Eliminar| DEL{"¿Está DESPACHADA?"}
    DEL -->|Sí| E3["400 ReglaNegocio"] --> N
    DEL -->|No| REV["registrarSalida como reversión<br/>y eliminar entrega"] --> F
    N -->|Descargar recibo| PDF["GET /recibo → PDF (PDFBox)"] --> N
```

*Figura 14: Actividad: gestión de entregas*

Todas las operaciones de inventario pasan por el mismo servicio, que actualiza la línea de la bodega y el material y deja un movimiento inmutable en el historial. El control de concurrencia es optimista: si dos transacciones modifican la misma línea, la segunda recibe un 409 y debe reintentar con datos frescos.

```mermaid
flowchart TD
    I([Solicitud de movimiento]) --> T{"Tipo de operación"}
    T -->|ENTRADA| B["Buscar línea bodega + material"]
    B --> BX{"¿Existe?"}
    BX -->|No| CR["Crear línea (mín = máx = 0)"] --> SUM
    BX -->|Sí| SUM["stockActual += cantidad"]
    T -->|SALIDA / MERMA| B2["Buscar línea existente"]
    B2 --> Q{"¿cantidad ≤ stockActual?"}
    Q -->|No| E1["400 StockInvalido"] --> FIN([Fin])
    Q -->|Sí| RES["stockActual −= cantidad"]
    T -->|AJUSTE| AJ["stockActual = cantidadNueva (≥ 0)<br/>motivo obligatorio"]
    SUM --> MOV
    RES --> MOV
    AJ --> MOV["Registrar MovimientoInventario<br/>anterior, nueva, referencia, usuario"]
    MOV --> VER{"Flush con @Version<br/>¿versión vigente?"}
    VER -->|No| E2["409 Conflict<br/>el cliente reintenta con datos frescos"] --> FIN
    VER -->|Sí| OK["Commit"] --> FIN
```

*Figura 15: Actividad: movimientos de inventario*

El provisionamiento de una empresa crea su esquema, aplica todas las migraciones, crea su administrador en Supabase y la registra en el directorio `public.empresas`. Como Supabase y el DDL de Flyway no participan en la transacción de base de datos, un fallo dispara una compensación explícita.

```mermaid
flowchart TD
    I([POST /api/platform/empresas]) --> V{"¿Nombre de esquema cumple<br/>^[a-z][a-z0-9_]{0,62}$?"}
    V -->|No| E1["400 SchemaInvalido"] --> F([Fin])
    V -->|Sí| U{"¿NIT y esquema únicos?"}
    U -->|No| E2["409 EmpresaYaExiste"] --> F
    U -->|Sí| M["MigradorEsquemas: crear esquema y<br/>aplicar Flyway V1..Vn"]
    M --> S["Crear usuario ADMIN en Supabase<br/>app_metadata: rol, empresa_schema"]
    S --> TX["TransactionTemplate:<br/>perfil admin en esquema + fila en public.empresas"]
    TX --> OK{"¿Todo exitoso?"}
    OK -->|Sí| L["Log EMPRESA_PROVISIONADA → 201"] --> F
    OK -->|No| C["Compensación: eliminar usuario Supabase<br/>y DROP SCHEMA … CASCADE"] --> E3["Error propagado"] --> F
```

*Figura 16: Actividad: provisionamiento de una empresa*

Las tareas asignan trabajo a los operarios. Un operario solo puede avanzar sus propias tareas un paso a la vez y nunca pasarlas a revisión; el administrador puede fijar cualquier estado.

```mermaid
flowchart TD
    I([Cambio de estado de tarea]) --> A{"¿Es ADMIN?"}
    A -->|Sí| LIB["Asigna cualquier estado"] --> C
    A -->|No| P{"¿La tarea es suya?<br/>(sub del JWT = asignado)"}
    P -->|No| E1["403 TareaAjena"] --> F([Fin])
    P -->|Sí| S{"¿Es el paso siguiente<br/>y distinto de REVISION?"}
    S -->|No| E2["400 TransicionTareaInvalida"] --> F
    S -->|Sí| C{"¿Nuevo estado COMPLETADA?"}
    C -->|Sí| FC["Fijar fechaCompletada"] --> G
    C -->|No| G["Guardar y registrar TAREA_ESTADO_CAMBIADO"] --> F
```

*Figura 17: Actividad: cambio de estado de una tarea*

### Diagrama de Secuencia

Los diagramas de secuencia muestran las interacciones entre objetos en orden temporal para los tres flujos más representativos: una petición autenticada de negocio, el inicio de sesión y el provisionamiento de una empresa.

```mermaid
sequenceDiagram
    autonumber
    actor U as Operario
    participant FE as Frontend SPA
    participant RL as FiltroRateLimit
    participant JWT as Resource Server (JWKS)
    participant TEN as FiltroEsquemaEmpresa
    participant C as IngresoController
    participant S as IngresoServiceImpl
    participant I as InventarioService
    participant DB as PostgreSQL (esquema empresa)
    U->>FE: Diligencia formulario de ingreso
    FE->>RL: POST /api/ingresos (Bearer JWT)
    RL->>JWT: dentro del límite por IP
    JWT->>JWT: valida firma ES256 y expiración
    JWT->>TEN: Authentication con ROLE_OPERARIO
    TEN->>TEN: empresa_schema → ContextoEmpresa + MDC
    TEN->>C: petición autenticada
    C->>S: registrar(CuerpoIngreso) @Valid
    S->>DB: SET search_path + INSERT ingreso y detalles
    loop por cada detalle
        S->>I: registrarEntrada(bodega, material, pesoNeto)
        I->>DB: UPDATE línea (version) + INSERT movimiento
    end
    S-->>C: RespuestaIngreso
    C-->>FE: 201 Created
    TEN->>TEN: limpia ThreadLocal y MDC (finally)
```

*Figura 18: Secuencia: registro de ingreso con resolución de empresa*

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant FE as Frontend SPA
    participant A as AuthController / AuthServiceImpl
    participant SB as Supabase Auth (GoTrue)
    U->>FE: usuario y contraseña
    FE->>A: POST /api/auth/login
    A->>SB: POST /auth/v1/token?grant_type=password
    alt credenciales válidas
        SB-->>A: access_token (ES256) + refresh_token
        A-->>FE: RespuestaLogin(token, refreshToken, rol, nombreCompleto)
    else inválidas
        SB-->>A: 400
        A-->>FE: 401 CredencialesInvalidas
    end
    Note over FE,A: Al expirar el token, Axios llama POST /api/auth/refresh y reintenta
```

*Figura 19: Secuencia: inicio de sesión delegado a Supabase Auth*

```mermaid
sequenceDiagram
    autonumber
    actor SA as Superadministrador
    participant C as PlataformaController
    participant S as PlataformaServiceImpl
    participant M as MigradorEsquemas (DataSource propio)
    participant SB as Supabase Admin API
    participant DB as PostgreSQL
    SA->>C: POST /api/platform/empresas
    C->>S: provisionarEmpresa(cuerpo)
    S->>DB: validar NIT y esquema únicos (public.empresas)
    S->>M: migrarEsquemaEmpresa(schema)
    M->>DB: CREATE SCHEMA + Flyway V1..Vn
    S->>SB: crear usuario ADMIN (rol, empresa_schema)
    S->>DB: TransactionTemplate: INSERT usuario admin + INSERT empresa
    alt falla algún paso
        S->>SB: eliminar usuario creado
        S->>DB: DROP SCHEMA ... CASCADE
        S-->>C: excepción
    else éxito
        S-->>C: RespuestaEmpresa
        C-->>SA: 201 Created
    end
```

*Figura 20: Secuencia: provisionamiento de una empresa*

---

[← Anterior](Anexo-II-Estructura-Estatica.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Dependencias-e-Informacion.md)
