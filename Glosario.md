# Glosario

Términos del dominio tal como se usan en el código, la API y las pantallas.

| Término | Significado |
|---|---|
| **Empresa** | Cliente de la plataforma (una bodega o asociación). Cada una tiene su propio esquema de PostgreSQL. |
| **Esquema / tenant** | Espacio aislado de datos de una empresa, por ejemplo `empresa_demo`. Se elige a partir del claim `empresa_schema` del JWT. |
| **Bodega** | Lugar físico donde se almacena el material. El inventario se lleva por bodega. |
| **Material** | Tipo de material reciclable del catálogo (categoría, resina, color, empaque y precio base por kilo). |
| **Ingreso** | Material que un reciclador o cliente trae y se pesa en báscula. Suma al inventario de la bodega destino. |
| **Peso bruto / tara / peso neto** | Bruto: lo que marca la báscula. Tara: peso del empaque o vehículo. Neto: `max(0, bruto − tara)`. |
| **Recibo** | Comprobante imprimible de un ingreso o de una entrega. No es factura electrónica. |
| **Proveedor** | Persona o entidad con la que se tiene un convenio. |
| **Convenio** | Acuerdo comercial con un proveedor (compra, venta, intercambio o servicio) que respalda una entrega. |
| **Entrega** | Lote de material registrado bajo un convenio, con estados `RECIBIDA` → `EN_PROCESO` → `PROCESADA` → `DESPACHADA`. |
| **Despacho** | Último estado de una entrega; el material sale del inventario. |
| **Línea de inventario** | Stock de un material en una bodega, con mínimo y máximo opcionales. |
| **Movimiento** | Registro inmutable de cada cambio de stock: entrada, salida, ajuste o merma. |
| **Ajuste** | Corrección manual del stock, con motivo obligatorio. |
| **Merma** | Pérdida de material registrada manualmente, con motivo obligatorio. |
| **Bajo el mínimo** | Línea cuyo stock está por debajo del mínimo configurado; dispara el aviso en pantalla. |
| **Tarea** | Trabajo asignado a un trabajador, con estados y bitácora de avances. |
| **Operario / Administrador / Superadministrador** | Los tres roles; ver [Roles y permisos](Roles-y-Permisos.md). |
