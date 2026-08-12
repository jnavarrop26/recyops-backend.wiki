# Módulo `platform`

Único endpoint, protegido con doble capa (`@PreAuthorize` de clase + regla de `SecurityConfig`) para `ROLE_SUPERADMIN`. Provisiona una empresa (tenant) nueva de punta a punta: valida unicidad, crea el esquema Postgres vía Flyway, crea el usuario admin en Supabase Auth y persiste el perfil local — con compensación manual si algo falla a mitad de camino.

## Endpoint

| Método | Path | Rol | Request | Response |
|---|---|---|---|---|
| POST | `/api/platform/empresas` | SUPERADMIN | `CuerpoNuevaEmpresa{nombre,nit,schemaNombre,adminEmail,adminNombreCompleto,adminUsername,adminPassword?}` | `RespuestaEmpresaCreada` (201) |

## Flujo de negocio: `provisionarEmpresa()`

```mermaid
flowchart TD
    START["POST /api/platform/empresas"] --> V1{"schemaNombre válido?\n(regex ^[a-z][a-z0-9_]{1,62}$)"}
    V1 -->|"no"| E1["SchemaInvalidoException (400)"]
    V1 -->|"sí"| V2{"nit ya existe en\npublic.empresas?"}
    V2 -->|"sí"| E2["EmpresaYaExisteException (409)"]
    V2 -->|"no"| V3{"schema_name ya existe?"}
    V3 -->|"sí"| E2
    V3 -->|"no"| DDL["MigradorEsquemas.migrarEsquemaEmpresa()\nFlyway: crea + migra el esquema nuevo\n(db/migration/tenant)"]
    DDL -->|"falla"| E3["RuntimeException"]
    DDL -->|"ok"| PWD["password admin: la enviada,\no genera 12 chars con SecureRandom"]
    PWD --> SUPA["Supabase Admin API (service_role key):\nPOST /auth/v1/admin/users\napp_metadata.rol=ADMIN\napp_metadata.empresa_schema=&lt;schema&gt;"]
    SUPA -->|"falla"| COMP["Compensación:\nno hay usuario que revertir aún"]
    COMP --> E4["excepción original"]
    SUPA -->|"ok, supabaseId"| TX["TransactionTemplate (JDBC):\n1) INSERT &lt;schema&gt;.usuarios (perfil admin)\n2) INSERT public.empresas"]
    TX -->|"falla"| COMP2["Compensación:\nsupabaseAdmin.eliminarUsuario(supabaseId)\n+ DROP SCHEMA &lt;schema&gt; CASCADE"]
    COMP2 --> E4
    TX -->|"ok"| OUT["RespuestaEmpresaCreada\n(incluye passwordTemporal si se generó)"]

    style E1 fill:#f4d4d4
    style E2 fill:#f4d4d4
    style E3 fill:#f4d4d4
    style E4 fill:#f4d4d4
    style COMP2 fill:#fde9c8
```

## Secuencia HTTP

```mermaid
sequenceDiagram
    participant C as Cliente (SUPERADMIN)
    participant SEC as Filtros (rate limit + JWT + rol SUPERADMIN)
    participant PC as PlataformaController
    participant PS as PlataformaServiceImpl
    participant FLY as MigradorEsquemas (Flyway)
    participant SUPA as Supabase Admin API
    participant DB as PostgreSQL

    C->>SEC: POST /api/platform/empresas
    SEC->>PC: (rol SUPERADMIN verificado)
    PC->>PS: provisionarEmpresa(cuerpo)
    Note over PS: @LogTransaccional(operacion="EMPRESA_PROVISIONADA")
    PS->>DB: SELECT COUNT(*) WHERE nit=? (unicidad)
    PS->>DB: SELECT COUNT(*) WHERE schema_name=? (unicidad)
    PS->>FLY: migrarEsquemaEmpresa(schemaNombre)
    FLY->>DB: DDL vía datasource propio (fuera del pool Hikari)
    PS->>SUPA: POST /auth/v1/admin/users (service_role key)
    SUPA-->>PS: supabaseId
    PS->>PS: TransactionTemplate.executeWithoutResult
    PS->>DB: INSERT &lt;schema&gt;.usuarios
    PS->>DB: INSERT public.empresas
    alt fallo en cualquier paso post-Supabase
        PS->>SUPA: DELETE /auth/v1/admin/users/{id}
        PS->>DB: DROP SCHEMA &lt;schema&gt; CASCADE
        PS-->>PC: relanza excepción original
        PC-->>C: 4xx/5xx
    else éxito
        PS-->>PC: RespuestaEmpresaCreada
        PC-->>C: 201
    end
```
