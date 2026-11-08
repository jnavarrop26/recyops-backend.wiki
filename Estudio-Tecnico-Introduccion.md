# Introducción

El estudio técnico responde a cuatro preguntas sobre un proyecto: dónde producir, cuánto producir, cómo producir y con qué recursos hacerlo (Baca Urbina, 2013; Sapag Chain y col., 2014). Sus resultados determinan las inversiones en activos fijos y diferidos, los costos de operación y el capital de trabajo que después se valoran en el estudio financiero. Este documento desarrolla el estudio técnico del proyecto SICOFAR-K, cuyo producto es RecyOps, siguiendo los cinco componentes del curso: localización, tamaño, ingeniería del proyecto, control de calidad y seguridad industrial.

## Objetivo del estudio técnico

**Objetivo general.** Determinar la viabilidad técnica de producir y entregar RecyOps como servicio de software (SaaS) a empresas de reciclaje de la localidad de Kennedy, definiendo la localización óptima, el tamaño de la operación, el proceso productivo, los recursos requeridos y los controles de calidad y de seguridad, y cuantificando las inversiones y los costos que alimentan el estudio financiero.

**Objetivos específicos.**

1. Seleccionar la macro y la microlocalización de la empresa mediante el método cualitativo por puntos y una comparación de costos.
2. Establecer la capacidad de diseño, instalada y utilizada para el período 2027–2031 a partir de una proyección de la demanda, y definir los planes de ampliación con sus inversiones.
3. Describir el proceso de prestación del servicio y el proceso de desarrollo y liberación del software con diagramas de flujo, cursograma analítico y diagrama de recorrido.
4. Seleccionar la tecnología, la maquinaria y el equipo, las materias primas e insumos y el personal, con sus costos de 2026.
5. Diseñar la distribución de la oficina, las obras físicas, el sistema de control de calidad y el de seguridad y salud en el trabajo y de la información.
6. Consolidar la inversión inicial y los costos de operación para el estudio financiero.

## Adaptación de los conceptos del estudio técnico a un servicio de software

Los textos de formulación de proyectos describen el estudio técnico pensando en bienes físicos: una planta que transforma materias primas con maquinaria. RecyOps no es un bien físico, sino un servicio de software por suscripción acompañado de implementación y soporte. Por eso, antes de aplicar cada herramienta del curso, la Tabla 1 fija la equivalencia que se usa en todo el documento.

**Tabla 1.** *Equivalencia entre los conceptos clásicos del estudio técnico y su significado en RecyOps*

| **Concepto del curso** | **Significado en el proyecto RecyOps** |
|:---|:---|
| Producto | Suscripción mensual a la plataforma RecyOps más los servicios de implementación (alta, migración de datos y capacitación) y de soporte. |
| Planta | Oficina de la empresa en Kennedy, donde trabajan el equipo de desarrollo, soporte, ventas y administración, y donde se capacita a los clientes. |
| Proceso productivo | Dos procesos encadenados: (1) el ciclo de vida del desarrollo de software (RUP con integración y despliegue continuos) y (2) el proceso de prestación del servicio: venta, aprovisionamiento del cliente (*tenant*), migración de datos, capacitación, salida en vivo, operación y soporte. |
| Maquinaria y equipo | Estaciones de trabajo, equipos de red, UPS, respaldo local, periféricos, mobiliario y la infraestructura en la nube (servidores virtuales, base de datos gestionada, balanceador). |
| Materias primas e insumos | Cómputo, almacenamiento y base de datos en la nube; dominios y certificados; licencias y herramientas SaaS; internet; energía eléctrica; transporte a clientes y material de capacitación. |
| Mano de obra directa | Desarrolladores y especialistas de implementación y soporte, que producen el servicio. |
| Capacidad | Número de empresas cliente (*tenants*) y de usuarios que la infraestructura y el personal pueden atender; también, transacciones (ingresos de material) y tickets de soporte por mes. |
| Producto terminado | Cliente en operación (salida en vivo) y versión del software liberada en producción. |
| Subproductos y residuos | Documentación y componentes reutilizables; residuos de aparatos eléctricos y electrónicos (RAEE), tóner y papel. |

*Nota.* Elaboración propia a partir de Baca Urbina (2013) y Sapag Chain y col. (2014).

