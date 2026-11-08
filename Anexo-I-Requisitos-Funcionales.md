# Anexo I · Necesidades y requisitos funcionales

## 2. Requisitos Específicos

### 2.1. Necesidades

#### Necesidades de la Empresa

- **Control de inventario confiable** por bodega y material, alimentado por las operaciones reales y no por ajustes sueltos
- **Trazabilidad** de cada cambio de stock con su origen, usuario y fecha
- **Aislamiento de su información** respecto a otras empresas de la plataforma
- **Control de convenios** con proveedores y de las entregas asociadas
- **Reportes exportables** para análisis y presentación a la dirección

#### Necesidades del Operario

- **Interfaz simple y rápida** para registrar ingresos sin complicaciones técnicas
- **Cálculo automático** de peso neto, subtotales y total
- **Validación inmediata** de los datos para evitar errores de captura
- **Vista de sus tareas** ordenadas por prioridad y fecha límite

#### Necesidades del Administrador

- **Panel de control** con el resumen de la operación y la actividad reciente
- **Gestión de trabajadores** con alta, edición e inactivación de cuentas
- **Mantenimiento de catálogos** (bodegas, materiales, proveedores, convenios)
- **Alertas de stock** por debajo del mínimo
- **Consulta de logs** de operación y de errores sin acceso al servidor

#### Necesidades del Superadministrador

- **Alta de empresas** en un solo paso, con su esquema, migraciones y administrador inicial
- **Garantía de consistencia**: si el alta falla, no deben quedar datos a medias

#### Necesidades de Proveedores, Compradores y Transportadores

Estas partes interesadas no usan el sistema directamente. Sus necesidades se atienden a través del administrador: consulta del historial de entregas por proveedor, recibos de entrega en PDF, recibos de ingreso con el detalle del pesaje y registro del medio de pago (efectivo o transferencia).

### 2.2. Requerimientos Funcionales

#### RF01: Registro de Ingresos de Material

**Cuadro 12:** RF01: Registro de Ingresos de Material

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF01 |
| Caso de Uso Relacionado | UC01 – Registrar Ingreso de Material |
| Descripción | El sistema debe permitir registrar cada ingreso de material con cliente, cédula, placa del vehículo, encargado, bodega destino y una o varias líneas con material, peso bruto, tara y precio por kilo. |
| Justificación | Sustituir registros manuales inconsistentes que afectan la trazabilidad y la confiabilidad de los datos operativos. |
| Origen (Interesado) | Operaciones / Báscula |
| Criterio de Aceptación | 1. Cualquier usuario autenticado (operario o administrador) puede registrar un ingreso.<br>2. No se permite guardar sin bodega destino ni material en cada línea.<br>3. El peso neto de cada línea se calcula como $\max(0,\ \text{bruto} - \text{tara})$.<br>4. Si no se indica precio por kilo se usa el precio base del material; si tampoco existe, se rechaza.<br>5. El servidor recalcula el peso neto total y el total, ignorando los valores enviados por el cliente.<br>6. Se asigna un identificador único y el ingreso queda disponible para consulta inmediata. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF02: Pago y Recibo de Ingresos

**Cuadro 13:** RF02: Pago y Recibo de Ingresos

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF02 |
| Caso de Uso Relacionado | UC02 – Emitir Recibo |
| Descripción | El sistema debe permitir registrar el pago de un ingreso, con su método, y generar un recibo imprimible del ingreso. |
| Justificación | El proceso manual genera ambigüedad, errores y desconfianza en quienes entregan material. |
| Origen (Interesado) | Administración / Finanzas |
| Criterio de Aceptación | 1. Todo ingreso nace con estado de pago `POR_PAGAR`.<br>2. El administrador registra el pago con método `EFECTIVO` o `TRANSFERENCIA` y el ingreso pasa a `PAGADO`.<br>3. Se rechaza registrar de nuevo el pago con el mismo método.<br>4. El recibo muestra cliente, fecha, líneas con pesos, precio, subtotales y total.<br>5. El recibo no es una factura electrónica. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF03: Gestión de Entregas

**Cuadro 14:** RF03: Gestión de Entregas

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF03 |
| Caso de Uso Relacionado | UC03 – Controlar Material Procesado |
| Descripción | El sistema debe permitir registrar entregas de material bajo un convenio, con bodega, trabajador responsable y una o varias líneas de material, y seguir su avance por estados hasta el despacho. |
| Justificación | El material recibido de proveedores debe quedar ligado al acuerdo comercial que lo respalda y a su estado de procesamiento. |
| Origen (Interesado) | Operaciones / Logística |
| Criterio de Aceptación | 1. Convenio, bodega, persona que entrega y al menos una línea con peso mayor a cero son obligatorios.<br>2. Se genera un código consecutivo `ENT-000000` y el total en kilogramos es la suma de las líneas.<br>3. Los estados avanzan solo al siguiente: `RECIBIDA`, `EN_PROCESO`, `PROCESADA`, `DESPACHADA`.<br>4. Una entrega despachada no se puede eliminar.<br>5. Se puede descargar el recibo de la entrega en PDF.<br>6. Se puede filtrar por bodega, convenio, estado y rango de fechas. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF04: Gestión de Inventario por Bodega

