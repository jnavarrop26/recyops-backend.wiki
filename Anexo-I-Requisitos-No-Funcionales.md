# Anexo I · Requisitos no funcionales, reglas de negocio y trazabilidad

## 2.3. Requerimientos No Funcionales

### RNF01: Usabilidad

**Cuadro 26:** RNF01: Usabilidad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF01 |
| Categoría | Usabilidad |
| Descripción | La interfaz debe ser minimalista, consistente y con terminología del dominio del reciclaje, con validación de formularios en el cliente. |
| Justificación | Los usuarios operativos tienen baja alfabetización digital y requieren una curva de adopción mínima. |
| Criterios de Aceptación | 1. Prueba con ≥5 usuarios: ≥80% completan el registro de un ingreso sin asistencia.<br>2. Encuesta SUS ≥80.<br>3. No más de 2 clics para llegar al registro de ingreso desde el inicio. |
| Métricas | SUS, tasa de errores de formulario, tiempo de tarea. |
| Método Verificación | Pruebas de usabilidad moderadas. |
| Prioridad | Alta |
| Soporte en el diseño | Formularios con React Hook Form y validación con Zod; componentes shadcn/ui. |
| Última Modificación | 2026-09-25 |

### RNF02: Escalabilidad

**Cuadro 27:** RNF02: Escalabilidad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF02 |
| Categoría | Escalabilidad |
| Descripción | El sistema debe admitir nuevas empresas sin cambios de código ni trabajo manual sobre la base de datos, y la API debe ser sin estado. |
| Justificación | Crecimiento a múltiples empresas y bodegas. |
| Criterios de Aceptación | 1. Dar de alta una empresa aplica todas las migraciones automáticamente.<br>2. La API no guarda sesión en memoria, de modo que puede ejecutarse en varias instancias. |
| Métricas | Tiempo de alta de empresa, versión de esquema por empresa. |
| Método Verificación | Prueba de integración de alta de empresa y aislamiento con Testcontainers. |
| Prioridad | Alta |
| Soporte en el diseño | Esquema por empresa y Flyway por esquema (ADR-001); JWT sin estado. |
| Última Modificación | 2026-09-25 |

### RNF03: Confiabilidad

**Cuadro 28:** RNF03: Confiabilidad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF03 |
| Categoría | Confiabilidad |
| Descripción | Las operaciones deben persistir sin corrupción ni actualizaciones perdidas, y los fallos parciales no deben dejar datos inconsistentes. |
| Justificación | Integridad de los datos operativos y económicos. |
| Criterios de Aceptación | 1. Un ingreso y su entrada de inventario se guardan en la misma transacción.<br>2. Dos modificaciones simultáneas de la misma línea de inventario no se pierden: una se rechaza con 409.<br>3. El alta de una empresa se deshace por completo si falla.<br>4. Las migraciones aplicadas quedan versionadas en cada esquema. |
| Métricas | Conflictos de concurrencia, fallos transaccionales. |
| Método Verificación | Pruebas unitarias e integración; revisión de código. |
| Prioridad | Alta |
| Soporte en el diseño | Transacciones, bloqueo optimista, compensación y `TransactionTemplate` (ADR-002). |
| Última Modificación | 2026-09-25 |

### RNF04: Seguridad

**Cuadro 29:** RNF04: Seguridad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF04 |
| Categoría | Seguridad |
| Descripción | Autenticación robusta, control de acceso por roles, cifrado en tránsito y protección frente a abuso y fuga de información. |
| Justificación | Protección de datos personales y del negocio. |
| Criterios de Aceptación | 1. HTTPS obligatorio en despliegue.<br>2. Tokens firmados con ES256 y validados contra las llaves públicas del proveedor de identidad.<br>3. Límite de 120 peticiones por minuto por IP y de 10 por minuto en autenticación.<br>4. El nombre de esquema del token se valida para impedir inyección SQL.<br>5. Las respuestas de error nunca incluyen trazas de pila.<br>6. Las credenciales y llaves se configuran por variables de entorno, fuera del repositorio. |
| Métricas | Vulnerabilidades críticas abiertas (objetivo 0). |
| Método Verificación | Revisión de seguridad del código y pruebas de controladores con Spring Security Test. |
| Prioridad | Alta |
| Soporte en el diseño | Supabase Auth, Spring Security, `FiltroRateLimit`, `FiltroEsquemaEmpresa`. |
| Última Modificación | 2026-09-25 |

