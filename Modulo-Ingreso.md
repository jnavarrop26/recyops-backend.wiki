# Módulo `ingreso`

Registro de material que trae un cliente/reciclador y se pesa en báscula. Es un módulo de facturación/pesaje **completamente aislado de `inventario`** — confirmado por grep, cero referencias a `InventarioService`/`InventarioRepository` en todo el paquete.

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

`CuerpoIngreso`: `cliente, cedula, bodegaDestino (texto libre), encargado, placaVehiculo, pesoNetoTotal, total, materiales[]`.

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/ingresos\n(operario o admin, sin restricción de rol)"] --> BUILD["construir IngresoMaterial\ncon totales del cuerpo"]
    BUILD --> HAS{"trae detalle de\nmateriales?"}
    HAS -->|"no"| SAVE
    HAS -->|"sí"| LOOP["por cada detalle:"]
    LOOP --> MID{"trae materialId?"}
    MID -->|"sí, no existe"| E1["MaterialNoEncontradoException (404)"]
    MID -->|"sí, existe / no trae"| CAT{"categoría resuelta\n(del material o texto libre)?"}
    CAT -->|"ninguna"| E2["ReglaNegocioException (400)\nfalta categoría"]
    CAT -->|"ok"| PRECIO{"precioKilo explícito\no del catálogo?"}
    PRECIO -->|"ninguno"| E3["ReglaNegocioException (400)\nfalta precio"]
    PRECIO -->|"ok"| CALC["pesoNeto = pesoBruto - tara (mín 0)\nsubtotal = pesoNeto * precioKilo"]
    CALC --> RECALC["recalcula pesoNetoTotal y total\nsumando TODOS los detalles\n(sobrescribe lo que venía en el cuerpo)"]
    RECALC --> SAVE["ingresoRepository.save()"]
    SAVE --> ISLA["FIN — sin ninguna llamada a InventarioService"]

    PAGO["PATCH /{id}/pago"] --> DUP{"estadoPago ya PAGADO\ncon el MISMO método?"}
    DUP -->|"sí"| E4["ReglaNegocioException (400)\n'ya fue pagado con...'"]
    DUP -->|"no"| SETPAGO["estado=PAGADO, actualiza método"]

    ESTADO["PATCH /{id}/estado"] --> FREE1["set directo, SIN validar secuencia\n(POR_CLASIFICAR/EN_BODEGA/DESPACHADO/RECHAZADO,\ncualquier valor es aceptado)"]
    PASO["PATCH /{id}/paso"] --> FREE2["set directo boolean"]

    style ISLA fill:#f4d4d4
    style FREE1 fill:#fde9c8
```

## Secuencia HTTP: registrar ingreso

```mermaid
sequenceDiagram
    participant C as Cliente (operario o admin)
    participant SEC as Filtros (authenticated, cualquier rol)
    participant IC as IngresoController
    participant IS as IngresoServiceImpl
    participant MR as MaterialRepository
    participant IR as IngresoMaterialRepository

    C->>SEC: POST /api/ingresos {cliente, materiales[...]}
    SEC->>IC: (autenticado, sin chequeo de rol)
    IC->>IS: registrar(cuerpo)
    loop por cada detalle de material
        IS->>MR: findById(materialId)
        alt no existe
            MR-->>IS: vacío
            IS-->>IC: throw MaterialNoEncontradoException
            IC-->>C: 404
        else existe
            MR-->>IS: Material (categoria, precioBase)
            IS->>IS: calcula pesoNeto, subtotal
        end
    end
    IS->>IS: recalcula pesoNetoTotal/total desde detalles
    IS->>IR: save(ingreso)
    IR-->>IS: IngresoMaterial persistido
    IS-->>IC: RespuestaIngreso
    IC-->>C: 201
    Note over IS: Ningún paso de este flujo toca InventarioService.
```

## Notas

- `EstadoIngreso` (`POR_CLASIFICAR, EN_BODEGA, DESPACHADO, RECHAZADO`) y `EstadoPago` (`POR_PAGAR, PAGADO`) **no tienen máquina de estados** — cualquier transición es aceptada por el PATCH correspondiente, a diferencia de `entrega` y `tarea`.
- `bodegaDestino` es texto libre en el DTO, no un `bodegaId` con FK validada — otra señal de que este módulo no está integrado con `bodega`/`inventario` a nivel de datos.
