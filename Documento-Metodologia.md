# Metodología

El proyecto SICOFAR-K se desarrolló con el Proceso Unificado de Rational (RUP). La Tabla 1 resume, para cada fase, los artefactos producidos, sus responsables y los resultados obtenidos en la construcción de RecyOps.

## Metodología RUP

**Tabla 1.** *Artefactos, responsables y resultados por fase RUP — proyecto SICOFAR-K (producto RecyOps)*

| Fase RUP | Artefactos producidos | Responsables | Resultados |
|---|---|---|---|
| **Inicio** | • Documento de visión del proyecto<br>• Especificación inicial de requisitos (módulos de negocio identificados)<br>• Plan de proyecto preliminar<br>• Identificación de riesgos técnicos (multi-tenant, autenticación externa) | Equipo completo | • Alcance del sistema definido (gestión integral de planta de reciclaje)<br>• Viabilidad técnica confirmada<br>• Arquitectura candidata: Spring Boot + React, multi-tenant sobre Supabase |
| **Elaboración** | • Modelo de arquitectura (cadena de filtros, esquema-por-tenant)<br>• Modelo de datos inicial (migraciones Flyway `V1__esquema_base`)<br>• Casos de uso detallados por módulo<br>• Prototipo ejecutable de autenticación y multi-tenencia (`auth`, `tenant`, `usuario`) | Tech lead / arquitectura + Equipo completo | • Arquitectura base validada y estable<br>• Riesgos técnicos mitigados (JWT + Supabase, `search_path` por esquema)<br>• Modelo de datos aprobado para construcción |
| **Construcción** | • Código fuente completo por módulo (*controller/service/repository/entity*)<br>• Documentación técnica con diagramas Mermaid por módulo<br>• Colección de pruebas de API (Bruno)<br>• Migraciones de base de datos (`V1` a `V7`) | • **Nicolás** — `entrega`, `ingreso`<br>• **Julián** — `bodega`, `proveedor`<br>• **Baldwin** — `inventario`, `tarea`, `dashboard`, `log`<br>• **José** — `auth`, `tenant`, `usuario`, `material`, `convenio`, `platform` | • Sistema funcional completo (14 módulos de backend + frontend)<br>• Flujo de negocio operativo: ingreso → clasificación → inventario → entrega<br>• Documentación técnica por módulo lista para revisión de pares |
| **Transición** | • Manual de despliegue (`README.md`)<br>• Reporte de hallazgos cruzados entre módulos<br>• Documentación corregida tras revisión de pares (p. ej. `log.md`, `dashboard.md`, `inventario.md`)<br>• Plan de pruebas de aceptación | Equipo completo (revisión cruzada entre subequipos) | • Sistema listo para entrega final<br>• Inconsistencias detectadas y corregidas (p. ej. cobertura incompleta de `@LogTransaccional`, ceguera del dashboard a inventario recién ingresado)<br>• Documentación validada y consistente entre módulos |

## Arquitectura

### Arquitectura del Software

![Arquitectura general: frontend, backend por capas, PostgreSQL por esquema y servicios externos](images/documento/arquitectura-general.png)

**Figura 6.** *Arquitectura General del Sistema.* *Nota.* Una petición recorre el diagrama de arriba hacia abajo: el frontend la envía con el token emitido por Supabase Auth; el backend la filtra en su cadena de seguridad, la atiende por capas y solo accede al esquema de base de datos de la empresa del token. En verde, los componentes construidos en el proyecto; en gris, los servicios externos que RecyOps utiliza. Elaboración propia.

### Backend: Java con Spring Boot

Se ha seleccionado **Java con Spring Boot** para la construcción del backend debido a su robustez para construir servicios empresariales, alta escalabilidad y seguridad integrada. Spring Boot agiliza la configuración y despliegue de aplicaciones Java, permitiendo exponer endpoints REST, manejar validaciones, seguridad y acceso a datos de forma eficiente. Además, facilita la organización modular del código mediante capas de controlador, servicio y repositorio, con una clara separación de responsabilidades.

Entre sus funciones técnicas clave se encuentran:

- Implementación de lógica de negocio, reglas, orquestación de procesos y validación de datos.

- Integración con la base de datos y con Supabase Auth para la identidad de los usuarios.

- Autorización por roles, aislamiento por empresa y registro de las operaciones de negocio.

### Frontend: React con TypeScript

El frontend utiliza **React** junto con **TypeScript** para construir la iterfaz del cliente. React permite componer la interfaz con componentes reutilizables y altamente interactivos, facilitando la adaptación a distintos perfiles de usuario. TypeScript añade tipado estático y validación en tiempo de desarrollo, reduciendo errores en producción y mejorando la mantenibilidad del código.

