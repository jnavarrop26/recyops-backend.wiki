# Marco Teórico

Cada fundamento de esta sección se presenta con tres elementos: el concepto teórico, la decisión de diseño que motivó en el proyecto SICOFAR-K y el componente de RecyOps que la materializa.

## Fundamentos de Ingeniería de Software

### Ingeniería de Software

Sommerville define la ingeniería de software como la disciplina que abarca todos los aspectos de la producción de software: especificación, desarrollo, validación y evolución (Sommerville, 2011). De sus fundamentos, este proyecto retoma dos principios rectores: la especificación rigurosa de requisitos como base del diseño, y la separación entre los procesos de desarrollo y de validación como garantía de confiabilidad.

- **Concepto teórico:** las cuatro actividades de Sommerville (especificación, desarrollo, validación, evolución) (Sommerville, 2011).

- **Decisión de diseño:** adoptar RUP como metodología, que organiza estas actividades en fases iterativas (Inicio, Elaboración, Construcción, Transición).

- **Componente implementado:** el Anexo I (ERS bajo IEEE 830) para la especificación, y el ciclo de iteraciones gestionado en GitHub Projects para el desarrollo, la validación y la evolución.

### Calidad de Software

La norma ISO/IEC 25010 define la calidad del software mediante características medibles del producto (ISO 25000, 2023; ISO/IEC, 2011). De su modelo, este proyecto prioriza tres características directamente verificables: *confiabilidad*, *eficiencia de desempeño* y *mantenibilidad*, por ser las que mejor responden a los riesgos identificados en el problema (integridad de los datos transaccionales y evolución del sistema). A ellas se suma la *seguridad*, por tratarse de una plataforma que aloja datos de varias empresas.

- **Concepto teórico:** características de calidad del producto y aseguramiento de la calidad mediante pruebas en varios niveles.

- **Decisión de diseño:** definir criterios de aceptación medibles como requisitos no funcionales, en lugar de metas cualitativas.

- **Componente implementado:** RNF01–RNF09 (Anexo I), con umbrales concretos: cobertura de pruebas de la capa de servicio igual o superior al 70 %, tiempo de respuesta P95 del registro de ingresos menor a 800 ms, listados paginados con un máximo de 100 elementos y aislamiento total de datos entre empresas.

### Programación Orientada a Objetos y Control de Versiones

La programación orientada a objetos (POO) permite modelar entidades del dominio mediante encapsulamiento, herencia, polimorfismo y abstracción. El control de versiones distribuido con Git, junto con un flujo de ramas definido, estructura la colaboración del equipo.

- **Concepto teórico:** modelado del dominio mediante clases.

- **Decisión de diseño:** mapear las entidades del negocio directamente a clases anotadas con JPA, con nombres en español que coinciden con el vocabulario de la bodega.

- **Componente implementado:** 15 entidades JPA, entre ellas `IngresoMaterial`, `DetalleIngreso`, `Entrega`, `LineaEntrega`, `LineaInventario`, `MovimientoInventario`, `Bodega`, `Material`, `Convenio` y `Tarea`, sobre PostgreSQL.

<!-- -->

- **Concepto teórico:** flujo de ramas para el desarrollo colaborativo controlado.