## Descripción del servicio: RecyOps

RecyOps es la plataforma web que resulta del proyecto SICOFAR-K. Se usa desde el navegador, sin instalar software en los equipos del cliente, y es **multiempresa**: cada empresa cliente opera con sus datos aislados en un esquema propio de PostgreSQL, se autentica con Supabase Auth y recibe automáticamente las migraciones de base de datos versionadas con Flyway (Equipo SICOFAR-K, 2026a; Navarro Parody y col., 2026). La versión 0.1.0 implementa trece de los catorce requerimientos funcionales de la especificación y cuenta con 373 pruebas automatizadas (Equipo SICOFAR-K, 2026b). La Tabla 2 resume los módulos funcionales que conforman el servicio.

**Tabla 2.** *Módulos funcionales de RecyOps*

| **Módulo** | **Función para la bodega** | **Estado** |
|:---|:---|:---:|
| Ingreso de material | Pesaje (bruto, tara, neto), precio por kilo, total calculado en el servidor, recibo, pago y estado del ingreso. | Implementado |
| Inventario multietapa | Existencias por bodega y material alimentadas por ingresos y entregas; ajustes, mermas e historial inmutable de movimientos con bloqueo optimista. | Implementado |
| Entregas y convenios | Despacho de material bajo convenios con proveedores y compradores, con flujo de estados y recibo en PDF. | Implementado |
| Bodegas y catálogos | Bodegas, materiales (categoría, resina, color), proveedores. | Implementado |
| Equipo y tareas | Trabajadores, asignación de tareas y registro de avances. | Implementado |
| Reportes y tablero | Resumen y actividad diaria; reportes exportables a PDF y Excel. | Implementado |
| Alertas | Alertas de stock bajo (las de merma quedan para una versión futura). | Parcial |
| Control de acceso (RBAC) | Roles `SUPERADMIN` (plataforma), `ADMIN` y `OPERARIO` por empresa. | Implementado |
| Auditoría y plataforma | Registro de cada operación de negocio; alta de nuevas empresas con compensación ante fallos. | Implementado |
| Facturación electrónica | Integración con un proveedor tecnológico autorizado por la DIAN. | Trabajo futuro |

*Nota.* Elaboración propia a partir del documento del proyecto y de sus anexos I y II.

### Planes del servicio

El servicio se ofrece en tres planes que se diferencian por la escala de la operación del cliente, no por el código: todos los clientes usan la misma versión de la plataforma. Las tarifas corresponden al estudio de mercado y al financiero; aquí se definen los planes porque condicionan la capacidad requerida.

**Tabla 3.** *Planes del servicio RecyOps y parámetros técnicos de capacidad*

| **Plan** | **Alcance** | **Usuarios (máx.)** | **Usuarios promedio** | **Mezcla esperada** |
|:---|:---|:---:|:---:|:---:|
| Básico | 1 bodega; todos los módulos; soporte por mesa de ayuda en horario hábil. | 5 | 4 | 50 % |
| Profesional | Hasta 3 bodegas; reportes avanzados; soporte el sábado. | 15 | 8 | 35 % |
| Empresarial | Bodegas ilimitadas; acompañamiento trimestral en sitio; prioridad en soporte. | 40 | 18 | 15 % |
| **Promedio ponderado de usuarios por cliente** |  |  | **7,5** | 100 % |

*Nota.* Supuesto: usuarios promedio y mezcla de planes estimados por el equipo a partir de la bodega REMAREK, donde se levantaron los requerimientos. $0{,}50 \times 4 + 0{,}35 \times 8 + 0{,}15 \times 18 = 7{,}5$. Elaboración propia.

Todos los planes incluyen la implementación inicial (aprovisionamiento, carga de datos maestros y capacitación), cuyo proceso se detalla en la sección de ingeniería del proyecto. Los recibos que emite RecyOps son soportes operativos y no reemplazan la factura electrónica de la DIAN, que se incorporará mediante una alianza con un proveedor tecnológico (Factus S.A.S., 2025).

---

Anterior: [Estudio-Tecnico](Estudio-Tecnico.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Localizacion](Estudio-Tecnico-Localizacion.md) · [Referencias](Estudio-Tecnico-Referencias.md)
