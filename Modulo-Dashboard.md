# Módulo `dashboard`

Puramente agregador de solo lectura (`@Transactional(readOnly = true)` de clase). No tiene entidades ni repositorio propio: cruza **5 repositorios de 4 módulos distintos** en cada request. No escribe nada.

## Endpoints

| Método | Path | Rol | Query params | Response |
|---|---|---|---|---|
| GET | `/api/dashboard/resumen` | autenticado (cualquier rol) | — | `RespuestaResumenDashboard{totalBodegas,bodegasActivas,totalProveedores,entregasHoy,lineasBajoMinimo}` |
| GET | `/api/dashboard/actividad` | autenticado | `dias` (1–90, default 7) | `List<RespuestaActividadDia>{fecha,ingresos,pesoIngresadoKg,valorIngresos,entregas,pesoRecibidoKg}` |

## Flujo de negocio

```mermaid
flowchart TD
    RESUMEN["GET /api/dashboard/resumen"] --> R1["bodegaRepository.count()"]
    RESUMEN --> R2["bodegaRepository.countByEstado(ACTIVA)"]
    RESUMEN --> R3["proveedorRepository.count()"]
    RESUMEN --> R4["entregaRepository.countByFechaRecepcionBetween(hoy)"]
    RESUMEN --> R5["lineaInventarioRepository.contarBajoMinimo()"]
    R1 & R2 & R3 & R4 & R5 --> OUT1["RespuestaResumenDashboard"]

    ACT["GET /api/dashboard/actividad?dias=N"] --> DESDE["desde = hoy - (N-1) días"]
    DESDE --> A1["ingresoRepository.resumenDiario(desde)\n(proyección nativa)"]
    DESDE --> A2["entregaRepository.resumenDiario(desde)\n(proyección nativa)"]
    A1 --> IDX["indexarPorFecha() ambas listas"]
    A2 --> IDX
    IDX --> LOOP["por cada día en el rango:\n¿hay datos? usa los datos : rellena con ceros"]
    LOOP --> OUT2["List&lt;RespuestaActividadDia&gt;\n(serie continua sin huecos)"]

    style LOOP fill:#fde9c8
```

## Secuencia HTTP

```mermaid
sequenceDiagram
    participant C as Cliente (cualquier rol autenticado)
    participant DC as DashboardController
    participant DS as DashboardServiceImpl
    participant BR as BodegaRepository
    participant PR as ProveedorRepository
    participant ER as EntregaRepository
    participant LIR as LineaInventarioRepository
    participant IR as IngresoMaterialRepository

    C->>DC: GET /api/dashboard/resumen
    DC->>DS: resumen()
    par 5 consultas independientes
        DS->>BR: count() / countByEstado(ACTIVA)
        DS->>PR: count()
        DS->>ER: countByFechaRecepcionBetween(hoy)
        DS->>LIR: contarBajoMinimo()
    end
    DS-->>DC: RespuestaResumenDashboard
    DC-->>C: 200

    C->>DC: GET /api/dashboard/actividad?dias=7
    DC->>DS: actividadDiaria(7)
    DS->>IR: resumenDiario(desde)
    DS->>ER: resumenDiario(desde)
    DS->>DS: construye serie de 7 días, rellena huecos con ceros
    DS-->>DC: List&lt;RespuestaActividadDia&gt;
    DC-->>C: 200
```

## Notas

- `lineasBajoMinimo` en `/resumen` es el único punto donde el dashboard expone una señal de inventario — pero solo un conteo agregado, sin detalle de qué material/bodega está bajo mínimo (para eso hay que ir al módulo `inventario` directamente).
- Es el único módulo, junto con `platform`, que depende de repositorios de otros módulos sin pasar por sus respectivos Services.
