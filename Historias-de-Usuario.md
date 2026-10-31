# Historias de usuario

Siete historias, una por cada caso de uso principal (UC01–UC07), en el formato *Como [rol], quiero [acción], para [beneficio]*. Los criterios de aceptación salen de la ERS (Anexo I).

---

## HU-001 · Registrar un ingreso de material
**UC01 · RF01**

> **Como** operario de báscula, **quiero** registrar un ingreso con varias líneas de material, peso bruto y tara, **para** que el peso neto y el total se calculen sin errores de digitación.

Criterios de aceptación:
- Cualquier usuario autenticado (operario o administrador) puede registrar un ingreso.
- No se guarda sin bodega destino ni sin material en cada línea.
- El peso neto de cada línea es `max(0, bruto − tara)`.
- Si no se indica precio por kilo se usa el precio base del material; si tampoco existe, se rechaza.
- El servidor recalcula el peso neto total y el total, ignorando los valores enviados por el cliente.
- Cada línea suma al inventario de la bodega destino.

## HU-002 · Registrar el pago y emitir el recibo
**UC02 · RF02**

> **Como** administrador, **quiero** registrar el pago de un ingreso y emitir su recibo, **para** que el reciclador pueda verificar lo que se le pagó.

Criterios de aceptación:
- Todo ingreso nace con estado de pago `POR_PAGAR`.
- El pago se registra con método `EFECTIVO` o `TRANSFERENCIA` y el ingreso pasa a `PAGADO`.
- Se rechaza registrar de nuevo el pago con el mismo método.
- El recibo muestra cliente, fecha, líneas con pesos, precio, subtotales y total.
- El recibo no es una factura electrónica.

## HU-003 · Controlar las entregas hasta el despacho
**UC03 · RF03**

> **Como** administrador, **quiero** registrar entregas bajo un convenio y seguir su avance hasta el despacho, **para** saber en qué estado está cada lote de material.

Criterios de aceptación:
- Convenio, bodega, persona que entrega y al menos una línea con peso mayor a cero son obligatorios.
- Se genera un código consecutivo `ENT-000000`; el total en kilogramos es la suma de las líneas.
- Los estados solo avanzan al siguiente: `RECIBIDA` → `EN_PROCESO` → `PROCESADA` → `DESPACHADA`.
- Una entrega despachada no se puede eliminar.
- Se puede descargar el recibo de la entrega en PDF y filtrar por bodega, convenio, estado y fechas.

## HU-004 · Gestionar el inventario por bodega
**UC04 · RF04**

> **Como** administrador, **quiero** ver el stock de cada material por bodega y registrar ajustes y mermas, **para** conocer las existencias reales.

Criterios de aceptación:
- Ingresos y entregas suman stock; el despacho y la eliminación de una entrega lo restan.
- Ajustes y mermas exigen un motivo.
- Ninguna operación deja el stock en negativo.
- Cada movimiento guarda tipo, cantidad anterior, cantidad nueva, referencia, usuario y fecha, y no se modifica.
- Si dos operaciones modifican la misma línea a la vez, una se rechaza con un conflicto (409) y se puede reintentar.

## HU-005 · Consultar el tablero y exportar reportes
**UC05 · RF05**

> **Como** administrador, **quiero** consultar un tablero diario y exportar reportes, **para** tomar decisiones con datos consolidados.

Criterios de aceptación:
- El tablero muestra bodegas totales y activas, proveedores, entregas del día y líneas bajo el mínimo.
- La actividad diaria muestra cantidad, kilogramos y valor de ingresos, y cantidad y kilogramos de entregas.
- Hay reportes de entregas, proveedores y bodegas filtrables por período, exportables a PDF y Excel.

## HU-006 · Controlar el acceso por rol
**UC06 · RF06, RF11, RF13**

> **Como** administrador de la bodega, **quiero** que cada trabajador acceda solo a lo que su rol permite, **para** evitar la manipulación no autorizada de la información.

Criterios de aceptación:
- Toda operación exige sesión válida, salvo el inicio de sesión y la recuperación de contraseña.
- Una acción no permitida para el rol responde 403.
- El operario solo registra ingresos, consulta catálogos y gestiona sus propias tareas.
- El administrador gestiona los módulos de su empresa; el superadministrador solo el alta de empresas.
- Las sesiones expiran y se renuevan con un token de refresco.

## HU-007 · Recibir alertas de stock bajo
**UC07 · RF07 · Estado: parcial**

> **Como** administrador, **quiero** ver un aviso cuando un material esté por debajo del mínimo, **para** reaccionar a tiempo ante faltantes.

Criterios de aceptación:
- El inventario se puede filtrar por líneas bajo el mínimo.
- La vista de inventario muestra cuántos materiales están bajo el mínimo, y el tablero muestra el conteo.
- Los umbrales los define solo el administrador.
- Fuera de alcance: alertas de merma y envío por correo.

---

Ver también: [Requerimientos](Requerimientos.md) · [Roles y permisos](Roles-y-Permisos.md)