Sus funciones técnicas clave incluyen:

- Renderizado dinámico de formularios, dashboards y reportes.

- Manejo de estado global y gestión de sesiones.

- Consumo eficiente de la API interna mediante Axios y manejo centralizado de errores.

### Comunicación: API REST Interna

El desacoplamiento entre frontend y backend se logra mediante una **API REST interna**. Todos los datos y comandos fluyen a través de endpoints autenticados bajo el prefijo `/api`, lo que permite evolucionar y desplegar ambas capas de manera independiente. La API expone los recursos del negocio (ingresos, entregas, inventario, convenios, materiales, bodegas, tareas, usuarios, tablero), validando permisos y ejecutando las reglas de negocio antes de cualquier operación sobre los datos. Los errores se devuelven con una estructura única y los listados están paginados. La API no tiene versionado en la ruta ni documentación OpenAPI; ambos quedan como trabajo futuro.

### Base de Datos: PostgreSQL

PostgreSQL es un sistema de gestión de bases de datos relacional de código abierto, reconocido por su robustez, conformidad con los estándares SQL y capacidades de extensión. Su elección en este proyecto se fundamenta en:

- **Fiabilidad y consistencia**: Garantía de integridad transaccional (ACID) completa.

- **Compatibilidad con estándares**: Cumple ampliamente con el estándar SQL y soporta tipos de datos avanzados.

- **Escalabilidad y rendimiento**: Índices avanzados, optimizador de consultas eficiente y soporte para particionamiento de tablas.

- **Esquemas**: permite aislar a cada empresa en su propio esquema dentro de una misma base de datos, que es la base del modelo multiempresa de RecyOps.

- **Seguridad**: autenticación por roles y cifrado en tránsito. PostgreSQL ofrece seguridad a nivel de fila (RLS), pero el proyecto no la usa: el aislamiento lo da el esquema de cada empresa.

### Identidad: Supabase Auth

La autenticación se delega en Supabase Auth, que emite tokens JWT firmados con ES256. El backend no almacena contraseñas: valida la firma del token contra las llaves públicas del proveedor y lee de él el rol del usuario y la empresa a la que pertenece. Esta decisión reduce la superficie de seguridad del sistema y permite recuperar contraseñas sin lógica propia.

### Migraciones: Flyway

Los cambios del modelo de datos se versionan con Flyway. Como cada empresa tiene su propio esquema, las migraciones se ejecutan una vez por esquema y cada uno guarda su propio historial de versiones; al dar de alta una empresa nueva, su esquema recibe todas las migraciones automáticamente (Equipo SICOFAR-K, 2026a).

## Herramientas y Flujo de Trabajo

### Gestión de Versiones con Git

El código fuente de todos los componentes (frontend y backend) se gestiona en repositorios Git, asegurando trazabilidad de cambios y control de versiones. Se mantiene un historial claro de commits, facilitando la colaboración, la auditoría y la recuperación ante errores.

### Flujo de Ramas

Se usa una versión simplificada de Git Flow con dos ramas principales:

- `main`: versión estable, etiquetada con versionamiento semántico.

- `develop`: integración de nuevas funcionalidades.

Este flujo permite que múltiples desarrolladores trabajen en paralelo sin interferencias, facilita el testing incremental y asegura entregas ordenadas y predecibles. Los merges y revisiones de código se realizan mediante pull requests, con revisiones cruzadas y validación automática de pruebas antes de integrar cambios a ramas principales.

### Gestión y Repositorio (GitHub)

La gestión integral del proyecto se realiza a través de **GitHub Projects**, aprovechando sus capacidades para organizar tareas, sprints y seguimiento de progreso mediante tableros Kanban personalizables. Esta herramienta permite vincular directamente *issues*, *pull requests* y *milestones* con las fases e iteraciones de RUP, facilitando la trazabilidad entre la planificación y la ejecución técnica.

Todo el almacenamiento del proyecto — código fuente, documentación técnica, artefactos de diseño y entregables de cada fase — se centraliza en **GitHub** como repositorio principal, con carpetas específicas para cada disciplina de RUP y las ramas `main` y `develop`. El backend y el frontend de RecyOps viven en repositorios separados (`recyops-backend` y `recyops`) (Navarro Parody et al., 2026).

---

Anterior: [Marco teórico](Documento-Marco-Teorico.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Desarrollo](Documento-Desarrollo.md)
