# Módulo `proveedor`

Catálogo de proveedores y consulta de su historial de entregas (a través de sus convenios). La calificación por estrellas se eliminó el 22 de agosto de 2026 (`96fbb4c`). Todo el path exige `ROLE_ADMIN`.

## Endpoints

| Método | Path | Request | Response |
|---|---|---|---|
| GET | `/api/proveedores` | query: estado, nombre, page (≥ 0), size (1–100, por defecto 20) | `RespuestaPagina<RespuestaProveedor>` |
| POST | `/api/proveedores` | `CuerpoProveedor{nombre,nit,contacto,telefono,email,direccion}` | `RespuestaProveedor` (201) |
| PUT | `/api/proveedores/{id}` | `CuerpoProveedor` | `RespuestaProveedor` |
| PATCH | `/api/proveedores/{id}/estado` | `?valor=EstadoProveedor` | `RespuestaProveedor` |
| GET | `/api/proveedores/{id}/entregas` | — | `List<RespuestaEntregaProveedor>` |

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/proveedores"] --> SAVE["crea Proveedor\nestado=ACTIVO (default)"]
    PUT["PUT /{id}"] --> UPD["actualiza campos\n(NO toca estado)"]

    ESTADO["PATCH /{id}/estado"] --> FREE["set directo, SIN validar transición\n(ACTIVO/INACTIVO/BLOQUEADO)"]

    ENTREGAS["GET /{id}/entregas"] --> EXISTS{"proveedor existe?"}
    EXISTS -->|"no"| E2["ProveedorNoEncontradoException (404)"]
    EXISTS -->|"sí"| CROSS["★ EntregaRepository.findByConvenioProveedorIdOrderByFechaRecepcionDesc()\n(cross-module: entregas de los convenios del proveedor)"]

    style FREE fill:#fde9c8
    style CROSS fill:#fde9c8
    style E2 fill:#f4d4d4
```

## Secuencia HTTP: historial de entregas de un proveedor

```mermaid
sequenceDiagram
    participant C as Cliente (ADMIN)
    participant PC as ProveedorController
    participant PS as ProveedorServiceImpl
    participant PR as ProveedorRepository
    participant ER as EntregaRepository (módulo entrega)

    C->>PC: GET /api/proveedores/{id}/entregas
    PC->>PS: entregas(id)
    PS->>PR: findById(id)
    alt no existe
        PR-->>PS: vacío
        PS-->>C: 404 ProveedorNoEncontradoException
    else existe
        PS->>ER: findByConvenioProveedorIdOrderByFechaRecepcionDesc(id)
        ER-->>PS: List&lt;Entrega&gt;
        PS-->>PC: List&lt;RespuestaEntregaProveedor&gt;
        PC-->>C: 200
    end
```

## Notas

- `ProveedorServiceImpl` es el único servicio de este grupo de soporte que invoca directamente el repositorio de otro módulo de negocio (`EntregaRepository`) en vez de solo ser referenciado — dependencia inversa a la de `material`/`bodega`.
- `EstadoProveedor` (`ACTIVO, INACTIVO, BLOQUEADO`) no tiene máquina de transición: cualquier PATCH es aceptado.
