# Requerimientos funcionales

Resumen de la ERS (IEEE 830, versión 2.0, Anexo I del proyecto). Los casos de uso UC01–UC07 vienen de la fase de Inicio; RF08–RF14 surgieron al ampliar el producto y no tienen caso de uso original.

| RF | Requerimiento | Caso de uso | Módulos backend | Estado |
|---|---|---|---|---|
| RF01 | Registro de ingresos de material | UC01 | [ingreso](Modulo-Ingreso.md), [inventario](Modulo-Inventario.md) | Implementado |
| RF02 | Pago y recibo de ingresos | UC02 | [ingreso](Modulo-Ingreso.md) | Implementado |
| RF03 | Entregas bajo convenio con estados | UC03 | [entrega](Modulo-Entrega.md), [convenio](Modulo-Convenio.md) | Implementado |
| RF04 | Inventario, ajustes, mermas e historial | UC04 | [inventario](Modulo-Inventario.md) | Implementado |
| RF05 | Tablero y reportes PDF/Excel | UC05 | [dashboard](Modulo-Dashboard.md), reportes (frontend) | Implementado |
| RF06 | Control de acceso por roles | UC06 | [auth](Modulo-Auth.md), config | Implementado |
| RF07 | Alertas de stock bajo | UC07 | [inventario](Modulo-Inventario.md), [dashboard](Modulo-Dashboard.md) | **Parcial** |
| RF08 | Catálogo de bodegas y materiales | — | [bodega](Modulo-Bodega.md), [material](Modulo-Material.md) | Implementado |
| RF09 | Proveedores y convenios | — | [proveedor](Modulo-Proveedor.md), [convenio](Modulo-Convenio.md) | Implementado |
| RF10 | Tareas del personal | — | [tarea](Modulo-Tarea.md) | Implementado |
| RF11 | Gestión de trabajadores | UC06 | [usuario](Modulo-Usuario.md) | Implementado |
| RF12 | Alta de empresas (multiempresa) | — | [plataforma](Modulo-Plataforma.md), [tenant](Modulo-Tenant.md) | Implementado |
| RF13 | Autenticación y recuperación | UC06 | [auth](Modulo-Auth.md) | Implementado |
| RF14 | Consulta de logs y auditoría | — | [log](Modulo-Log.md) | Implementado |

**RF07 parcial:** hoy se avisa de stock bajo en pantalla (inventario y tablero). Las alertas de merma y el envío por correo están fuera de alcance.

La especificación completa, con criterios de aceptación, los 9 requerimientos no funcionales y las 12 reglas de negocio, está en el Anexo I del documento del proyecto.

Ver también: [Historias de usuario](Historias-de-Usuario.md) · [Roles y permisos](Roles-y-Permisos.md)