**Cuadro 15:** RF04: Gestión de Inventario por Bodega

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF04 |
| Caso de Uso Relacionado | UC04 – Gestionar Inventario Multietapa |
| Descripción | El sistema debe mantener el inventario de cada material por bodega, alimentado por los ingresos y las entregas, con ajustes y mermas manuales y un historial de movimientos. |
| Justificación | Necesario para conocer las existencias reales y evitar pérdidas o inconsistencias. |
| Origen (Interesado) | Operaciones / Logística |
| Criterio de Aceptación | 1. Cada ingreso y cada entrega registrada suman stock; el despacho y la eliminación de una entrega lo restan.<br>2. Ajustes y mermas exigen un motivo.<br>3. Ninguna operación deja el stock en negativo.<br>4. Cada movimiento guarda tipo, cantidad anterior, cantidad nueva, referencia, usuario y fecha, y no se modifica.<br>5. Si dos operaciones modifican la misma línea al mismo tiempo, una de ellas se rechaza con un conflicto y se puede reintentar.<br>6. Se pueden definir stock mínimo y máximo por línea. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF05: Tablero y Reportes

**Cuadro 16:** RF05: Tablero y Reportes

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF05 |
| Caso de Uso Relacionado | UC05 – Generar Reportes |
| Descripción | El sistema debe ofrecer un tablero con el resumen de la operación y reportes exportables a PDF y Excel. |
| Justificación | Soporte a la toma de decisiones basada en datos confiables y consolidados. |
| Origen (Interesado) | Dirección / Administración |
| Criterio de Aceptación | 1. El tablero muestra bodegas totales y activas, proveedores, entregas del día y líneas bajo el mínimo.<br>2. La actividad diaria muestra, por día, cantidad, kilogramos y valor de ingresos, y cantidad y kilogramos de entregas.<br>3. Hay reportes de entregas, proveedores y bodegas filtrables por período.<br>4. Cada reporte se exporta a PDF y a Excel (XLSX). |
| Prioridad | Media-Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF06: Control de Acceso Basado en Roles

**Cuadro 17:** RF06: Control de Acceso Basado en Roles

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF06 |
| Caso de Uso Relacionado | UC06 – Administrar Accesos y Roles (RBAC) |
| Descripción | El sistema debe controlar el acceso por roles (`OPERARIO`, `ADMIN`, `SUPERADMIN`) sobre cada operación. |
| Justificación | Evitar manipulación no autorizada y garantizar integridad y segregación de funciones. |
| Origen (Interesado) | Auditoría / Dirección |
| Criterio de Aceptación | 1. Toda operación, salvo el inicio de sesión y la recuperación de contraseña, exige una sesión válida.<br>2. Una acción no permitida para el rol responde con autorización insuficiente (403).<br>3. El operario solo registra ingresos, consulta catálogos y gestiona sus propias tareas.<br>4. El administrador gestiona los módulos de su empresa; el superadministrador solo el alta de empresas.<br>5. Las sesiones expiran y se renuevan con un token de refresco. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF07: Alertas de Stock Bajo

**Cuadro 18:** RF07: Alertas de Stock Bajo

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF07 |
| Caso de Uso Relacionado | UC07 – Gestionar Notificaciones y Alertas |
| Descripción | El sistema debe alertar en pantalla cuando el stock de un material está por debajo del mínimo definido para su bodega. |
| Justificación | Permite reaccionar a tiempo ante faltantes de material. |
| Origen (Interesado) | Operaciones / Dirección |
| Criterio de Aceptación | 1. El inventario se puede filtrar por líneas bajo el mínimo.<br>2. La vista de inventario muestra un aviso con el número de materiales bajo el mínimo.<br>3. El tablero muestra el conteo de líneas bajo el mínimo.<br>4. Los umbrales los define solo el administrador. |
| Prioridad | Media |
| Estado de implementación | Parcial: alertas en pantalla de stock bajo. Las alertas de merma y el envío por correo están fuera de alcance |
| Última Modificación | 2026-09-25 |

#### RF08: Catálogo de Bodegas y Materiales

**Cuadro 19:** RF08: Catálogo de Bodegas y Materiales

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF08 |
| Caso de Uso Relacionado | No aplica (nuevo) |
| Descripción | El sistema debe permitir gestionar el catálogo de bodegas y de materiales, incluidas las categorías, resinas y colores. |
| Justificación | Los ingresos, las entregas y el inventario dependen de catálogos consistentes. |
| Origen (Interesado) | Administración |
| Criterio de Aceptación | 1. El administrador crea, edita y cambia el estado de bodegas (`ACTIVA`, `INACTIVA`, `MANTENIMIENTO`).<br>2. El administrador crea, edita y activa o desactiva materiales, con unidad de medida, empaque, precio base, factor de calidad y umbral de merma.<br>3. Cualquier usuario autenticado puede consultar bodegas y materiales para usarlos en formularios. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF09: Proveedores y Convenios

