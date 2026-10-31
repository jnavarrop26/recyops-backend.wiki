# Módulo `entrega`

> [!WARNING]
> **Página parcialmente desactualizada.** El 22 de agosto de 2026 (`96fbb4c`) las entregas se rediseñaron: ya no apuntan a un proveedor ni a un solo material, sino a un **convenio** y a **varias líneas de material**. El cuerpo vigente es:
>
> `CuerpoEntrega { convenioId, bodegaId, personaEntregaId, fechaRecepcion?, lineas[] }` con `CuerpoLineaEntrega { tipoMaterialId, pesoKg > 0 }`.
>
> El inventario se mueve **una vez por cada línea** (entrada al recibir, salida al despachar o al eliminar). Los estados y sus reglas no cambiaron. Los diagramas de abajo aún muestran el contrato anterior (`proveedorId`, `tipoMaterialId`, `pesoKg`).

Recepción de material desde un **proveedor** registrado, con flujo de estados estrictamente lineal. Junto con `ingreso`, es uno de los dos módulos de negocio que escriben en `inventario` — en tres puntos exactos del código.

## Endpoints

Todo el path `/api/entregas/**` exige `ROLE_ADMIN` (regla de `SecurityConfig`, sin excepciones por método).

| Método | Path | Request | Response |
|---|---|---|---|
| GET | `/api/entregas` | query filtros | `RespuestaPagina<RespuestaEntrega>` |
| GET | `/api/entregas/{id}` | — | `RespuestaEntrega` |
| POST | `/api/entregas` | `CuerpoEntrega{proveedorId,bodegaId,tipoMaterialId,pesoKg,personaEntrega,fechaRecepcion?}` | `RespuestaEntrega` (201) |
| PATCH | `/api/entregas/{id}/estado` | `?valor=EstadoEntrega` | `RespuestaEntrega` |
| DELETE | `/api/entregas/{id}` | — | 204 |
| GET | `/api/entregas/{id}/recibo` | — | PDF inline |

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/entregas"] --> V1{"Proveedor existe?"}
    V1 -->|"no"| E1["ProveedorNoEncontradoException (404)"]
    V1 -->|"sí"| V2{"Bodega existe?"}
    V2 -->|"no"| E2["BodegaNoEncontradaException (404)"]
    V2 -->|"sí"| V3{"Material existe?"}
    V3 -->|"no"| E3["MaterialNoEncontradoException (404)"]
    V3 -->|"sí"| BUILD["codigo = ENT-%06d (secuencia SQL)\nestado = RECIBIDA (default)"]
    BUILD --> SAVE1["entregaRepository.save()"]
    SAVE1 --> INV_IN["★ InventarioService.registrarEntrada(\n  bodegaId, materialId, pesoKg, codigo)\nEL STOCK ENTRA YA, EN RECIBIDA —\nno espera a que se despache"]

    INV_IN --> RECIBIDA(("RECIBIDA"))
    RECIBIDA -->|"PATCH estado=EN_PROCESO"| PROC(("EN_PROCESO"))
    PROC -->|"PATCH estado=PROCESADA"| PROCE(("PROCESADA"))
    PROCE -->|"PATCH estado=DESPACHADA"| DESP(("DESPACHADA"))
    DESP --> INV_OUT["★ InventarioService.registrarSalida(\n  bodegaId, materialId, pesoKg,\n  'Despacho '+codigo)"]

    RECIBIDA & PROC & PROCE -.->|"PATCH estado con valor ≠ siguiente()"| E4["TransicionEstadoInvalidaException (400)\nsolo se permite avanzar 1 paso, sin saltos"]
    DESP -.->|"cualquier PATCH estado"| E4b["TransicionEstadoInvalidaException\n(DESPACHADA.siguiente() = null, terminal)"]

    RECIBIDA & PROC & PROCE -->|"DELETE"| DEL_OK["★ InventarioService.registrarSalida(\n  ..., 'Eliminacion '+codigo)\nrevierte incondicionalmente la entrada"]
    DEL_OK --> DELETED["entregaRepository.delete()"]
    DESP -.->|"DELETE"| E5["ReglaNegocioException (400)\n'ya fue despachada, no se puede eliminar'"]

    INV_OUT -.->|"si cantidad > stockActual"| E6["StockInvalidoException (400)\npropagada desde InventarioService"]

    style INV_IN fill:#fde9c8
    style INV_OUT fill:#fde9c8
    style DEL_OK fill:#fde9c8
    style E4 fill:#f4d4d4
    style E4b fill:#f4d4d4
    style E5 fill:#f4d4d4
    style E6 fill:#f4d4d4
