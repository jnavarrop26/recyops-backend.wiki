# Desarrollo

Esta sección describe cómo el proyecto SICOFAR-K construyó RecyOps: el análisis de requerimientos, el diseño del sistema, la implementación y las pruebas.

## Análisis de Requerimientos

### Formato de Toma de Requerimientos

Para la elaboración de la **Especificación de Requisitos de Software (ERS)** se adoptó como guía el estándar **IEEE Std 830-1998**, *IEEE Recommended Practice for Software Requirements Specifications* (“IEEE Recommended Practice for Software Requirements Specifications”, 1998), que proporciona la estructura, el contenido y las características recomendadas para documentar requisitos de forma clara, completa y trazable.

### Recolección de Requerimientos Funcionales

A partir de entrevistas al personal de la bodega de reciclaje REMAREK se recolectó la información base para definir los requerimientos funcionales. La primera versión de la ERS identificó siete requerimientos (registro de ingresos, facturación, trazabilidad del procesamiento, inventario, reportes, control de acceso y alertas). Al evolucionar el producto hacia una plataforma multiempresa, la versión 2.0 amplío la especificación a catorce requerimientos y redefinió la facturación como pago y recibo del ingreso, dejando la facturación electrónica fuera del alcance (Tabla 2).

**Tabla 2.** *Resumen de requerimientos funcionales de RecyOps*

| ID | Requerimiento | Estado |
|---|---|---|
| RF01 | Registro de ingresos de material (pesaje, precio y total) | Implementado |
| RF02 | Pago y recibo de ingresos | Implementado |
| RF03 | Gestión de entregas bajo convenio con flujo de estados | Implementado |
| RF04 | Inventario por bodega y material, con ajustes, mermas e historial | Implementado |
| RF05 | Tablero y reportes exportables a PDF y Excel | Implementado |
| RF06 | Control de acceso basado en roles | Implementado |
| RF07 | Alertas de stock bajo | Parcial |
| RF08 | Catálogo de bodegas y materiales | Implementado |
| RF09 | Proveedores y convenios | Implementado |
| RF10 | Tareas del personal | Implementado |
| RF11 | Gestión de trabajadores | Implementado |
| RF12 | Alta de empresas (multiempresa) | Implementado |
| RF13 | Autenticación y recuperación de contraseña | Implementado |
| RF14 | Consulta de logs y auditoría | Implementado |

### Recolección de Requerimientos No Funcionales

Se definieron nueve requerimientos no funcionales (RNF01–RNF09) con criterios medibles: usabilidad, escalabilidad, confiabilidad, seguridad, aislamiento de datos entre empresas, rendimiento, disponibilidad y observabilidad, mantenibilidad y costo. Entre sus umbrales están un tiempo de respuesta P95 menor a 800 ms para el registro de ingresos, listados paginados con un máximo de 100 elementos, cobertura de pruebas de la capa de servicio de al menos 70 % y ninguna actualización perdida en el inventario.

### Especificación de Requerimientos de Software (Anexo I)

La ERS completa se encuentra en el **Anexo I**. Define RF01–RF14 y RNF01–RNF09 con criterios de aceptación, prioridad y estado de implementación; incluye el catálogo de reglas de negocio, la matriz de trazabilidad hacia módulos y recursos de la API, y los requerimientos que quedaron fuera de alcance.

### Historias de Usuario

Se definieron siete historias de usuario (HU-001–HU-007), una por cada caso de uso principal, siguiendo el formato *“Como [rol], quiero [acción], para [beneficio]”*. Cada historia incluye escenarios de éxito, escenarios de fallo y criterios de aceptación verificables.

### Casos de Uso y Matriz de Trazabilidad

Los siete casos de uso definidos en la fase de Inicio (UC01–UC07) se mantienen como la visión funcional del producto. La Tabla 3 los relaciona con los requerimientos de la ERS versión 2.0 y con el módulo de RecyOps que los implementa. Los requerimientos RF08, RF09, RF10, RF12 y RF14 surgieron al ampliar el producto y no tienen un caso de uso original.

**Tabla 3.** *Matriz de trazabilidad entre casos de uso, requerimientos y módulos*

