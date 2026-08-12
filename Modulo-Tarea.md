# Módulo `tarea`

Tareas asignadas a un trabajador, con bitácora de avances. Es el único módulo con **autorización de negocio dentro del service** (no solo por rol): un operario solo puede actuar sobre sus propias tareas asignadas, y con reglas de secuencia distintas a las de un admin. No es referenciado por ningún otro módulo (es una hoja).

## Endpoints

| Método | Path | Rol | Request | Response |
|---|---|---|---|---|
| GET | `/api/tareas` | `@PreAuthorize` ADMIN | query: estado, asignadoId, bodegaId | `RespuestaPagina<RespuestaTarea>` |
| GET | `/api/tareas/mias` | autenticado | — | `List<RespuestaTarea>` |
| POST | `/api/tareas` | ADMIN | `CuerpoTarea{titulo,asignadoId,bodegaId?,prioridad,fechaLimite?}` | `RespuestaTarea` (201) |
| PUT | `/api/tareas/{id}` | ADMIN | `CuerpoTarea` | `RespuestaTarea` |
| PATCH | `/api/tareas/{id}/estado` | autenticado (validado en service) | `?valor=EstadoTarea` | `RespuestaTarea` |
| GET | `/api/tareas/{id}/avances` | autenticado (validado en service) | — | `List<RespuestaAvance>` |
| POST | `/api/tareas/{id}/avances` | autenticado (validado en service) | `CuerpoAvance{cantidad?,descripcion}` | `RespuestaAvance` (201) |
| DELETE | `/api/tareas/{id}` | ADMIN | — | 204 |

## Estados (`EstadoTarea`)

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE: POST (asignadoId obligatorio)
    PENDIENTE --> EN_PROGRESO: operario o admin
    EN_PROGRESO --> COMPLETADA: operario o admin\n(fija fechaCompletada)
    COMPLETADA --> REVISION: SOLO admin\n(operario NO puede auto-pasar a REVISION)
    REVISION --> [*]: terminal — DELETE solo permitido aquí
    PENDIENTE --> CANCELADA: SOLO admin, en cualquier momento
    EN_PROGRESO --> CANCELADA: SOLO admin
    COMPLETADA --> CANCELADA: SOLO admin
    CANCELADA --> [*]: terminal
```

## Flujo de negocio

```mermaid
flowchart TD
    POST["POST /api/tareas (ADMIN)"] --> RES1{"asignadoId existe?"}
    RES1 -->|"no"| E1["UsuarioNoEncontradoException (404)"]
    RES1 -->|"sí"| RES2{"bodegaId (opcional) existe?"}
    RES2 -->|"no y viene"| E2["BodegaNoEncontradaException (404)"]
    RES2 -->|"ok"| SAVE["crea Tarea, estado=PENDIENTE\ncreadoPorNombre = usuario autenticado"]

    ESTADO["PATCH /{id}/estado?valor=X"] --> ROL{"usuario es ADMIN?"}
    ROL -->|"sí"| FREEADM["set libre a cualquier valor\n(incluida CANCELADA)"]
    ROL -->|"no"| OWNER{"tarea.asignado.supabaseId\n== JWT.supabaseId?"}
    OWNER -->|"no"| E3["TareaAjenaException (403)"]
    OWNER -->|"sí"| SEQ{"valor == estado.siguiente()\nY valor != REVISION?"}
    SEQ -->|"no"| E4["TransicionTareaInvalidaException (400)"]
    SEQ -->|"sí"| ADVANCE["avanza 1 paso\n(si valor=COMPLETADA, fija fechaCompletada)"]

    AVANCE["POST /{id}/avances"] --> ROL2{"ADMIN?"}
    ROL2 -->|"no"| OWNER2{"dueño de la tarea?"}
    OWNER2 -->|"no"| E3
    OWNER2 -->|"sí"| ESTOK{"tarea.estado == EN_PROGRESO?"}
    ESTOK -->|"no"| E5["ReglaNegocioException (400)"]
    ESTOK -->|"sí"| CREA["crea AvanceTarea\nusuarioNombre = autenticado"]
    ROL2 -->|"sí (admin)"| CREA

    DEL["DELETE /{id} (ADMIN)"] --> ESTREV{"estado == REVISION?"}
    ESTREV -->|"no"| E6["ReglaNegocioException (400)"]
    ESTREV -->|"sí"| BORRA["borra avances + tarea"]

    style E1 fill:#f4d4d4
    style E2 fill:#f4d4d4
    style E3 fill:#f4d4d4
    style E4 fill:#f4d4d4
    style E5 fill:#f4d4d4
    style E6 fill:#f4d4d4
    style FREEADM fill:#fde9c8
```

## Secuencia HTTP: operario avanza su propia tarea

```mermaid
sequenceDiagram
    participant OP as Operario (dueño de la tarea)
    participant TC as TareaController
    participant TS as TareaServiceImpl
    participant TR as TareaRepository
    participant AR as AvanceTareaRepository

    OP->>TC: GET /api/tareas/mias
    TC->>TS: misTareas()
    TS->>TS: resuelve Usuario por supabaseId del JWT
    TS->>TR: findByAsignadoId(usuario.id), ordena por prioridad + fechaLimite
    TS-->>OP: List&lt;RespuestaTarea&gt;

    OP->>TC: PATCH /api/tareas/{id}/estado?valor=EN_PROGRESO
    TC->>TS: cambiarEstado(id, EN_PROGRESO)
    TS->>TS: NO es admin → validarAsignado() ✓
    TS->>TS: EN_PROGRESO == PENDIENTE.siguiente() ✓ y != REVISION ✓
    TS->>TR: save(estado=EN_PROGRESO)
    TS-->>OP: 200

    OP->>TC: POST /api/tareas/{id}/avances {descripcion:"..."}
    TC->>TS: agregarAvance(id, cuerpo)
    TS->>TS: valida dueño + estado==EN_PROGRESO ✓
    TS->>AR: save(AvanceTarea)
    TS-->>OP: 201

    OP->>TC: PATCH /api/tareas/{id}/estado?valor=REVISION
    TC->>TS: cambiarEstado(id, REVISION)
    TS->>TS: NO es admin, valor==REVISION → bloqueado
    TS-->>OP: 400 TransicionTareaInvalidaException
    Note over OP: solo un ADMIN puede mover la tarea a REVISION
```

## Notas

- No hay notificaciones ni emails al asignar/cambiar estado — CRUD puro auditado solo vía `@LogTransaccional(operacion="TAREA_ESTADO_CAMBIADO")` (log interno, no aviso al usuario).
- `tarea` es el único módulo de negocio con reglas de "ownership" (dueño del recurso) en el service, además del control por rol.