### RNF05: Aislamiento de datos entre empresas

**Cuadro 30:** RNF05: Aislamiento de datos entre empresas

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF05 |
| Categoría | Aislamiento de datos entre empresas |
| Descripción | Ninguna empresa debe poder leer ni modificar datos de otra. |
| Justificación | Requisito contractual de una plataforma multiempresa. |
| Criterios de Aceptación | 1. Cada empresa tiene su propio esquema de base de datos.<br>2. Un usuario sin empresa asignada es rechazado (401).<br>3. Una conexión nunca se devuelve al pool apuntando al esquema de otra empresa. |
| Métricas | Incidentes de fuga entre empresas (objetivo 0). |
| Método Verificación | Prueba de integración `AislamientoEsquemaEmpresaIT`. |
| Prioridad | Alta |
| Soporte en el diseño | Multi-tenancy por esquema de Hibernate; `DataSource` propio para Flyway (ADR-001). |
| Última Modificación | 2026-09-25 |

### RNF06: Rendimiento

**Cuadro 31:** RNF06: Rendimiento

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF06 |
| Categoría | Rendimiento |
| Descripción | Las operaciones clave deben responder dentro de umbrales definidos, y ninguna consulta debe devolver datos sin límite. |
| Justificación | Experiencia de usuario fluida y protección de la disponibilidad. |
| Criterios de Aceptación | 1. Registro de ingreso: P95 < 800 ms.<br>2. Todos los listados están paginados con un máximo de 100 elementos por página.<br>3. Las llamadas al proveedor de identidad tienen timeout de conexión de 3 s y de lectura de 10 s.<br>4. El logging no bloquea el hilo de la petición. |
| Métricas | Latencia P50/P95, tamaño de página. |
| Método Verificación | Pruebas de carga y métricas en Prometheus. |
| Prioridad | Alta |
| Soporte en el diseño | Paginación con `@Min`/`@Max` y timeouts (ADR-002); Log4j2 asíncrono. |
| Última Modificación | 2026-09-25 |

### RNF07: Disponibilidad y Observabilidad

**Cuadro 32:** RNF07: Disponibilidad y Observabilidad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF07 |
| Categoría | Disponibilidad y Observabilidad |
| Descripción | El servicio debe exponer su salud y sus métricas para detectar fallos, sin exponerlas públicamente. |
| Justificación | Las bodegas operan en horarios variables y los incidentes deben detectarse pronto. |
| Criterios de Aceptación | 1. Salud y métricas disponibles en un puerto de gestión separado.<br>2. Tableros de Grafana con métricas de la aplicación.<br>3. Logs rotativos separados para operación general, transacciones y errores. |
| Métricas | Uptime, errores 5xx, latencia. |
| Método Verificación | Monitoreo con Prometheus y Grafana. |
| Prioridad | Media-Alta |
| Soporte en el diseño | Actuator en puerto 9091 (ADR-002), Micrometer, Prometheus, Grafana. |
| Última Modificación | 2026-09-25 |

### RNF08: Mantenibilidad

**Cuadro 33:** RNF08: Mantenibilidad

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF08 |
| Categoría | Mantenibilidad |
| Descripción | Código modular por dominio con capas separadas, pruebas automatizadas y cambios de base de datos versionados. |
| Justificación | Facilitar la evolución y el mantenimiento a largo plazo. |
| Criterios de Aceptación | 1. Cobertura de pruebas de la capa de servicio ≥70%.<br>2. Todo cambio de esquema se hace con una migración nueva; nunca se edita una aplicada.<br>3. Las pruebas no se conectan a la base de datos real.<br>4. Las decisiones de arquitectura se registran como ADR. |
| Métricas | Cobertura JaCoCo, número de pruebas. |
| Método Verificación | Pipeline de pruebas unitarias e integración (`./mvnw verify`). |
| Prioridad | Media-Alta |
| Soporte en el diseño | Estructura por módulo, Flyway (ADR-001), Testcontainers (ADR-002). |
| Última Modificación | 2026-09-25 |

### RNF09: Costo / Eficiencia Operativa

**Cuadro 34:** RNF09: Costo / Eficiencia Operativa