| Caso de uso | RF | Módulo | Estado |
|---|---|---|---|
| UC01 Registrar ingreso de material | RF01 | `ingreso`, `inventario` | Implementado |
| UC02 Emitir recibo | RF02 | `ingreso` | Implementado |
| UC03 Controlar material procesado | RF03 | `entrega`, `convenio` | Implementado |
| UC04 Gestionar inventario | RF04 | `inventario` | Implementado |
| UC05 Generar reportes | RF05 | `dashboard`, reportes (frontend) | Implementado |
| UC06 Administrar accesos y roles | RF06, RF11, RF13 | `auth`, `usuario`, `config` | Implementado |
| UC07 Gestionar notificaciones y alertas | RF07 | `inventario`, `dashboard` | Parcial |
| — | RF08 | `bodega`, `material` | Implementado |
| — | RF09 | `proveedor`, `convenio` | Implementado |
| — | RF10 | `tarea` | Implementado |
| — | RF12 | `platform`, `tenant` | Implementado |
| — | RF14 | `log` | Implementado |

## Diseño del Sistema

El diseño se documentó con diagramas UML 2.5 y registros de decisión de arquitectura. Esta sección presenta las vistas principales; el detalle completo está en el **Anexo II**.

### Contexto

RecyOps se usa desde el navegador a través de una aplicación web que consume la API REST del backend. La identidad se delega en Supabase Auth, los datos residen en PostgreSQL con un esquema por empresa, y Prometheus y Grafana supervisan el servicio (Figura 7).

![Diagrama de contexto de RecyOps con actores y sistemas externos](images/documento/contexto.png)

**Figura 7.** *Diagrama de contexto de RecyOps.* *Nota.* Actores, sistemas externos y canales de comunicación de la plataforma. Elaboración propia.

### Arquitectura y Componentes

La arquitectura general separa el frontend, organizado por componentes, del backend, organizado por capas ([Figura 6](Documento-Metodologia.md), en la Metodología). Dentro del backend, cada petición atraviesa una cadena de filtros — límite de peticiones, validación del token, autorización por rol y resolución de la empresa — antes de llegar al módulo de negocio (Figura 8).

![Diagrama de componentes del backend con la cadena de filtros y los módulos de dominio](images/documento/componentes.png)

**Figura 8.** *Diagrama de componentes del backend.* *Nota.* Cadena de filtros, módulos de dominio, componentes transversales y resolución del esquema de la empresa. Elaboración propia.

### Paquetes y Clases

El código se organiza por dominio: el paquete raíz `com.recyops.api` contiene un paquete por módulo de negocio (`ingreso`, `entrega`, `inventario`, `convenio`, `bodega`, `material`, `proveedor`, `tarea`, `usuario`, `dashboard`), más los paquetes transversales (`auth`, `tenant`, `config`, `comun`, `log`) y el de plataforma (`platform`). Todos los módulos repiten la misma estructura interna: `controller`, `dtos`, `entity`, `enums`, `excepciones`, `interfaces`, `repository` y `service` (Figura 9). La Figura 10 muestra las entidades del dominio y sus relaciones.

![Diagrama de paquetes de RecyOps](images/documento/paquetes.png)

**Figura 9.** *Diagrama de paquetes.* *Nota.* Paquetes transversales, de dominio y de plataforma, y estructura interna común de cada módulo. Elaboración propia.

![Diagrama de clases del dominio de RecyOps](images/documento/clases.png)

**Figura 10.** *Diagrama de clases del dominio.* *Nota.* Entidades del esquema de cada empresa. Las composiciones indican entidades que no existen sin su contenedor: líneas de una entrega, detalles de un ingreso, movimientos de inventario y avances de una tarea. Elaboración propia.

### Flujo de una Petición

La Figura 11 muestra el recorrido general de una petición HTTP por las capas del sistema. La Figura 12 lo concreta para el registro de un ingreso: el token se valida, la empresa se resuelve, el ingreso se guarda y cada línea suma stock en el inventario dentro de la misma transacción.

![Ciclo de una petición HTTP por las capas del sistema, ejemplo del alta de una bodega](images/documento/flujo-api-rest.png)

**Figura 11.** *Flujo de la API REST — ciclo de una petición HTTP.* *Nota.* Ejemplo con el alta de una bodega. La petición baja por las capas (pasos 1 a 4), se ejecuta en el esquema de la empresa (paso 5) y la respuesta sube de regreso al cliente (pasos 6 a 9). Los rótulos de las flechas indican la forma del dato en cada tramo: JSON, DTO, entidad, SQL y filas. Si la validación o una regla de negocio fallan, el manejador global de excepciones responde con un JSON de error. Elaboración propia.

