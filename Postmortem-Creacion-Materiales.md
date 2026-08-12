# Flujo de creación de materiales en RecyOps

**Tema:** materiales

> Documento generado para diagnosticar por qué los materiales creados no aparecen
> donde el cliente los espera (hallazgo de pruebas de usuario, julio 2026).
>
> **ESTADO: corregido (2026-07-18).** Se implementó la opción 1: `detalles_ingreso`
> tiene FK `material_id` (migración 008, aplicada en `empresa_demo`), la báscula
> (`ingreso-form.tsx`) muestra los materiales activos del catálogo y precarga el
> precio base, y el backend resuelve categoría y precio desde `materiales` cuando
> llega `materialId` (texto libre solo como respaldo para clientes viejos).

## Resumen del hallazgo

En RecyOps conviven **dos fuentes de datos distintas** que la interfaz llama "materiales",
y no están conectadas entre sí:

| Fuente | Tabla | Quién la llena | Dónde se usa |
|---|---|---|---|
| **Catálogo fijo** | `opciones_catalogo` | Datos semilla del DDL (solo por SQL) | Formulario de **ingresos** (báscula) y clasificación del formulario de materiales |
| **Materiales de la empresa** | `materiales` | El admin, desde el módulo **Materiales** | Formulario de **entregas** e **inventario** |

El resultado: **un material creado en el módulo Materiales nunca aparece en el
formulario de ingreso de báscula**, que es donde el cliente lo busca. El formulario
de ingresos solo muestra las 5 categorías genéricas del catálogo semilla.

---

## 1. Cómo se crea un material (flujo actual)

### Interfaz (repo `recyops`)

1. El admin entra al módulo **Materiales** (`materiales-vista.tsx`) y abre el
   formulario (`material-formulario.tsx`).
2. El formulario carga los selects de clasificación desde el catálogo fijo:
   - `GET /api/materiales/categorias` → Plástico, Papel, Cartón, Vidrio, Metal
   - `GET /api/materiales/subcategorias?categoria=` → solo tiene hijas Plástico (Rígido, Flexible, Soplado)
   - `GET /api/materiales/resinas` → PET, HDPE, PVC, LDPE, PP, PS, Otras
   - `GET /api/materiales/colores` → Natural, Blanco, Verde, Ámbar, Mixto
3. Al guardar, envía `POST /api/materiales` (`crearMaterial()` en `materialesApi.ts`) con:
   nombre, códigos de clasificación, unidad de medida/empaque, **precio base**,
   factor de calidad y umbral de merma.

### Backend (repo `recyops-backend`)

4. `MaterialController.crear` → `MaterialServiceImpl.crear`:
   - `aplicarCuerpo` **resuelve cada código contra `opciones_catalogo`**
     (`resolver`/`resolverOpcional`). Un código inexistente responde error
     (`OpcionCatalogoNoEncontradaException`). La categoría es obligatoria;
     subcategoría, resina y color son opcionales.
   - Se guarda en la tabla `materiales` **del esquema de la empresa** (multi-tenant),
     con `activo = true`.

> Nota: **no existe endpoint para crear opciones de catálogo**. `opciones_catalogo`
> solo se puede modificar por SQL directo en Supabase. El módulo Materiales crea
> filas en `materiales`, siempre clasificadas contra ese catálogo fijo.

```mermaid
flowchart LR
    subgraph Frontend
        MF[material-formulario.tsx]
        EF[entrega-formulario.tsx]
        IF[ingreso-form.tsx]
        IM[linea-configurar-modal.tsx<br/>inventario]
    end
    subgraph Backend
        MC["POST /api/materiales"]
        ML["GET /api/materiales<br/>(listarMateriales)"]
        CAT["GET /api/materiales/categorias"]
    end
    subgraph BD["BD (esquema de la empresa)"]
        OC[(opciones_catalogo<br/>5 categorías semilla)]
        MAT[(materiales)]
        DI[(detalles_ingreso.categoria<br/>texto libre, sin FK)]
    end

    MF -->|crear| MC --> MAT
    MC -.->|valida códigos| OC
    EF -->|"select de material"| ML --> MAT
    IM --> ML
    IF -->|"select de material"| CAT --> OC
    IF -->|guarda nombre como texto| DI
```

