# Módulo `log`

Lectura de logs de archivo plano (no de base de datos). Único endpoint, protegido por `/api/admin/**` → `ROLE_ADMIN`. Depende implícitamente del formato que escribe logback usando el MDC que rellena `tenant/FiltroEsquemaEmpresa` (`usuario`, `empresa`).

## Endpoint

| Método | Path | Rol | Query params | Response |
|---|---|---|---|---|
| GET | `/api/admin/logs` | ADMIN | `archivo` (GENERAL\|TRANSACCIONES\|ERRORES, default GENERAL), `lineas` (1–1000, default 200) | `List<RespuestaLineaLog>` |

## Flujo de negocio

```mermaid
flowchart TD
    REQ["GET /api/admin/logs?archivo=X&lineas=N"] --> CLAMP["clamp lineas a [1,1000]"]
    CLAMP --> PATH["resolver ruta logs/&lt;archivo&gt;.log"]
    PATH --> EXISTS{"archivo existe?"}
    EXISTS -->|"no"| EMPTY["lista vacía\n(sin excepción)"]
    EXISTS -->|"sí"| TAIL["leerCola():\nlee solo últimos 512KB con RandomAccessFile\n(evita cargar archivos de 20MB completos)"]
    TAIL --> DISCARD["descarta primera línea\nsi quedó cortada por el seek"]
    DISCARD --> PARSE["parsea cada línea contra PATRON_LINEA\n(formato logback: fecha nivel [hilo] [usuario=x|empresa=y] logger - mensaje)"]
    PARSE --> MATCH{"línea matchea el patrón?"}
    MATCH -->|"sí"| NEW["nueva entrada de log"]
    MATCH -->|"no (ej. stack trace)"| APPEND["se acumula como 'detalle'\nde la entrada anterior"]
    NEW --> REVERSE["invierte orden\n(más reciente primero)"]
    APPEND --> REVERSE
    REVERSE --> TRUNC["recorta a 'lineas' resultados"]
    TRUNC --> OUT["List&lt;RespuestaLineaLog&gt;"]

    style EMPTY fill:#fde9c8
```

## Secuencia HTTP

```mermaid
sequenceDiagram
    participant C as Cliente (ADMIN)
    participant SEC as Filtros (rol ADMIN)
    participant LC as LogController
    participant LS as LogServiceImpl
    participant FS as Sistema de archivos (logs/)

    C->>SEC: GET /api/admin/logs?archivo=TRANSACCIONES&lineas=200
    SEC->>LC: (rol ADMIN verificado)
    LC->>LS: leer(TipoArchivoLog.TRANSACCIONES, 200)
    LS->>FS: RandomAccessFile.seek(tamaño - 512KB)
    FS-->>LS: últimos 512KB del archivo
    LS->>LS: parsea línea por línea (regex logback)
    LS->>LS: invierte orden + trunca a 200
    LS-->>LC: List&lt;RespuestaLineaLog&gt;
    LC-->>C: 200 JSON
```

## Notas

- El archivo `TRANSACCIONES` se alimenta del aspecto `AspectoLogTransaccional` (`@LogTransaccional`), usado en `platform.provisionarEmpresa`, `inventario.registrarAjuste/registrarMerma`, `tarea.cambiarEstado`, `usuario.registrarTrabajador/cambiarEstado` — registra `op, usuario, empresa, ms, ok`, **nunca argumentos ni retorno** (por seguridad).
- Si `FiltroEsquemaEmpresa` cambiara el formato del MDC, el parser de `LogServiceImpl` dejaría de matchear silenciosamente (líneas no reconocidas se tratan como continuación de la anterior) — acoplamiento implícito a vigilar si se toca el patrón de logback.
