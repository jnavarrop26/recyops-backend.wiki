# Módulo `material`

> [!WARNING]
> **Página parcialmente desactualizada.** El 22 de agosto de 2026 (`96fbb4c`) se eliminó la **subcategoría** del material (campo, opción de catálogo y endpoint `/api/materiales/subcategorias`). Las demás opciones (categoría, resina, color, empaque) siguen vigentes.

Catálogo de materiales reciclables, con jerarquía categoría → subcategoría → resina/color como opciones auxiliares (`OpcionCatalogo`). Es un módulo "hoja" en cuanto a lógica propia, pero **muy referenciado**: `entrega`, `ingreso` e `inventario` resuelven `materialId` contra él.

## Endpoints

| Método | Path | Rol | Request | Response |
|---|---|---|---|---|
| GET | `/api/materiales` | autenticado | query filtros | `RespuestaPagina<RespuestaMaterial>` |
| GET | `/api/materiales/categorias` | autenticado | — | `List<RespuestaOpcionCatalogo>` |
| GET | `/api/materiales/subcategorias` | **ADMIN** (no está en la excepción de lectura de `SecurityConfig`) | `?categoria=` | `List<RespuestaOpcionCatalogo>` |
| GET | `/api/materiales/resinas` | autenticado | — | `List<RespuestaOpcionCatalogo>` |
| GET | `/api/materiales/colores` | autenticado | — | `List<RespuestaOpcionCatalogo>` |
| POST | `/api/materiales` | ADMIN | `CuerpoMaterial` | `RespuestaMaterial` (201) |
| PUT | `/api/materiales/{id}` | ADMIN | `CuerpoMaterial` | `RespuestaMaterial` |
| PATCH | `/api/materiales/{id}` | ADMIN | `CuerpoCambioActivo{activo}` | `RespuestaMaterial` |

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/materiales"] --> APLICAR["aplicarCuerpo()"]
    APLICAR --> CATREQ{"categoriaCodigo\nresuelve en OpcionCatalogo?"}
    CATREQ -->|"no"| E1["OpcionCatalogoNoEncontradaException (400)"]
    CATREQ -->|"sí"| SUBCAT["subcategoria/resina/color:\nresolución opcional, null-safe"]
    SUBCAT --> SAVE["MaterialRepository.save()\nactivo=true (default)"]

    PATCH["PATCH /{id} (toggle)"] --> ACTIVO["setActivo(true/false)\n— boolean simple, sin enum de estado"]

    style E1 fill:#f4d4d4
```

## Secuencia HTTP: quién consume `material` desde otros módulos

```mermaid
sequenceDiagram
    participant ENT as EntregaServiceImpl
    participant ING as IngresoServiceImpl
    participant INV as InventarioServiceImpl
    participant MR as MaterialRepository

    ENT->>MR: findById(tipoMaterialId)
    Note over ENT: MaterialNoEncontradoException si no existe

    ING->>MR: findById(materialId) por cada detalle
    Note over ING: opcional — el detalle puede traer\ncategoría/precio en texto libre en vez de materialId

    INV->>MR: findById(tipoMaterialId)
    Note over INV: al crear línea o auto-crearla desde registrarEntrada
```

## Notas

- `subcategorias` es el único GET de catálogo que exige ADMIN — inconsistencia respecto a `categorias`/`resinas`/`colores`, que cualquier autenticado puede leer. Vale la pena confirmar si es intencional.
- `MaterialServiceImpl` no invoca ningún repositorio de otro módulo — la dirección de dependencia siempre es "los demás módulos leen `material`", nunca al revés.
