# Módulo `ingreso`

Registro de material que trae un cliente/reciclador y se pesa en báscula. Desde el 15 de agosto de 2026 (`e9bfdd4`) **alimenta el inventario**: cada material del ingreso registra una entrada de stock en la bodega destino, en la misma transacción.

Historias relacionadas: [HU-001 y HU-002](Historias-de-Usuario.md).

## Endpoints

| Método | Path | Rol | Request | Response |
|---|---|---|---|---|
| GET | `/api/ingresos` | ADMIN | query filtros | `RespuestaPagina<RespuestaIngreso>` |
| GET | `/api/ingresos/{id}` | ADMIN | — | `RespuestaIngreso` |
| GET | `/api/ingresos/uuid/{uuid}` | autenticado (cualquier rol) | — | `RespuestaIngreso` |
| POST | `/api/ingresos` | autenticado (cualquier rol) | `CuerpoIngreso` | `RespuestaIngreso` (201) |
| PATCH | `/api/ingresos/{id}/pago` | ADMIN | `CuerpoPago` | `RespuestaIngreso` |
| PATCH | `/api/ingresos/{id}/estado` | ADMIN | `?valor=EstadoIngreso` | `RespuestaIngreso` |
| PATCH | `/api/ingresos/{id}/paso` | ADMIN | `?valor=boolean` | `RespuestaIngreso` |

`CuerpoIngreso`: `cliente`, `cedula`, `bodegaDestinoId` (UUID, obligatorio), `encargado`, `placaVehiculo`, `pesoNetoTotal`, `total`, `materiales[]` (al menos uno).

`CuerpoDetalleIngreso`: `materialId` (obligatorio), `pesoBruto` (> 0), `tara` (≥ 0), `precioKilo` (opcional), `observaciones`.

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/ingresos\n(operario o admin)"] --> BOD{"existe bodegaDestinoId?"}
    BOD -->|"no"| E0["BodegaNoEncontradaException (404)"]
    BOD -->|"sí"| LOOP["por cada material:"]
    LOOP --> MID{"existe materialId?"}
    MID -->|"no"| E1["MaterialNoEncontradoException (404)"]
    MID -->|"sí"| PRECIO{"precioKilo explícito\no precio base del catálogo?"}
    PRECIO -->|"ninguno"| E3["ReglaNegocioException (400)\nfalta precio"]
    PRECIO -->|"ok"| CALC["pesoNeto = max(0, bruto - tara)\nsubtotal = pesoNeto * precioKilo"]
    CALC --> RECALC["recalcula pesoNetoTotal y total\nsumando los materiales\n(sobrescribe lo que venía en el cuerpo)"]
    RECALC --> SAVE["ingresoRepository.save()"]
    SAVE --> INV["★ InventarioService.registrarEntrada(\n  bodegaId, materialId, pesoNeto,\n  'Ingreso #'+id)\nuna entrada por material"]

    PAGO["PATCH /{id}/pago"] --> DUP{"ya PAGADO con\nel MISMO método?"}
    DUP -->|"sí"| E4["ReglaNegocioException (400)\n'ya fue pagado con...'"]
    DUP -->|"no"| SETPAGO["estadoPago = PAGADO,\nactualiza método"]

    ESTADO["PATCH /{id}/estado"] --> FREE1["set directo, sin validar secuencia"]
    PASO["PATCH /{id}/paso"] --> FREE2["set directo boolean"]

    style INV fill:#d4f4dd
    style FREE1 fill:#fde9c8
```

## Secuencia HTTP: registrar ingreso

```mermaid
sequenceDiagram
    participant C as Cliente (operario o admin)
    participant IC as IngresoController
    participant IS as IngresoServiceImpl
    participant BR as BodegaRepository
    participant MR as MaterialRepository
    participant IR as IngresoMaterialRepository
    participant INV as InventarioService

    C->>IC: POST /api/ingresos {bodegaDestinoId, materiales[...]}
    IC->>IS: registrar(cuerpo)
    IS->>BR: findById(bodegaDestinoId)
    loop por cada material
        IS->>MR: findById(materialId)
        MR-->>IS: Material (nombre, precioBase)
        IS->>IS: calcula pesoNeto y subtotal
    end
    IS->>IS: recalcula pesoNetoTotal y total
    IS->>IR: save(ingreso)
    loop por cada material guardado
        IS->>INV: registrarEntrada(bodegaId, materialId, pesoNeto, "Ingreso #id")
    end
    IS-->>IC: RespuestaIngreso
    IC-->>C: 201
    Note over IS,INV: Todo en una transacción: si falla el inventario, el ingreso no se guarda.
```

## Notas

- La categoría de cada detalle se toma del nombre del material del catálogo; ya no se acepta categoría en texto libre.
- `EstadoIngreso` (`POR_CLASIFICAR`, `EN_BODEGA`, `DESPACHADO`, `RECHAZADO`) y `EstadoPago` (`POR_PAGAR`, `PAGADO`) **no tienen máquina de estados**: el PATCH acepta cualquier valor, a diferencia de `entrega` y `tarea`.
- Cada operación queda en `transacciones.log` (`INGRESO_REGISTRADO`, `INGRESO_PAGADO`, `INGRESO_ESTADO_CAMBIADO`, `INGRESO_PASO_CAMBIADO`).
