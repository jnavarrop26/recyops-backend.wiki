# Anexo II · Diseño del Sistema

**Anexo II - Diseño del Sistema**  
Práctica de Ingeniería IV

José Antonio Navarro Parody, Julian Andrés Castellanos Pinzón, Kevin López González, Nicolas Cruz y Baldwin J, Palencia Serrano.  
Estudiante Ingeniería de Sistemas, Universidad Central. Facultad de Ingeniería y Ciencias Básicas (FICB).

Documento original: [PDF del Anexo II](archivos/anexo-ii-diseno.pdf). Vista técnica en esta wiki: [Arquitectura](Arquitectura.md).

## Contenido

- [Anexo II · Introducción](Anexo-II-Introduccion.md)
  - [1. Introducción](Anexo-II-Introduccion.md#1-introducción)
    - [1.1. Propósito del Documento](Anexo-II-Introduccion.md#11-propósito-del-documento)
    - [1.2. Alcance del Tema](Anexo-II-Introduccion.md#12-alcance-del-tema)
    - [1.3. Definiciones, Acrónimos y Abreviaturas](Anexo-II-Introduccion.md#13-definiciones-acrónimos-y-abreviaturas)
    - [1.4. Referencias](Anexo-II-Introduccion.md#14-referencias)
    - [1.5. Resumen](Anexo-II-Introduccion.md#15-resumen)
- [Anexo II · Grupos de interés, contexto y estructura estática](Anexo-II-Estructura-Estatica.md)
  - [2. Diseño](Anexo-II-Estructura-Estatica.md#2-diseño)
    - [2.1. Preocupación de los Grupos de Interés](Anexo-II-Estructura-Estatica.md#21-preocupación-de-los-grupos-de-interés)
    - [2.2. Puntos de Vista Seleccionados](Anexo-II-Estructura-Estatica.md#22-puntos-de-vista-seleccionados)
      - [2.2.1. Contexto](Anexo-II-Estructura-Estatica.md#221-contexto)
      - [2.2.2. Composición: Estructura Estática](Anexo-II-Estructura-Estatica.md#222-composición-estructura-estática)
- [Anexo II · Comportamiento dinámico](Anexo-II-Comportamiento-Dinamico.md)
      - [2.2.3. Composición: Comportamiento Dinámico](Anexo-II-Comportamiento-Dinamico.md#223-composición-comportamiento-dinámico)
- [Anexo II · Dependencias, información y patrones](Anexo-II-Dependencias-e-Informacion.md)
      - [2.2.4. Dependencias](Anexo-II-Dependencias-e-Informacion.md#224-dependencias)
      - [2.2.5. Información](Anexo-II-Dependencias-e-Informacion.md#225-información)
      - [2.2.6. Patrones](Anexo-II-Dependencias-e-Informacion.md#226-patrones)
- [Anexo II · Interfaz, estados, algoritmos y recursos](Anexo-II-Interfaz-y-Algoritmos.md)
      - [2.2.7. Interfaz](Anexo-II-Interfaz-y-Algoritmos.md#227-interfaz)
      - [2.2.8. Dinámica de Estados](Anexo-II-Interfaz-y-Algoritmos.md#228-dinámica-de-estados)
      - [2.2.9. Algoritmos](Anexo-II-Interfaz-y-Algoritmos.md#229-algoritmos)
      - [2.2.10. Recursos](Anexo-II-Interfaz-y-Algoritmos.md#2210-recursos)
- [Anexo II · Arquitectura y referencias](Anexo-II-Arquitectura.md)
  - [3. Arquitectura](Anexo-II-Arquitectura.md#3-arquitectura)
    - [3.1. Estilo Arquitectónico](Anexo-II-Arquitectura.md#31-estilo-arquitectónico)
    - [3.2. Aislamiento Multiempresa](Anexo-II-Arquitectura.md#32-aislamiento-multiempresa)
    - [3.3. Decisiones de Arquitectura Registradas](Anexo-II-Arquitectura.md#33-decisiones-de-arquitectura-registradas)
    - [3.4. Vista de Despliegue](Anexo-II-Arquitectura.md#34-vista-de-despliegue)
    - [3.5. Limitaciones Conocidas y Trabajo Futuro](Anexo-II-Arquitectura.md#35-limitaciones-conocidas-y-trabajo-futuro)

## Historial de Revisiones

**Cuadro 1:** Historial de Cambios

| **Nombre** | **Fecha** | **Motivo de los cambios** | **Versión** |
|---|---|---|---|
| Equipo de desarrollo | 2025 | Versión inicial del diseño (SICOFAR-K) | 1.0 |
| Equipo de desarrollo | 2026-09-25 | Actualización del diseño a la arquitectura implementada de RecyOps: multi-tenancy por esquema, Supabase Auth, Flyway (ADR-001), endurecimiento de seguridad (ADR-002), rediseño de entregas e inventario dependiente de ingresos | 2.0 |

## Índice de figuras

- Figura 1: [Diagrama de contexto de RecyOps](Anexo-II-Estructura-Estatica.md)
- Figura 2: [CU-001 Registrar Ingreso de Material](Anexo-II-Estructura-Estatica.md)
- Figura 3: [CU-002 Emitir Recibo](Anexo-II-Estructura-Estatica.md)
- Figura 4: [CU-003 Controlar Material Procesado](Anexo-II-Estructura-Estatica.md)
- Figura 5: [CU-004 Gestionar Inventario MultiEtapa](Anexo-II-Estructura-Estatica.md)
- Figura 6: [CU-005 Generar Reportes](Anexo-II-Estructura-Estatica.md)
- Figura 7: [CU-006 Administrar Acceso y Roles (RBAC)](Anexo-II-Estructura-Estatica.md)
- Figura 8: [CU-007 Gestionar Notificaciones y Alertas](Anexo-II-Estructura-Estatica.md)
- Figura 9: [Diagrama de componentes del backend](Anexo-II-Estructura-Estatica.md)
- Figura 10: [Diagrama de paquetes](Anexo-II-Estructura-Estatica.md)
- Figura 11: [Diagrama de clases del dominio](Anexo-II-Estructura-Estatica.md)
- Figura 12: [Actividad: flujo general](Anexo-II-Comportamiento-Dinamico.md)
- Figura 13: [Actividad: registro de ingreso de material](Anexo-II-Comportamiento-Dinamico.md)
- Figura 14: [Actividad: gestión de entregas](Anexo-II-Comportamiento-Dinamico.md)
- Figura 15: [Actividad: movimientos de inventario](Anexo-II-Comportamiento-Dinamico.md)
- Figura 16: [Actividad: provisionamiento de una empresa](Anexo-II-Comportamiento-Dinamico.md)
- Figura 17: [Actividad: cambio de estado de una tarea](Anexo-II-Comportamiento-Dinamico.md)
- Figura 18: [Secuencia: registro de ingreso con resolución de empresa](Anexo-II-Comportamiento-Dinamico.md)
- Figura 19: [Secuencia: inicio de sesión delegado a Supabase Auth](Anexo-II-Comportamiento-Dinamico.md)
- Figura 20: [Secuencia: provisionamiento de una empresa](Anexo-II-Comportamiento-Dinamico.md)
- Figura 21: [Estados de una entrega](Anexo-II-Interfaz-y-Algoritmos.md)
- Figura 22: [Estados de una tarea](Anexo-II-Interfaz-y-Algoritmos.md)

## Índice de cuadros

- Cuadro 1: [Historial de Cambios](Anexo-II-Diseno-del-Sistema.md)
- Cuadro 2: [Definiciones, Acrónimos y Abreviaturas](Anexo-II-Introduccion.md)
- Cuadro 3: [Referencia de Norma ISO/IEC/IEEE 42010:2011](Anexo-II-Introduccion.md)
- Cuadro 4: [Documentos de decisión y diseño del proyecto](Anexo-II-Introduccion.md)
- Cuadro 5: [Listado de Casos de Uso](Anexo-II-Estructura-Estatica.md)
- Cuadro 6: [Estructura interna de un módulo de dominio](Anexo-II-Estructura-Estatica.md)
- Cuadro 7: [Dependencias del backend](Anexo-II-Dependencias-e-Informacion.md)
- Cuadro 8: [Tablas del esquema de cada empresa](Anexo-II-Dependencias-e-Informacion.md)
- Cuadro 9: [Migraciones del esquema de empresa](Anexo-II-Dependencias-e-Informacion.md)
- Cuadro 10: [Recursos de la API REST](Anexo-II-Interfaz-y-Algoritmos.md)
- Cuadro 11: [Códigos de estado HTTP](Anexo-II-Interfaz-y-Algoritmos.md)
- Cuadro 12: [Estados del resto de entidades](Anexo-II-Interfaz-y-Algoritmos.md)
- Cuadro 13: [Recursos técnicos](Anexo-II-Interfaz-y-Algoritmos.md)
- Cuadro 14: [Resumen de decisiones de arquitectura](Anexo-II-Arquitectura.md)

---

[Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Introduccion.md)
