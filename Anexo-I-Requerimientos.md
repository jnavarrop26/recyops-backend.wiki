# Anexo I · Especificación de Requerimientos de Software

**Anexo I Especificación de Requerimientos de software - SICOFAR-K**  
Practica de Ingenieria IV · Version 1.0

José Antonio Navarro Parody, Julian Andres Castellanos Pinzon, Kevin Lopez Gonzalez y Nicolas Cruz.  
Estudiante Ingeniera de Sistemas Universidad Central. Facultad de Ingeniería y Ciencias Básicas (FICB), Ingeniería de Sistemas.

Documento original: [PDF del Anexo I](archivos/anexo-i-requerimientos.pdf). Resumen en esta wiki: [Requerimientos](Requerimientos.md).

## Contenido

- [Anexo I · Introducción](Anexo-I-Introduccion.md)
  - [1. Introducción](Anexo-I-Introduccion.md#1-introducción)
    - [1.1. Propósito](Anexo-I-Introduccion.md#11-propósito)
    - [1.2. Alcance](Anexo-I-Introduccion.md#12-alcance)
    - [1.3. Descripción del Producto](Anexo-I-Introduccion.md#13-descripción-del-producto)
      - [1.3.1. Perspectiva del Producto](Anexo-I-Introduccion.md#131-perspectiva-del-producto)
      - [1.3.2. Funciones del Producto](Anexo-I-Introduccion.md#132-funciones-del-producto)
      - [1.3.3. Características de los usuarios](Anexo-I-Introduccion.md#133-características-de-los-usuarios)
      - [1.3.4. Limitaciones](Anexo-I-Introduccion.md#134-limitaciones)
    - [1.4. Referencias](Anexo-I-Introduccion.md#14-referencias)
    - [1.5. Personal Involucrado](Anexo-I-Introduccion.md#15-personal-involucrado)
- [Anexo I · Necesidades y requisitos funcionales](Anexo-I-Requisitos-Funcionales.md)
  - [2. Requisitos Específicos](Anexo-I-Requisitos-Funcionales.md#2-requisitos-específicos)
    - [2.1. Necesidades](Anexo-I-Requisitos-Funcionales.md#21-necesidades)
    - [2.2. Requerimientos Funcionales](Anexo-I-Requisitos-Funcionales.md#22-requerimientos-funcionales)
- [Anexo I · Requisitos no funcionales, reglas de negocio y trazabilidad](Anexo-I-Requisitos-No-Funcionales.md)
    - [2.3. Requerimientos No Funcionales](Anexo-I-Requisitos-No-Funcionales.md#23-requerimientos-no-funcionales)
    - [2.4. Reglas de Negocio](Anexo-I-Requisitos-No-Funcionales.md#24-reglas-de-negocio)
    - [2.5. Matriz de Trazabilidad](Anexo-I-Requisitos-No-Funcionales.md#25-matriz-de-trazabilidad)
- [Anexo I · Apéndices y bibliografía](Anexo-I-Apendices.md)
  - [3. Apéndices](Anexo-I-Apendices.md#3-apéndices)
    - [3.1. Suposiciones y dependencias](Anexo-I-Apendices.md#31-suposiciones-y-dependencias)
    - [3.2. Requerimientos fuera de alcance](Anexo-I-Apendices.md#32-requerimientos-fuera-de-alcance)
    - [3.3. Acrónimos y Abreviaturas](Anexo-I-Apendices.md#33-acrónimos-y-abreviaturas)
    - [3.4. Unidades de Medida](Anexo-I-Apendices.md#34-unidades-de-medida)

## Historial de Cambios

**Cuadro 1:** Metadatos del Documento

| **Elemento** | **Detalle** |
|---|---|
| Versión | 2.0 |
| Fecha | 2026-09-25 |
| Responsable | Equipo de Desarrollo |
| Alcance | Cubre el registro de ingresos de material, pagos y recibos, entregas bajo convenio, inventario por bodega, catálogos, tareas del personal, reportes, control de acceso por roles y administración multiempresa del sistema RecyOps. |

*Nota.* Los requerimientos aquí definidos son suficientemente detallados para su implementación, pruebas y validación. Cada requerimiento indica su estado de implementación en la versión 0.1.0.

**Cuadro 2:** Historial de Versiones

| **Versión** | **Fecha** | **Cambios** |
|---|---|---|
| 1.0 | 2025-08-25 | Especificación inicial del sistema SICOFAR-K. |
| 2.0 | 2026-09-25 | Actualización a RecyOps: requerimientos alineados con el sistema implementado y con las decisiones de arquitectura (ADR-001 y ADR-002); se agregan requerimientos de entregas, convenios, tareas, trabajadores y multiempresa; la facturación se redefine como pago y recibo de ingreso; se documentan los requerimientos fuera de alcance. |

## Índice de figuras

- Figura 1: [Diagrama general de casos de uso](Anexo-I-Introduccion.md)

## Índice de cuadros

- Cuadro 1: [Metadatos del Documento](Anexo-I-Requerimientos.md)
- Cuadro 2: [Historial de Versiones](Anexo-I-Requerimientos.md)
- Cuadro 3: [Funciones del producto](Anexo-I-Introduccion.md)
- Cuadro 4: [Perfil de Usuario: Operario de Bodega](Anexo-I-Introduccion.md)
- Cuadro 5: [Perfil de Usuario: Administrador de la Empresa](Anexo-I-Introduccion.md)
- Cuadro 6: [Perfil de Usuario: Superadministrador de la Plataforma](Anexo-I-Introduccion.md)
- Cuadro 7: [Restricciones Técnicas](Anexo-I-Introduccion.md)
- Cuadro 8: [Restricciones Normativas](Anexo-I-Introduccion.md)
- Cuadro 9: [Restricciones Operacionales](Anexo-I-Introduccion.md)
- Cuadro 10: [Restricciones Presupuestarias](Anexo-I-Introduccion.md)
- Cuadro 11: [Referencias](Anexo-I-Introduccion.md)
- Cuadro 12: [RF01: Registro de Ingresos de Material](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 13: [RF02: Pago y Recibo de Ingresos](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 14: [RF03: Gestión de Entregas](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 15: [RF04: Gestión de Inventario por Bodega](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 16: [RF05: Tablero y Reportes](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 17: [RF06: Control de Acceso Basado en Roles](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 18: [RF07: Alertas de Stock Bajo](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 19: [RF08: Catálogo de Bodegas y Materiales](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 20: [RF09: Proveedores y Convenios](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 21: [RF10: Tareas del Personal](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 22: [RF11: Gestión de Trabajadores](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 23: [RF12: Alta de Empresas (Multiempresa)](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 24: [RF13: Autenticación y Recuperación de Contraseña](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 25: [RF14: Consulta de Logs y Auditoría](Anexo-I-Requisitos-Funcionales.md)
- Cuadro 26: [RNF01: Usabilidad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 27: [RNF02: Escalabilidad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 28: [RNF03: Confiabilidad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 29: [RNF04: Seguridad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 30: [RNF05: Aislamiento de datos entre empresas](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 31: [RNF06: Rendimiento](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 32: [RNF07: Disponibilidad y Observabilidad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 33: [RNF08: Mantenibilidad](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 34: [RNF09: Costo / Eficiencia Operativa](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 35: [Catálogo Consolidado de Reglas de Negocio](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 36: [Trazabilidad de requerimientos funcionales](Anexo-I-Requisitos-No-Funcionales.md)
- Cuadro 37: [Requerimientos fuera de alcance](Anexo-I-Apendices.md)

---

[Índice del anexo](Anexo-I-Requerimientos.md) · [Siguiente →](Anexo-I-Introduccion.md)