- **Decisión de diseño:** simplificar el modelo clásico de Git Flow a dos ramas principales, dado el tamaño del equipo, evitando ramas *release*/*hotfix* innecesarias para el alcance del proyecto.

- **Componente implementado:** ramas `main` (versión estable) y `develop` (integración), con revisión mediante *pull requests* en GitHub y versionamiento semántico registrado en un `CHANGELOG`.

## Arquitectura y Diseño de Software

### Arquitectura Limpia y Principios SOLID

Martin define la arquitectura de software como el conjunto de decisiones de alto nivel costosas de cambiar, cuyo propósito es minimizar el esfuerzo de mantenimiento a largo plazo (Martin, 2017). La Regla de Dependencia establece que las capas internas (reglas de negocio) no deben depender de las capas externas (frameworks, base de datos).

De los cinco principios SOLID, dos guían directamente las decisiones estructurales del sistema: el **Principio de Responsabilidad Única** (SRP) y el **Principio de Inversión de Dependencias** (DIP).

- **Concepto teórico:** DIP — los módulos de alto nivel no deben depender de detalles de bajo nivel; ambos dependen de abstracciones.

- **Decisión de diseño:** organizar el código por módulo de dominio y, dentro de cada módulo, separar controlador, servicio y repositorio, definiendo el servicio mediante una interfaz desacoplada de su implementación.

- **Componente implementado:** 14 controladores REST, 13 interfaces de servicio con sus implementaciones (p. ej. `InventarioService` → `InventarioServiceImpl`) y 13 repositorios. Los módulos se comunican entre sí solo a través de las interfaces de servicio.

<!-- -->

- **Concepto teórico:** SRP — una clase debe tener una única razón para cambiar.

- **Decisión de diseño:** centralizar el manejo de errores fuera de los controladores, para que ningún endpoint duplique la traducción de excepciones a respuestas HTTP.

- **Componente implementado:** `ManejadorGlobalExcepciones` (`@RestControllerAdvice`) y una jerarquía de excepciones de negocio que heredan de `ExcepcionRecyOps`, cada una con su estado HTTP, como `StockInvalidoException` o `TransicionEstadoInvalidaException`.

### Patrón Repository y Transferencia de Datos

El patrón Repository media entre el dominio y la capa de persistencia, actuando como una colección en memoria de objetos de dominio.

- **Concepto teórico:** patrón Repository — desacoplar la lógica de negocio del acceso a datos.

- **Decisión de diseño:** delegar la persistencia a interfaces de repositorio de Spring Data JPA, evitando SQL embebido en la capa de servicio.

- **Componente implementado:** 13 repositorios (p. ej. `LineaInventarioRepository`, `EntregaRepository`).

<!-- -->

- **Concepto teórico:** patrón DTO (Data Transfer Object) — exponer solo los datos necesarios en cada operación, sin acoplar la API a la estructura interna de las entidades.

- **Decisión de diseño:** nunca serializar entidades JPA en las respuestas HTTP; usar *records* de Java inmutables para la entrada (`Cuerpo*`) y la salida (`Respuesta*`).

- **Componente implementado:** 49 DTOs, por ejemplo `CuerpoIngreso` y `RespuestaIngreso`; la conversión desde la entidad se hace con métodos de fábrica en el propio *record*.

### Arquitectura Multiempresa (Multi-tenant) y SaaS

Un sistema SaaS atiende a varios clientes desde una sola instalación. Existen tres estrategias clásicas para aislar sus datos: una base de datos por cliente, un esquema por cliente o tablas compartidas con una columna que identifica al cliente.

- **Concepto teórico:** aislamiento de datos entre clientes (*tenants*) en una plataforma compartida.

- **Decisión de diseño:** un esquema de PostgreSQL por empresa. Da aislamiento a nivel de base de datos sin repetir filtros en cada consulta y sin multiplicar los costos de un proyecto de base de datos por cliente.

- **Componente implementado:** la empresa viaja en el token de sesión; un filtro la guarda por petición y Hibernate fija el `search_path` de la conexión. Las migraciones se aplican a cada esquema con Flyway (Equipo SICOFAR-K, 2026a).

### Lenguaje Unificado de Modelado (UML)

El UML es un lenguaje gráfico estandarizado para especificar y documentar los artefactos de un sistema de software (Rumbaugh et al., 2005).

- **Concepto teórico:** diagramas de casos de uso, clases, actividad, secuencia y estados como herramientas de especificación y documentación.

- **Decisión de diseño:** documentar cada aspecto del sistema con el diagrama que mejor evidencia su comportamiento: casos de uso para el alcance funcional, clases y paquetes para la estructura, actividad y secuencia para los flujos, y estados para los ciclos de vida.

- **Componente implementado:** casos de uso UC01–UC07 y su matriz de trazabilidad (Sección [Casos de Uso y Matriz de Trazabilidad](Documento-Desarrollo.md)); diagramas de contexto, componentes, paquetes, clases, actividad, secuencia y estados (Anexo II).

### Modelo RUP

El Proceso Unificado de Rational (RUP) es un proceso de desarrollo iterativo e incremental, guiado por casos de uso y centrado en la arquitectura. Se organiza en cuatro fases — Inicio, Elaboración, Construcción y Transición — que se recorren a través de disciplinas como requisitos, análisis y diseño, implementación y pruebas. Cada fase termina en un hito que confirma que el proyecto puede avanzar.

- **Concepto teórico:** desarrollo iterativo con la arquitectura validada temprano, en la fase de Elaboración, para reducir los riesgos técnicos antes de construir.

- **Decisión de diseño:** validar primero los riesgos más altos del producto — autenticación externa y aislamiento multiempresa — con un prototipo ejecutable, antes de construir los módulos de negocio.

- **Componente implementado:** los módulos `auth`, `tenant` y `usuario` se construyeron en la Elaboración, y los módulos de negocio en la Construcción ([Tabla 1](Documento-Metodologia.md)).

### Diseño y Gestión de Bases de Datos Relacionales

Se toma como referencia el enfoque de Hao y Tsikerdekis (Hao & Tsikerdekis, 2024) para el modelado y la normalización de bases de datos relacionales sobre PostgreSQL.

- **Concepto teórico:** normalización e integridad referencial como garantía de consistencia de los datos.

- **Decisión de diseño:** modelo normalizado hasta tercera forma normal, con los encabezados separados de sus líneas (ingreso y detalles, entrega y líneas, línea de inventario y movimientos). Los estados y tipos se representan como enumeraciones de Java persistidas como texto y protegidas con restricciones `CHECK`; las categorías, resinas y colores de los materiales, que sí cambian, se guardan como catálogo en una tabla.

- **Componente implementado:** 15 tablas por empresa más el directorio de empresas en el esquema `public`, versionadas en siete migraciones de Flyway (V1–V7).

## Estándares y Normativas

### IEEE 830: Especificación de Requisitos de Software

El estándar IEEE 830-1998 describe las cualidades de una buena especificación de requisitos: completa, consistente, no ambigua, verificable, modificable y rastreable (“IEEE Recommended Practice for Software Requirements Specifications”, 1998).

- **Concepto teórico:** trazabilidad y verificabilidad de los requisitos.

- **Decisión de diseño:** redactar cada requisito con criterios de aceptación verificables, indicar su estado de implementación y vincularlo con los casos de uso y los módulos que lo materializan.

- **Componente implementado:** RF01–RF14 y RNF01–RNF09 (Anexo I), con matriz de trazabilidad hacia módulos y recursos de la API.

### ISO/IEC 25010: Modelo de Calidad

De la familia SQuaRE, este proyecto aplica ISO/IEC 25010 como base del plan de pruebas, evaluando las características de confiabilidad, eficiencia de desempeño, mantenibilidad y seguridad.

- **Concepto teórico:** evaluación de la calidad del producto mediante características medibles.

- **Decisión de diseño:** definir el plan de pruebas en función de métricas objetivas en lugar de una validación funcional exclusivamente manual.

- **Componente implementado:** plan de pruebas con métricas de cobertura (JaCoCo), escenarios por capa y brechas identificadas.

### Registros de Decisión de Arquitectura (ADR)

Un ADR documenta una decisión de arquitectura, su contexto, las alternativas consideradas y sus consecuencias, de modo que el razonamiento no se pierda en el historial de cambios.

- **Concepto teórico:** la arquitectura como conjunto de decisiones explícitas y justificadas.

- **Decisión de diseño:** registrar como ADR toda decisión que afecte la estructura, la seguridad o la confiabilidad del sistema.

- **Componente implementado:** ADR-001, migraciones multiempresa con Flyway (Equipo SICOFAR-K, 2026a), y ADR-002, endurecimiento de seguridad y confiabilidad (Equipo SICOFAR-K, 2026b).

## Gestión de Inventarios

### Fundamentos de Gestión de Inventarios

La gestión de inventarios es crítica en el sector del reciclaje, donde la trazabilidad del material y su valoración precisa determinan la viabilidad económica de la bodega (Morales Piñero, 2020). De sus conceptos fundamentales, dos se traducen directamente en el sistema: la unidad de inventario como combinación única de ubicación y artículo, y la trazabilidad de cada cambio de existencias.

- **Concepto teórico:** trazabilidad de materiales — rastrear el origen, la transformación y el destino de cada cantidad de material.

- **Decisión de diseño:** llevar el stock por bodega y material, y registrar cada cambio como un movimiento inmutable con su origen (ingreso, entrega, ajuste o merma), la cantidad anterior, la nueva y el usuario. El inventario no se edita directamente: depende de las operaciones.

- **Componente implementado:** entidades `LineaInventario` y `MovimientoInventario`, con bloqueo optimista para evitar actualizaciones perdidas (Equipo SICOFAR-K, 2026b).

Los métodos de valoración de inventario (FIFO, LIFO, promedio ponderado) tienen implicaciones contables relevantes dada la fluctuación de precios de materiales como plástico, papel y metal (Espejo González, 2022). RecyOps registra el precio por kilo en cada ingreso, lo que deja la base para aplicar cualquiera de estos métodos en una versión futura.

### Sistemas de Gestión de Inventarios

Los sistemas de información aplicados a los inventarios van desde los ERP, que integran todos los procesos de la organización, hasta los WMS, especializados en la operación del almacén, y las soluciones verticales para un sector. Los ERP y WMS generales resultan sobredimensionados y costosos para una bodega de reciclaje pequeña o mediana, mientras que las soluciones verticales existentes para reciclaje, como las revisadas en el estado del arte, están orientadas a la chatarra o a mercados de otros países. RecyOps se ubica como una solución vertical para el reciclaje colombiano, con el alcance de un WMS simple: existencias por bodega, movimientos y umbrales mínimos y máximos.

### Proyectos de Referencia Open Source

Se revisaron tres sistemas de código abierto para contrastar decisiones de arquitectura, no como dependencias del proyecto: InvenTree (Python/Django, control de stock de bajo nivel), Part-DB (PHP/Symfony, gestión de proyectos con BOM) y OpenBoxes (trazabilidad y cumplimiento regulatorio en la cadena de suministro). De los tres, OpenBoxes es la referencia más cercana al dominio de RecyOps por su énfasis en trazabilidad, aunque se orienta originalmente al sector salud.

## Marco Conceptual

A continuación se definen los conceptos clave empleados a lo largo de este trabajo:

- **SICOFAR-K:** Nombre del proyecto académico descrito en este documento.

- **RecyOps:** Nombre de la plataforma SaaS que resulta del proyecto SICOFAR-K.

- **SaaS (Software as a Service):** Modelo en el que el software se ofrece como servicio a través de internet, sin instalación en los equipos del cliente.

- **Multiempresa (multi-tenant):** Arquitectura en la que una sola instalación atiende a varios clientes con sus datos aislados.

- **SKU (Stock Keeping Unit):** Código único que identifica un artículo dentro del inventario. En RecyOps, la unidad de inventario es la combinación de bodega y material.

- **Trazabilidad:** Capacidad de rastrear el origen, la transformación y el destino de un material a lo largo de la cadena de valor.

- **Bodega de reciclaje:** Establecimiento donde se acopian, clasifican y comercializan materiales reciclables (plástico, papel, metal, etc.).

- **ERP (Enterprise Resource Planning):** Sistema integrado de gestión que centraliza los procesos de negocio de una organización.

- **WMS (Warehouse Management System):** Sistema especializado en la gestión operativa de bodegas y almacenes.

- **Arquitectura Limpia:** Enfoque de diseño de software que separa las reglas de negocio de los detalles de implementación (frameworks, bases de datos).

- **ADR (Architecture Decision Record):** Documento breve que registra una decisión de arquitectura con su contexto y sus consecuencias.

- **DIAN:** Dirección de Impuestos y Aduanas Nacionales de Colombia, entidad reguladora de la facturación electrónica.

---

Anterior: [Pregunta generadora y objetivos](Documento-Pregunta-y-Objetivos.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Metodología](Documento-Metodologia.md)
