# Anexo II · Introducción

## 1. Introducción

### 1.1. Propósito del Documento

Este documento describe el diseño arquitectónico de RecyOps, la plataforma de gestión operativa para empresas de reciclaje que evolucionó a partir del proyecto SICOFAR-K [(Navarro, 2025)](Anexo-II-Arquitectura.md#referencias). Presenta la estructura, los componentes y el comportamiento del sistema tal como están implementados en la versión 0.1.0 del backend, y está dirigido a desarrolladores, arquitectos de software y personal técnico que participan en su construcción, pruebas y mantenimiento [(Navarro et al., 2026)](Anexo-II-Arquitectura.md#referencias).

### 1.2. Alcance del Tema

El documento cubre el backend `recyops-api` (Spring Boot) y su relación con el frontend web, el proveedor de identidad (Supabase Auth), la base de datos PostgreSQL multiempresa y el stack de observabilidad. Incluye los diagramas UML de estructura estática y comportamiento dinámico, las dependencias, el modelo de información, los patrones aplicados, la interfaz REST, la dinámica de estados, los algoritmos de negocio y los recursos técnicos. Las decisiones de arquitectura se toman de los registros de decisión (ADR) del repositorio [(Equipo RecyOps, 2026a, 2026b)](Anexo-II-Arquitectura.md#referencias). Las integraciones que hoy solo están planificadas se señalan de forma explícita como trabajo futuro.

### 1.3. Definiciones, Acrónimos y Abreviaturas

**Cuadro 2:** Definiciones, Acrónimos y Abreviaturas

| **Término** | **Definición** |
|---|---|
| RecyOps | Plataforma multiempresa de gestión operativa para empresas de reciclaje: ingresos, inventario, bodegas, entregas, convenios, tareas y equipo de trabajo |
| SICOFAR-K | Nombre inicial del proyecto: sistema de control y facturación para empresas de recolección y tratamiento de residuos plásticos en la localidad de Kennedy |
| Tenant / Empresa | Cliente de la plataforma. Cada empresa tiene su propio esquema de PostgreSQL |
| ADR | Architecture Decision Record (Registro de Decisión de Arquitectura) |
| API REST | Interfaz de programación basada en recursos HTTP |
| JWT | JSON Web Token, firmado con ES256 por Supabase Auth |
| JWKS | JSON Web Key Set: conjunto de llaves públicas para validar la firma del JWT |
| RBAC | Role-Based Access Control (Control de Acceso Basado en Roles) |
| DTO | Data Transfer Object. En el proyecto: `Cuerpo*` (petición) y `Respuesta*` (respuesta) |
| JPA | Jakarta Persistence API, implementada con Hibernate |
| AOP | Programación Orientada a Aspectos |
| SPA | Single Page Application (frontend React) |
| UML | Unified Modeling Language (Lenguaje Unificado de Modelado) |
| CU | Caso de Uso |

### 1.4. Referencias

**Cuadro 3:** Referencia de Norma ISO/IEC/IEEE 42010:2011

| **Campo** | **Descripción** |
|---|---|
| **Norma** | ISO/IEC/IEEE 42010:2011 |
| **Título** | Systems and software engineering — Architecture description |
| **Organización** | ISO/IEC/IEEE |
| **Año de publicación** | 2011 |
| **Propósito** | Establece requisitos para la estructura y expresión de descripciones arquitectónicas de sistemas y software |
| **Alcance** | Define conceptos arquitectónicos, establece prácticas para describir arquitecturas, y especifica requisitos para marcos de descripción arquitectónica |
| **Aplicación en el proyecto** | Guía para organizar este documento en grupos de interés, preocupaciones y puntos de vista |

Además de la norma, el diseño se apoya en los siguientes documentos internos del repositorio:

**Cuadro 4:** Documentos de decisión y diseño del proyecto

| **Documento** | **Contenido** |
|---|---|
| ADR-001 | Flyway para las migraciones multi-tenant [(Equipo RecyOps, 2026a)](Anexo-II-Arquitectura.md#referencias) |
| ADR-002 | Endurecimiento de seguridad y confiabilidad (Testcontainers, puerto de gestión, bloqueo optimista, timeouts, paginación, transacción de provisionamiento) [(Equipo RecyOps, 2026b)](Anexo-II-Arquitectura.md#referencias) |
| DOC-002 | Esquema multiempresa sobre Supabase |
| DOC-003 | Observabilidad con Prometheus y Grafana |
| DOC-008 | Plan de pruebas de software |
| DOC-009 | Estructura de carpetas del frontend y backend |

### 1.5. Resumen

RecyOps es un monolito modular en Spring Boot que expone una API REST sin estado, protegida con JWT de Supabase y aislada por empresa mediante un esquema de PostgreSQL por cliente. El documento describe primero el contexto y las preocupaciones de los grupos de interés; luego la estructura estática (casos de uso, componentes, paquetes y clases); después el comportamiento dinámico (actividades, secuencias y estados); y finalmente las dependencias, la información, los patrones, la interfaz, los algoritmos, los recursos y la vista arquitectónica con sus decisiones registradas.

---

[← Anterior](Anexo-II-Diseno-del-Sistema.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Estructura-Estatica.md)
