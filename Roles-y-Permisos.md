# Roles y permisos

El rol viaja en el JWT de Supabase (`app_metadata.rol`) y se aplica en dos capas: el backend (`SecurityConfig` y `@PreAuthorize`) es la autoridad; el frontend (`RutaAdmin`, `RutaSuperAdmin`) solo oculta y redirige pantallas.

| Rol | Quién es | Qué puede hacer |
|---|---|---|
| `OPERARIO` | Personal de báscula y bodega | Registrar ingresos, consultar catálogos (bodegas, materiales), ver el inicio y gestionar sus propias tareas. |
| `ADMIN` | Administrador de una empresa | Todo lo de su empresa: pagos, entregas, inventario, catálogos, proveedores, convenios, trabajadores, tareas, reportes y logs. |
| `SUPERADMIN` | Operador de la plataforma | Solo el alta de empresas nuevas (`/api/platform/**`). |

## Reglas en el backend

| Ruta | Acceso |
|---|---|
| `/api/auth/**` | Público (inicio de sesión, refresco, recuperación) |
| `/api/platform/**` | `SUPERADMIN` |
| `GET /api/bodegas`, `GET /api/materiales` y sus catálogos | Cualquier usuario autenticado |
| `/api/bodegas/**`, `/api/materiales/**`, `/api/proveedores/**`, `/api/convenios/**`, `/api/entregas/**`, `/api/inventario/**` | `ADMIN` |
| `POST /api/ingresos`, `GET /api/ingresos/uuid/{uuid}` | Cualquier usuario autenticado |
| Resto de `/api/ingresos` (listar, pago, estado) | `ADMIN` (`@PreAuthorize`) |
| `/api/tareas/**` | Autenticado; el servicio limita al operario a sus propias tareas |
| Cualquier otra ruta | Autenticado |

Una acción no permitida responde **403**; una sesión ausente o vencida, **401** (el frontend intenta refrescar el token antes de cerrar la sesión).

## Pantallas en el frontend

| Pantalla | Ruta | Rol |
|---|---|---|
| Inicio | `/inicio` | Todos |
| Registrar ingreso / historial | `/ingreso`, `/ingreso/historial` | Todos |
| Mis tareas | `/mis-tareas` | Todos |
| Configuración | `/configuracion` | Todos |
| Tareas, trabajadores, materiales, bodegas, proveedores, inventario, entregas, convenios, reportes, logs, servicios externos | `/tareas`, `/trabajadores`, … | `ADMIN` |
| Plataforma | `/plataforma` | `SUPERADMIN` |

Quien entra a una ruta de administrador sin ese rol es redirigido a `/ingreso`; a la de plataforma sin ser superadministrador, a `/inicio`. El listado completo de pantallas está en la [wiki del frontend](https://github.com/jnavarrop26/recyops/wiki/Pantallas-y-Rutas).

Ver también: [Módulo Auth](Modulo-Auth.md) · [ADR-002 Seguridad](ADR-002-Endurecimiento-Seguridad.md)
