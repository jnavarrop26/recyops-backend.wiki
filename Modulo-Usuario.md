# Módulo `usuario` (+ `rol`)

Alta, edición y bloqueo de trabajadores. Cada operación de escritura **sincroniza con Supabase Auth** (vía `ClienteSupabaseAdmin`, `service_role key`) antes o después de tocar la base local — nunca es solo un CRUD local.

## Endpoints

| Método | Path | Rol | Request | Response |
|---|---|---|---|---|
| GET | `/api/roles` | ADMIN | — | `List<RespuestaRol>` (solo lectura, `ADMIN`/`OPERARIO` sembrados) |
| GET | `/api/admin/usuarios` | ADMIN | page, size | `RespuestaPagina<RespuestaTrabajador>` |
| POST | `/api/admin/usuarios` | ADMIN | `CuerpoTrabajador{nombreCompleto,username,email,telefono?,bodegaId,rolId,password?}` | `RespuestaTrabajadorCreado` (201) |
| PUT | `/api/admin/usuarios/{id}` | ADMIN | `CuerpoEditarTrabajador{nombreCompleto,telefono,bodegaId,rolId}` (email/username NO editables) | `RespuestaTrabajador` |
| PATCH | `/api/admin/usuarios/{id}/estado` | ADMIN | `?valor=EstadoUsuario` | `RespuestaTrabajador` |

## Flujo de negocio: registrar trabajador

```mermaid
flowchart TD
    POST["POST /api/admin/usuarios"] --> U1{"username único?"}
    U1 -->|"no"| E1["UsuarioDuplicadoException (409)"]
    U1 -->|"sí"| U2{"email único?"}
    U2 -->|"no"| E1
    U2 -->|"sí"| ROL{"rolId existe?"}
    ROL -->|"no"| E2["RolNoEncontradoException (404)"]
    ROL -->|"sí"| BOD{"bodegaId existe?"}
    BOD -->|"no"| E3["BodegaNoEncontradaException (404)"]
    BOD -->|"sí"| PWD["password: la enviada,\no genera 12 chars con SecureRandom"]
    PWD --> ESQ["esquemaEmpresa = ContextoEmpresa.obtener()\n(esquema del admin autenticado)"]
    ESQ --> SUPA["Supabase Admin API:\nPOST /auth/v1/admin/users\napp_metadata.rol, app_metadata.empresa_schema"]
    SUPA -->|"409/422/400 'already'"| E4["UsuarioDuplicadoException\n'email ya registrado en Supabase Auth' (409)"]
    SUPA -->|"otro error"| E5["ErrorSupabaseAuthException (502)"]
    SUPA -->|"ok, supabaseId"| LOCAL["construye Usuario local\ncon supabaseId + rol + bodega resueltos"]
    LOCAL --> SAVE["usuarioRepository.save() + flush()"]
    SAVE -->|"falla"| COMP["★ Compensación:\nsupabaseAdmin.eliminarUsuario(supabaseId)\n(evita credencial huérfana en Supabase)"]
    COMP --> E6["relanza excepción"]
    SAVE -->|"ok"| OUT["RespuestaTrabajadorCreado\n(incluye passwordTemporal si se generó)"]

    style E1 fill:#f4d4d4
    style E2 fill:#f4d4d4
    style E3 fill:#f4d4d4
    style E4 fill:#f4d4d4
    style E5 fill:#f4d4d4
    style COMP fill:#fde9c8
```

## Flujo de negocio: editar y bloquear

```mermaid
flowchart TD
    PUT["PUT /{id}"] --> RES["resuelve rol/bodega nuevos"]
    RES --> SYNCFIRST["★ PRIMERO sincroniza Supabase:\nactualizarUsuario(supabaseId, nombreCompleto, rol.nombre)\n(user_metadata + app_metadata.rol)"]
    SYNCFIRST -->|"falla"| E1["no toca la entidad local"]
    SYNCFIRST -->|"ok"| LOCAL["actualiza entidad local"]

    ESTADO["PATCH /{id}/estado?valor=INACTIVO"] --> HASID{"supabaseId presente?"}
    HASID -->|"sí"| BAN["★ supabaseAdmin.cambiarBloqueo(supabaseId, true)\nPUT /auth/v1/admin/users/{id}\nban_duration='876000h' (~100 años)"]
    HASID -->|"no"| LOCALONLY["solo actualiza flag local"]
    BAN --> LOCALLY["actualiza EstadoUsuario local"]

    ESTADO2["PATCH /{id}/estado?valor=ACTIVO"] --> UNBAN["supabaseAdmin.cambiarBloqueo(supabaseId, false)\nban_duration='none'"]

    style SYNCFIRST fill:#fde9c8
    style BAN fill:#fde9c8
```

## Secuencia HTTP: alta de trabajador

```mermaid
sequenceDiagram
    participant C as Admin
    participant UC as UsuarioAdminController
    participant US as UsuarioServiceImpl
    participant UR as UsuarioRepository
    participant RR as RolRepository
    participant BR as BodegaRepository
    participant SUPA as ClienteSupabaseAdmin (service_role)

    C->>UC: POST /api/admin/usuarios {username, email, bodegaId, rolId}
    UC->>US: registrarTrabajador(cuerpo)
    Note over US: @LogTransaccional(operacion="TRABAJADOR_REGISTRADO")
    US->>UR: existsByUsername / existsByEmail
    US->>RR: findById(rolId)
    US->>BR: findById(bodegaId)
    US->>SUPA: POST /auth/v1/admin/users (app_metadata.rol, empresa_schema)
    SUPA-->>US: supabaseId
    US->>UR: save(Usuario local) + flush()
    alt save local falla
        US->>SUPA: DELETE /auth/v1/admin/users/{supabaseId}
        US-->>UC: relanza excepción
        UC-->>C: 4xx/5xx
    else ok
        US-->>UC: RespuestaTrabajadorCreado{passwordTemporal}
        UC-->>C: 201
    end
```

## Notas

- Solo dos roles sembrados por tenant: `ADMIN`, `OPERARIO` (`V1__esquema_base.sql`). `SUPERADMIN` es un rol de **plataforma**, no existe fila en la tabla `roles` de ningún esquema de empresa — solo aparece como string en `SecurityConfig` para `/api/platform/**`.
- `PATCH .../estado?valor=INACTIVO` no es un simple flag: bloquea el login a nivel de Supabase Auth (`ban_duration`). Un trabajador "inactivo" no puede autenticarse aunque conozca su contraseña.
- `RolController` es de solo lectura — no hay endpoints para crear/editar/borrar roles.