![Diagrama de secuencia del registro de un ingreso](images/documento/seq-peticion.png)

**Figura 12.** *Secuencia del registro de un ingreso.* *Nota.* Interacción entre el frontend, la cadena de filtros, el controlador, el servicio de ingresos, el servicio de inventario y la base de datos de la empresa. Elaboración propia.

### Comportamiento y Estados

Las entregas son el flujo con más reglas: se registran bajo un convenio, suman stock al recibirse, avanzan solo al estado siguiente y restan stock al despacharse; una entrega despachada no se puede eliminar (Figuras 13 y 14).

![Diagrama de actividad de la gestión de entregas](images/documento/act-entrega.png)

**Figura 13.** *Actividad: gestión de entregas.* *Nota.* Registro, avance de estado, despacho, eliminación con reversión y descarga del recibo. Elaboración propia.

![Diagrama de estados de una entrega](images/documento/est-entrega.png)

**Figura 14.** *Estados de una entrega.* *Nota.* Transiciones permitidas y su efecto sobre el inventario. Elaboración propia.

### Controladores REST

El sistema expone su API mediante 14 controladores REST bajo el prefijo `/api` (Tabla 4).

**Tabla 4.** *Controladores REST de RecyOps*

| Controlador | Ruta base | Rol |
|---|---|---|
| `AuthController` | `/api/auth` | Público |
| `PlataformaController` | `/api/platform` | SUPERADMIN |
| `UsuarioAdminController` | `/api/admin/usuarios` | ADMIN |
| `RolController` | `/api/roles` | ADMIN |
| `LogController` | `/api/admin/logs` | ADMIN |
| `BodegaController` | `/api/bodegas` | ADMIN (lectura: autenticado) |
| `MaterialController` | `/api/materiales` | ADMIN (lectura: autenticado) |
| `ProveedorController` | `/api/proveedores` | ADMIN |
| `ConvenioController` | `/api/convenios` | ADMIN |
| `EntregaController` | `/api/entregas` | ADMIN |
| `IngresoController` | `/api/ingresos` | Autenticado; pagos y estados: ADMIN |
| `InventarioController` | `/api/inventario` | ADMIN |
| `TareaController` | `/api/tareas` | Autenticado; gestión: ADMIN |
| `DashboardController` | `/api/dashboard` | Autenticado |

### Excepciones Personalizadas del Dominio

Todas las excepciones de negocio heredan de `ExcepcionRecyOps`, que lleva el estado HTTP de la respuesta. `ManejadorGlobalExcepciones` las traduce a una respuesta única con fecha, estado, error, mensaje y ruta; las trazas de pila se escriben en el log de errores y nunca se envían al cliente (Tabla 5).

**Tabla 5.** *Excepciones de negocio por estado HTTP*

| Estado | Excepciones |
|---|---|
| 400 | `ReglaNegocioException`, `TransicionEstadoInvalidaException`, `TransicionTareaInvalidaException`, `StockInvalidoException`, `FechasConvenioInvalidasException`, `SchemaInvalidoException` |
| 401 | `CredencialesInvalidasException`, `SesionExpiradaException` |
| 403 | `TareaAjenaException` |
| 404 | `RecursoNoEncontradoException` y sus especializaciones por módulo (bodega, material, proveedor, convenio, entrega, ingreso, línea de inventario, tarea, usuario, rol, opción de catálogo) |
| 409 | `UsuarioDuplicadoException`, `EmpresaYaExisteException`, `LineaDuplicadaException`; conflicto de bloqueo optimista |
| 500 / 502 | `ErrorGeneracionReciboException`, `ErrorSupabaseAuthException` |

### Decisiones de Arquitectura

Las decisiones que afectan la estructura, la seguridad o la confiabilidad se registraron como ADR (Tabla 6).

**Tabla 6.** *Decisiones de arquitectura registradas*

| ADR | Decisión | Motivo |
|---|---|---|
| ADR-001 | Flyway ejecutado una vez por esquema de empresa, con conexión propia | Eliminar la sincronización manual del esquema y evitar que una conexión quede apuntando a otra empresa (Equipo SICOFAR-K, 2026a) |
| ADR-002 | Pruebas con Testcontainers; métricas en puerto separado; bloqueo optimista en inventario; timeouts en clientes HTTP; paginación acotada; transacción en el alta de empresas | Siete hallazgos de una revisión de código, tres críticos y cuatro altos (Equipo SICOFAR-K, 2026b) |

