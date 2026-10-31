# Bodies de prueba para formularios migrados a react-hook-form + zod

> [!WARNING]
> **Los cuerpos de entrega y material están desactualizados** (el de ingreso ya está corregido). Desde agosto de 2026:
> - **Entrega:** `{ "convenioId", "bodegaId", "personaEntregaId", "fechaRecepcion"?, "lineas": [{ "tipoMaterialId", "pesoKg" }] }`.
> - **Material:** ya no existe `subcategoriaCodigo`.

**Tema:** testing

> Bodies JSON válidos para probar manualmente en Bruno contra el backend real,
> generados al migrar los formularios del frontend (`recyops`, rama `develop`)
> a `react-hook-form` + `zod`. Reflejan el shape exacto que arma cada `onSubmit`
> tras la migración — útiles para verificar que el backend acepta lo que el
> frontend nuevo efectivamente envía.

## auth

```jsonc
// POST /api/auth/login
{ "username": "admin", "password": "secret123" }

// POST /api/auth/recuperar
{ "email": "cliente@correo.com" }

// POST /api/auth/restablecer
{ "accessToken": "<token-del-hash-de-la-url>", "password": "secret1" }
```

## bodega

```jsonc
// POST/PUT /api/bodegas
{ "nombre": "Bodega Central", "direccion": "Cra 10 # 20-30", "telefono": "3001234567",
  "email": "central@sicofark.com", "nit": "900123456-7", "latitud": 4.60971,
  "longitud": -74.08175, "tipoOrganizacion": "PROPIA" }
```

## convenio

```jsonc
// POST/PUT /api/convenios
{ "nombre": "Convenio de compra de PET 2025", "tipo": "COMPRA", "proveedorId": null,
  "bodegaId": null, "fechaInicio": "2026-01-01", "fechaFin": null, "valorTotal": 5000000,
  "responsable": "Juan Pérez", "descripcion": null }
```

Regla `fechaFin >= fechaInicio` solo existe en el frontend, no en `CuerpoConvenio`.

## entrega

```jsonc
// POST /api/entregas
{ "proveedorId": "<uuid>", "bodegaId": "<uuid>", "tipoMaterialId": "<uuid>",
  "pesoKg": 1200.00, "personaEntrega": "Carlos Ruiz", "fechaRecepcion": null }
```

## ingreso

```jsonc
// POST /api/ingresos
{ "cliente": "Ana Torres", "cedula": "1020345678", "bodegaDestinoId": "<uuid>",
  "encargado": "Carlos Méndez", "placaVehiculo": null, "pesoNetoTotal": 10.00, "total": 50.00,
  "materiales": [{ "materialId": "<uuid>", "pesoBruto": 10.00,
    "tara": 0, "precioKilo": 5.00, "observaciones": null }] }
```

`precioKilo` debe ser `> 0` en cada material con intención (bug corregido en la migración —
antes un material con precio 0 pasaba el frontend y el backend lo rechazaba con 400
porque `total` es `@Positive`).

## inventario

```jsonc
// POST /api/inventario/{id}/ajuste
{ "cantidadNueva": 120.50, "motivo": "Conteo físico - corrección de inventario" }

// POST /api/inventario/{id}/merma
{ "cantidad": 50.00, "motivo": "Material contaminado descartado" }

// POST /api/inventario  |  PUT /api/inventario/{id}
{ "bodegaId": "<uuid>", "tipoMaterialId": "<uuid>", "stockMinimo": 10, "stockMaximo": 500 }
```

Regla `stockMaximo >= stockMinimo` solo existe en el frontend, no en `CuerpoCrearLinea`/`CuerpoTopes`.

## material

```jsonc
// POST/PUT /api/materiales
{ "nombre": "PET Cristal", "categoriaCodigo": "PLASTICO", "subcategoriaCodigo": null,
  "codigoResinaCodigo": "PET", "colorCodigo": "TRANSPARENTE", "unidadMedida": "KILOGRAMO",
  "unidadEmpaque": "GRANEL", "precioBase": 1200.00, "factorCalidad": 1.00, "umbralMerma": 5.00 }
```

`precioBase` debe ser estrictamente `> 0` (bug corregido — antes el frontend permitía 0,
`CuerpoMaterial.precioBase` es `@Positive`).

## platform

```jsonc
// POST /api/platform/empresas
{ "nombre": "EcoVerde S.A.S", "nit": "900123456-1", "schemaNombre": "empresa_ecoverde",
  "adminEmail": "admin@ecoverde.com", "adminNombreCompleto": "Carlos Ruiz",
  "adminUsername": "cruiz" }
```

`nombre` (max 200), `nit` (max 30), `adminNombreCompleto` (max 200) y `adminUsername`
(max 100) ahora se validan en el frontend (bug corregido — antes sin tope).

## proveedor

```jsonc
// POST/PUT /api/proveedores
{ "nombre": "Reciclados del Norte S.A.S", "nit": "901234567-8", "contacto": "María Gómez",
  "telefono": "3009876543", "email": "contacto@recicladosnorte.com", "direccion": "Calle 80 # 15-40" }
```

## tarea

```jsonc
// POST/PUT /api/tareas
{ "titulo": "Clasificar lote de PET recibido", "descripcion": null, "asignadoId": "<uuid>",
  "bodegaId": null, "prioridad": "MEDIA", "fechaLimite": null }

// POST /api/tareas/{id}/avances
{ "cantidad": 15, "descripcion": "globos de HDPE azul" }
```

`CuerpoAvance.descripcion` es `@Size(max=300)` — el frontend antes solo limitaba con
`maxLength` HTML (evadible pegando texto), ahora lo valida con zod.

## usuario / trabajadores

```jsonc
// POST /api/admin/usuarios
{ "nombreCompleto": "Ana Torres", "username": "atorres", "email": "ana@sicofar.com",
  "bodegaId": "<uuid>", "rolId": "<uuid>" }

// PUT /api/admin/usuarios/{id}
{ "nombreCompleto": "Ana Torres", "telefono": null, "bodegaId": "<uuid>", "rolId": "<uuid>" }
```