| **Campo** | **Detalle** |
|---|---|
| Nombre del Proyecto | RecyOps |
| ID | RNF09 |
| Categoría | Costo / Eficiencia Operativa |
| Descripción | Operar con infraestructura de bajo costo que permita la adopción por PYMES. |
| Justificación | Viabilidad económica para bodegas de reciclaje pequeñas y medianas. |
| Criterios de Aceptación | 1. Todas las empresas comparten un único proyecto de base de datos e identidad.<br>2. Solo se usan tecnologías de código abierto o servicios gestionados de bajo costo. |
| Métricas | Costo mensual por empresa activa. |
| Método Verificación | Revisión de costos de infraestructura. |
| Prioridad | Media |
| Soporte en el diseño | Un proyecto de Supabase con un esquema por empresa; pool de 10 conexiones. |
| Última Modificación | 2026-09-25 |

## 2.4. Reglas de Negocio

**Cuadro 35:** Catálogo Consolidado de Reglas de Negocio

| **ID** | **Nombre** | **Regla** | **Reqs** |
|---|---|---|---|
| RB01 | Registro de pesos | Peso neto $= \max(0,\ \text{bruto} - \text{tara})$; subtotal = neto × precio por kilo | RF01 |
| RB02 | Precio por defecto | Si no se indica precio por kilo se usa el precio base del material; sin ninguno, el ingreso se rechaza | RF01, RF02 |
| RB03 | Totales del servidor | Los totales se calculan en el servidor y los enviados por el cliente se ignoran | RF01, RF02 |
| RB04 | Inventario dependiente de operaciones | El stock solo cambia por ingresos, entregas, ajustes y mermas, y cada cambio deja un movimiento inmutable | RF01, RF03, RF04 |
| RB05 | Stock no negativo | Ninguna salida o merma puede superar el stock disponible | RF04 |
| RB06 | Motivo obligatorio | Todo ajuste y toda merma requieren un motivo | RF04 |
| RB07 | Estados de entrega | Una entrega solo avanza al estado siguiente; al despacharse resta stock y ya no puede eliminarse | RF03, RF04 |
| RB08 | Vigencia de convenio | La fecha de fin de un convenio no puede ser anterior a la de inicio | RF09 |
| RB09 | Tareas propias | Un operario solo modifica sus propias tareas, avanza un paso a la vez y no las pasa a revisión | RF10 |
| RB10 | Unicidad | Username, correo y cédula de trabajador; NIT y nombre de esquema de empresa; línea de inventario por bodega y material | RF04, RF11, RF12 |
| RB11 | Acceso por roles | Cada operación exige el rol definido en la Tabla 36 | RF06 |
| RB12 | Pago único por método | No se registra dos veces el pago de un ingreso con el mismo método | RF02 |

## 2.5. Matriz de Trazabilidad

**Cuadro 36:** Trazabilidad de requerimientos funcionales

| **RF** | **Módulo** | **Recurso de la API** | **Rol** | **Estado** |
|---|---|---|---|---|
| RF01 | ingreso | `POST /api/ingresos` | Autenticado | Implementado |
| RF02 | ingreso | `PATCH /api/ingresos/{id}/pago` | ADMIN | Implementado |
| RF03 | entrega | `/api/entregas` | ADMIN | Implementado |
| RF04 | inventario | `/api/inventario` | ADMIN | Implementado |
| RF05 | dashboard, reportes | `/api/dashboard` | Autenticado | Implementado |
| RF06 | config (seguridad) | Todas las rutas | — | Implementado |
| RF07 | inventario, dashboard | `GET /api/inventario?bajoMinimo` | ADMIN | Parcial |
| RF08 | bodega, material | `/api/bodegas`, `/api/materiales` | ADMIN (lectura: autenticado) | Implementado |
| RF09 | proveedor, convenio | `/api/proveedores`, `/api/convenios` | ADMIN | Implementado |
| RF10 | tarea | `/api/tareas` | Autenticado / ADMIN | Implementado |
| RF11 | usuario | `/api/admin/usuarios` | ADMIN | Implementado |
| RF12 | platform | `POST /api/platform/empresas` | SUPERADMIN | Implementado |
| RF13 | auth | `/api/auth/**` | Público | Implementado |
| RF14 | log | `/api/admin/logs` | ADMIN | Implementado |

---

[← Anterior](Anexo-I-Requisitos-Funcionales.md) · [Índice del anexo](Anexo-I-Requerimientos.md) · [Siguiente →](Anexo-I-Apendices.md)