## Implementación

RecyOps 0.1.0 se implementó como un monolito modular con 14 módulos de backend; cada módulo de negocio tiene su carpeta espejo en el frontend, con sus vistas y su cliente de API. La distribución del trabajo por integrante se presenta en la [Tabla 1](Documento-Metodologia.md). La Tabla 7 resume las tecnologías usadas.

**Tabla 7.** *Tecnologías de RecyOps*

| Capa | Tecnología |
|---|---|
| Backend | Java 21, Spring Boot 4.1 (Web MVC, Data JPA, Security, OAuth2 Resource Server, Validation, Actuator), Lombok |
| Datos | PostgreSQL alojado en Supabase, Hibernate multiempresa por esquema, Flyway |
| Identidad | Supabase Auth con tokens JWT firmados con ES256 |
| Frontend | React 18, TypeScript, Vite 6, Tailwind CSS 4, Axios, React Hook Form con Zod, Recharts, jsPDF, SheetJS |
| Documentos | Recibo de entregas en PDF (PDFBox, backend); reportes en PDF y Excel (frontend) |
| Registro | Log4j2 asíncrono con archivos separados para operación, transacciones y errores |
| Observabilidad | Actuator, Micrometer, Prometheus y Grafana |
| Pruebas | JUnit 5, Mockito, AssertJ, Spring Security Test, Testcontainers, JaCoCo |

Los mecanismos más relevantes de la implementación son:

- **Aislamiento por empresa.** Un filtro lee la empresa del token, valida su nombre contra un patrón estricto y la guarda por petición; Hibernate fija el esquema de la conexión al tomarla y lo restablece al liberarla.

- **Inventario dependiente de las operaciones.** Los ingresos y las entregas actualizan el stock en la misma transacción en que se guardan; cada cambio deja un movimiento inmutable y el bloqueo optimista evita actualizaciones perdidas.

- **Totales calculados en el servidor.** El peso neto, los subtotales y el total de cada ingreso se recalculan en el backend, ignorando los valores enviados por el cliente.

- **Alta de empresas con compensación.** Crear una empresa implica crear su esquema, migrarlo, crear su administrador en Supabase y registrarla; si un paso falla, se deshace lo creado.

- **Protección frente a abuso.** Límite de 120 peticiones por minuto por IP, y de 10 por minuto en los endpoints de autenticación.

- **Trazabilidad de operaciones.** Un aspecto registra cada operación de negocio con su usuario, empresa, duración y resultado.

Actualmente RecyOps se ejecuta en un entorno de desarrollo: la base de datos y la autenticación están en Supabase, y la API, el frontend y el monitoreo se ejecutan localmente. El despliegue en producción, que expondrá solo el puerto público de la API, forma parte del trabajo futuro.

## Pruebas y Aseguramiento de Calidad

### Plan de Pruebas

El plan de pruebas se elaboró con base en ISO/IEC 25010 para evaluar de forma objetiva la confiabilidad, el rendimiento, la mantenibilidad y la seguridad del sistema. Define los niveles de prueba, los patrones de escenarios cubiertos, las métricas de cobertura y las brechas pendientes. El detalle completo se encuentra en el **Anexo IV**.

### Pruebas Unitarias y de Integración

El backend cuenta con **373 pruebas automatizadas** en 29 clases:

- **Pruebas unitarias** (371 pruebas en 27 clases): las de controladores, con `MockMvc`, verifican respuestas exitosas, validaciones, recursos inexistentes, paginación, transiciones de estado y conflictos; las de servicios, con Mockito, verifican reglas de negocio, excepciones y casos borde. Se ejecutan con `./mvnw test` sin requerir Docker.

- **Pruebas de integración** (2 pruebas en 2 clases, más una base común): levantan PostgreSQL real en un contenedor con Testcontainers. Verifican que la aplicación arranca completa y que **una empresa no puede ver los datos de otra**. Se ejecutan con `./mvnw verify`.

Las pruebas nunca se conectan a la base de datos real de Supabase: esta fue una de las correcciones críticas registradas en ADR-002 (Equipo SICOFAR-K, 2026b). El proyecto no tiene aún un flujo de integración continua que ejecute las pruebas en cada cambio; las pruebas se ejecutan localmente antes de integrar a `develop`.

---

Anterior: [Metodología](Documento-Metodologia.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Resultados](Documento-Resultados.md)