```

## Secuencia HTTP: registrar entrega → despachar

```mermaid
sequenceDiagram
    participant C as Cliente (ADMIN)
    participant EC as EntregaController
    participant ES as EntregaServiceImpl
    participant PR as ProveedorRepository
    participant BR as BodegaRepository
    participant MR as MaterialRepository
    participant ER as EntregaRepository
    participant INV as InventarioService

    C->>EC: POST /api/entregas {proveedorId, bodegaId, tipoMaterialId, pesoKg}
    EC->>ES: registrar(cuerpo)
    ES->>PR: findById(proveedorId)
    ES->>BR: findById(bodegaId)
    ES->>MR: findById(tipoMaterialId)
    ES->>ES: codigo = "ENT-%06d" (siguienteConsecutivo)
    ES->>ER: save(entrega estado=RECIBIDA)
    ES->>INV: registrarEntrada(bodegaId, materialId, pesoKg, codigo)
    Note over INV: crea LineaInventario si no existe,<br/>stockActual += pesoKg, log ENTRADA
    ES-->>EC: RespuestaEntrega
    EC-->>C: 201

    C->>EC: PATCH /api/entregas/{id}/estado?valor=EN_PROCESO
    EC->>ES: cambiarEstado(id, EN_PROCESO)
    ES->>ES: valida EN_PROCESO == RECIBIDA.siguiente() ✓
    ES->>ER: save(estado=EN_PROCESO)
    ES-->>C: 200

    Note over C,EC: ... PROCESADA (mismo patrón) ...

    C->>EC: PATCH /api/entregas/{id}/estado?valor=DESPACHADA
    EC->>ES: cambiarEstado(id, DESPACHADA)
    ES->>ES: valida DESPACHADA == PROCESADA.siguiente() ✓
    ES->>INV: registrarSalida(bodegaId, materialId, pesoKg, "Despacho ENT-000042")
    alt pesoKg > stockActual
        INV-->>ES: throw StockInvalidoException
        ES-->>C: 400
    else stock suficiente
        INV-->>ES: ok, stockActual -= pesoKg
        ES->>ER: save(estado=DESPACHADA)
        ES-->>C: 200
    end
```

## Estados (`EstadoEntrega`)

Lineal y estricto, `siguiente() = values()[ordinal()+1]`:

```mermaid
stateDiagram-v2
    [*] --> RECIBIDA: POST (crea + registrarEntrada)
    RECIBIDA --> EN_PROCESO: PATCH estado
    EN_PROCESO --> PROCESADA: PATCH estado
    PROCESADA --> DESPACHADA: PATCH estado (+ registrarSalida)
    DESPACHADA --> [*]: terminal, no admite más PATCH
    RECIBIDA --> [*]: DELETE (revierte con registrarSalida)
    EN_PROCESO --> [*]: DELETE (revierte con registrarSalida)
    PROCESADA --> [*]: DELETE (revierte con registrarSalida)
```

## Notas

- El nombre "Entrega" es engañoso desde el frontend: es una **recepción** de material desde un proveedor (flujo de entrada), no una entrega/despacho al cliente final.
- `Ingreso` ≠ genera `Entrega`, ni viceversa — son flujos de captura de material completamente independientes que solo comparten catálogos (`Bodega`, `Material`).