## 2. Dónde SÍ aparecen los materiales creados

| Pantalla | Cómo los carga |
|---|---|
| **Materiales** (`materiales-vista.tsx`) | `GET /api/materiales` con filtros y paginación |
| **Registrar entrega** (`entrega-formulario.tsx:47`) | `listarMateriales({ activo: "true", size: 100 })` — el select "tipo de material" referencia `tipo_material_id` (FK real a `materiales`) |
| **Inventario** (`linea-configurar-modal.tsx:60`) | `listarMateriales({ activo: "true" })` para configurar líneas |

En el flujo de **entregas** todo queda amarrado: la entrega guarda el `id` del
material, el inventario suma por material, y desactivar un material lo saca de
los selects.

## 3. Dónde NO aparecen (el problema)

**Formulario de ingreso de báscula** (`ingreso-form.tsx`):

- El select de material se llena con `obtenerCategorias()` (`ingreso-form.tsx:76`),
  es decir las **5 categorías genéricas** del catálogo semilla — no los materiales
  que el admin creó.
- Si el backend no responde, usa una lista quemada `CATEGORIAS_RESPALDO`
  (Cartón, Papel, PET, HDPE, Vidrio, Chatarra ferrosa, Aluminio, Cobre) que
  ni siquiera coincide con el catálogo real.
- Lo elegido se guarda en `detalles_ingreso.categoria` como **texto libre
  (`varchar(100)`), sin llave foránea** a `materiales` ni a `opciones_catalogo`.
- El **precio por kilo se digita a mano** en cada ingreso: el `precio_base` que el
  admin definió al crear el material no se usa en báscula.

### Consecuencias

1. El cliente crea "PET Cristal" en Materiales y **no lo encuentra** al registrar
   un ingreso: solo ve "Plástico, Papel, Cartón, Vidrio, Metal".
2. Los ingresos no alimentan inventario por material ni respetan precios definidos:
   son texto y números sueltos.
3. Dos vocabularios distintos para lo mismo según el módulo (entregas vs ingresos),
   imposible de cruzar en reportes.

## 4. Opciones de arreglo (para discutir)

1. **Conectar báscula al catálogo real** (recomendada): `ingreso-form.tsx` carga
   `listarMateriales({ activo: "true" })` igual que entregas; `detalles_ingreso`
   gana columna `material_id` (FK) con migración, manteniendo `categoria` como
   texto denormalizado para los recibos históricos; el precio por kilo se
   precarga desde `precio_base` (editable si la operación lo permite).
2. **Intermedia**: mantener texto libre en BD pero poblar el select con los
   nombres de `materiales` activos. Arregla lo visible sin migración, pero deja
   los datos sin FK (reportes seguirían siendo frágiles).
3. **Solo catálogo**: agregar CRUD de `opciones_catalogo` para que el cliente
   agregue categorías. No recomendada: duplica el concepto de material y no
   resuelve precios ni inventario.

## Archivos clave

| Capa | Archivo |
|---|---|
| Backend | `material/controller/MaterialController.java`, `material/service/MaterialServiceImpl.java` |
| Backend (DDL) | `db/migration/tenant/V1__esquema_base.sql` — tablas `opciones_catalogo` (semillas L54-91), `materiales` (L93), `detalles_ingreso` (L186) |
| Frontend | `modules/materiales/material-formulario.tsx`, `materialesApi.ts` |
| Frontend (consumidores) | `modules/entregas/entrega-formulario.tsx:47`, `modules/inventario/linea-configurar-modal.tsx:60` |
| Frontend (desconectado) | `modules/ingresos/ingreso-form.tsx:76` (usa `obtenerCategorias`, no `listarMateriales`) |