**Cuadro 20:** RF09: Proveedores y Convenios

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF09 |
| Caso de Uso Relacionado | No aplica (nuevo) |
| Descripción | El sistema debe permitir gestionar proveedores y convenios comerciales de compra, venta, intercambio o servicio. |
| Justificación | Las entregas deben quedar respaldadas por un acuerdo comercial vigente y trazable. |
| Origen (Interesado) | Administración / Comercial |
| Criterio de Aceptación | 1. Un proveedor tiene NIT, contacto y estado (`ACTIVO`, `INACTIVO`, `BLOQUEADO`).<br>2. Un convenio recibe un código consecutivo `CNV-000000`.<br>3. La fecha de fin de un convenio no puede ser anterior a la de inicio.<br>4. Se puede consultar el historial de entregas de cada proveedor. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF10: Tareas del Personal

**Cuadro 21:** RF10: Tareas del Personal

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF10 |
| Caso de Uso Relacionado | No aplica (nuevo) |
| Descripción | El sistema debe permitir asignar tareas a los trabajadores y que estos registren su avance. |
| Justificación | Organiza el trabajo del personal de bodega y deja evidencia de su ejecución. |
| Origen (Interesado) | Operaciones |
| Criterio de Aceptación | 1. El administrador crea tareas con responsable, prioridad, fecha límite y bodega opcional.<br>2. El operario ve sus tareas ordenadas por prioridad y fecha límite.<br>3. El operario solo avanza sus propias tareas un paso a la vez y no puede pasarlas a revisión.<br>4. Los avances solo se registran mientras la tarea está en progreso.<br>5. Solo se eliminan tareas en revisión. |
| Prioridad | Media |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF11: Gestión de Trabajadores

**Cuadro 22:** RF11: Gestión de Trabajadores

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF11 |
| Caso de Uso Relacionado | UC06 – Administrar Accesos y Roles (RBAC) |
| Descripción | El sistema debe permitir al administrador registrar, editar, inactivar y reactivar trabajadores de su empresa. |
| Justificación | El acceso del personal debe controlarse desde la propia empresa, sin intervención técnica. |
| Origen (Interesado) | Administración |
| Criterio de Aceptación | 1. Username, correo y cédula son únicos.<br>2. Al registrar un trabajador se crea su cuenta de acceso con el rol y la empresa del administrador.<br>3. Si no se indica contraseña se genera una temporal segura.<br>4. Un trabajador inactivo no puede iniciar sesión. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF12: Alta de Empresas (Multiempresa)

**Cuadro 23:** RF12: Alta de Empresas (Multiempresa)

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF12 |
| Caso de Uso Relacionado | No aplica (nuevo) |
| Descripción | El sistema debe permitir al superadministrador dar de alta una nueva empresa con su base de datos aislada y su administrador inicial. |
| Justificación | La plataforma atiende a varias empresas y el alta no debe depender de trabajo manual sobre la base de datos. |
| Origen (Interesado) | Plataforma |
| Criterio de Aceptación | 1. El nombre de esquema debe cumplir el formato permitido y ser único, igual que el NIT.<br>2. Se crea el esquema y se aplican todas las migraciones vigentes.<br>3. Se crea el usuario administrador de la empresa.<br>4. Si cualquier paso falla, se deshace todo lo creado. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF13: Autenticación y Recuperación de Contraseña

**Cuadro 24:** RF13: Autenticación y Recuperación de Contraseña

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF13 |
| Caso de Uso Relacionado | UC06 – Administrar Accesos y Roles (RBAC) |
| Descripción | El sistema debe permitir iniciar sesión, renovar la sesión, solicitar la recuperación de la contraseña y restablecerla. |
| Justificación | Acceso seguro sin que el equipo gestione contraseñas directamente. |
| Origen (Interesado) | Todos los usuarios |
| Criterio de Aceptación | 1. Credenciales inválidas responden con error de autenticación sin indicar qué dato falló.<br>2. La solicitud de recuperación no revela si el correo existe.<br>3. El inicio de sesión devuelve el rol y el nombre del usuario. |
| Prioridad | Alta |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

#### RF14: Consulta de Logs y Auditoría

**Cuadro 25:** RF14: Consulta de Logs y Auditoría

| **Campo** | **Descripción** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RF14 |
| Caso de Uso Relacionado | No aplica (nuevo) |
| Descripción | El sistema debe permitir al administrador consultar los logs general, de transacciones y de errores. |
| Justificación | Facilita el soporte y la auditoría sin acceso al servidor. |
| Origen (Interesado) | Administración / Soporte |
| Criterio de Aceptación | 1. Se puede elegir el archivo y el número de líneas (entre 1 y 1000).<br>2. Cada entrada muestra fecha, nivel, usuario, empresa y mensaje, de la más reciente a la más antigua.<br>3. Cada operación de negocio queda registrada en el log de transacciones con usuario, empresa, duración y resultado. |
| Prioridad | Media |
| Estado de implementación | Implementado |
| Última Modificación | 2026-09-25 |

---

[← Anterior](Anexo-I-Introduccion.md) · [Índice del anexo](Anexo-I-Requerimientos.md) · [Siguiente →](Anexo-I-Requisitos-No-Funcionales.md)
