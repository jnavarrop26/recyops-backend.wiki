# Ingeniería del proyecto

La ingeniería del proyecto resuelve todo lo relativo a la instalación y el funcionamiento de la planta: desde la descripción del proceso hasta la adquisición de equipos, la distribución óptima de la planta y la estructura de la organización que la opera (Baca Urbina, 2013). En RecyOps, la “planta” es una oficina de desarrollo y soporte, y la producción tiene dos líneas: el desarrollo y la liberación del software, y la prestación del servicio a cada cliente.

## Proceso de producción

El proceso de producción es el procedimiento técnico que transforma unos insumos en un producto mediante una tecnología determinada (Baca Urbina, 2013). La Figura 2 lo representa en sus tres estados.

![Esquema de tres cajas: estado inicial, proceso de transformación y estado final de RecyOps](images/estudios/estudio-proceso-io.png)

**Figura 2.** *Proceso de producción de RecyOps: estado inicial, transformación y estado final.* *Nota.* Elaboración propia.

### Estado inicial

- **Insumos principales.** (1) Los requerimientos y los datos maestros de cada cliente (materiales y precios por kilo, proveedores, bodegas, trabajadores); (2) la infraestructura en la nube que ejecuta la plataforma (servidores virtuales, PostgreSQL gestionado, autenticación, almacenamiento de objetos); y (3) el código base de RecyOps 0.1.0, con 14 módulos de *backend* y su *frontend* (Navarro Parody y col., 2026).
- **Insumos secundarios.** Licencias y herramientas SaaS (repositorios, mesa de ayuda, ofimática), internet, energía eléctrica, transporte a las bodegas y material impreso de capacitación.

### Proceso de transformación

La transformación combina tecnología, equipos y mano de obra calificada. Los desarrolladores convierten requerimientos en funcionalidades probadas siguiendo RUP; la integración continua compila, prueba y empaqueta el software en imágenes Docker; la infraestructura en la nube lo ejecuta; y los especialistas de implementación convierten un prospecto en un cliente que opera de forma autónoma en la plataforma.

### Estado final

- **Producto principal:** un cliente operando en RecyOps con sus datos aislados, sus usuarios capacitados y acceso al soporte; y, del lado del desarrollo, una versión liberada del software.
- **Subproductos:** documentación técnica y de usuario, base de conocimiento de soporte, componentes y plantillas reutilizables entre clientes, y datos agregados y anonimizados que en el futuro pueden alimentar indicadores del sector.
- **Residuos:** residuos de aparatos eléctricos y electrónicos (RAEE) cuando los equipos terminan su vida útil, baterías de la UPS, tóner y papel. Su gestión se describe en la sección de seguridad industrial y aspectos ambientales.

### Evaluación técnica de los insumos

Antes de seleccionar proveedores, se evaluaron los insumos críticos con cinco criterios: disponibilidad, calidad o nivel de servicio, precio, dependencia del proveedor y cumplimiento normativo (Tabla 14).

**Tabla 14.** *Evaluación técnica de los insumos críticos*

| **Insumo** | **Proveedor elegido** | **Evaluación técnica** | **Riesgo y mitigación** |
|:---|:---|:---|:---|
| Base de datos y autenticación | Supabase (plan Pro) | PostgreSQL gestionado con respaldos diarios incluidos y autenticación con JWT ES256; ya integrado en RecyOps; escalable por tamaños de cómputo (Supabase, 2026). | Dependencia del proveedor: PostgreSQL estándar permite migrar con `pg_dump`; respaldo lógico propio diario. |
| Cómputo de la API | DigitalOcean (Droplets) | Precio fijo y predecible, balanceador administrado, copias semanales (DigitalOcean, 2026). | Región en Norteamérica: latencia de 80 a 120 ms desde Bogotá, compatible con el umbral P95 de 800 ms (RNF06). |
| Repositorios y CI/CD | GitHub (plan Team) | Ya usado en el proyecto; incluye 3.000 minutos/mes de GitHub Actions (GitHub, 2026). | Copia espejo del repositorio en el NAS. |
| Internet | Dos operadores de fibra | Un corte detiene el desarrollo y el soporte; se exige redundancia. | Enrutador con doble WAN y conmutación automática. |
| Energía | Enel Colombia | Suministro estable en el sector; cortes cortos. | UPS en línea de 2 kVA para red y respaldo; portátiles con batería. |
| Datos personales alojados en el exterior | Supabase y DigitalOcean | Transferencia internacional de datos de recicladores y trabajadores. | Verificar el nivel adecuado de protección del país o pactar cláusulas de transmisión (Congreso de la República de Colombia, 2012). |

*Nota.* Elaboración propia.

Una decisión técnica importante es alojar la API y la base de datos en la misma región (por ejemplo, Nueva York para la API y la región `us-east-1` para Supabase), porque cada petición hace varias consultas a la base de datos y la latencia entre ambos componentes se multiplica; en cambio, la latencia entre el navegador del cliente y la API solo se paga una vez por petición.

### Información técnica sobre productos, procesos y patentes

En Colombia el software se protege por el **derecho de autor** como obra literaria, no por patente (Comisión del Acuerdo de Cartagena, 1993; Congreso de la República de Colombia, 1982). La Decisión 486 de 2000 de la Comunidad Andina excluye los programas de ordenador, en sí mismos, de lo que se considera invención patentable (Comisión de la Comunidad Andina, 2000). Por eso, la protección de RecyOps se basa en:

- El **registro del soporte lógico** ante la Dirección Nacional de Derecho de Autor (DNDA), que da publicidad y fecha cierta a la titularidad (Presidencia de la República de Colombia, 1989a). El trámite es en línea y gratuito.
- Los **contratos laborales y de prestación de servicios** con cláusula de cesión de derechos patrimoniales a la empresa, para que el código escrito por empleados y contratistas pertenezca a ella.
- El **registro de la marca** RecyOps ante la Superintendencia de Industria y Comercio (SIC) en la clase 42 (servicios de software).
- El **secreto empresarial** sobre el código fuente, que se mantiene en repositorios privados.

RecyOps se construye sobre componentes de código abierto. La Tabla 15 verifica que sus licencias permiten el uso comercial en un servicio SaaS sin pagar regalías.

**Tabla 15.** *Licencias de los componentes de RecyOps y su compatibilidad con el uso comercial*

| **Componente** | **Licencia** | **Implicación para RecyOps** |
|:---|:---|:---|
| Spring Boot, Spring Security, Log4j2, PDFBox, TypeScript | Apache 2.0 | Uso comercial permitido; conservar avisos de licencia. |
| React, Vite, Tailwind CSS, Axios, Zod, React Hook Form, Recharts, jsPDF, Testcontainers, Lombok | MIT | Uso comercial permitido; conservar el aviso de derechos. |
| SheetJS (edición comunitaria) | Apache 2.0 | Uso comercial permitido. |
| PostgreSQL | PostgreSQL License | Permisiva, similar a MIT. |
| Flyway (edición comunitaria) | Apache 2.0 | Suficiente: la migración por esquema no requiere la edición paga. |
| JUnit 5 | EPL 2.0 | Solo se usa en pruebas; no se distribuye. |
| Java 21 (Eclipse Temurin) | GPLv2 con excepción de enlace | Permite ejecutar aplicaciones propietarias. |
| Prometheus / Grafana | Apache 2.0 / AGPLv3 | Grafana se usa sin modificar y solo internamente; la AGPL no obliga a publicar el código de RecyOps. |
| Docker Engine | Apache 2.0 | Sin costo; Docker Desktop solo exige suscripción paga a empresas grandes, que no es el caso. |

*Nota.* Licencias según los repositorios oficiales de cada proyecto. Elaboración propia.

### Selección del proceso productivo

Se compararon tres modelos para producir y entregar el sistema a las bodegas (Tabla 16).

**Tabla 16.** *Selección del proceso productivo: modelos de entrega del software*

| **Criterio (peso)** | **Licencia instalada en cada bodega** | **Desarrollo a la medida** | **SaaS multiempresa** |
|:---|:---:|:---:|:---:|
| Costo inicial para la bodega (0,25) | 4 | 2 | 9 |
| Costo de operación por cliente para la empresa (0,20) | 5 | 3 | 9 |
| Facilidad de actualización y soporte (0,20) | 3 | 4 | 10 |
| Requerimientos de infraestructura en la bodega (0,15) | 3 | 4 | 9 |
| Personalización para cada cliente (0,10) | 6 | 10 | 6 |
| Funcionamiento sin internet (0,10) | 10 | 8 | 3 |
| **Total ponderado** | **4,65** | **4,30** | **8,30** |

*Nota.* Calificación de 0 a 10. Total = ∑ peso × calificación; por ejemplo, SaaS: $0{,}25(9)+0{,}20(9)+0{,}20(10)+0{,}15(9)+0{,}10(6)+0{,}10(3) = 8{,}30$. Pesos y calificaciones: Supuesto del equipo. Elaboración propia.

Se selecciona el **modelo SaaS multiempresa**, que es además el que ya implementa RecyOps. Su debilidad es la dependencia de internet en la bodega, que se mitiga con la recomendación de un plan de datos móviles de respaldo y queda como trabajo futuro la operación sin conexión.

## Descripción del proceso de producción

### Proceso de prestación del servicio

El proceso de prestación del servicio va desde el primer contacto del prospecto hasta la operación y el soporte continuo. Tiene cinco fases: (1) comercialización y demostración; (2) contratación; (3) aprovisionamiento y migración de datos; (4) capacitación y salida en vivo; y (5) operación y soporte. La Figura 3 lo representa con los símbolos ASME: operación (○), transporte (⇒), espera (D), inspección (□) y almacenamiento (▽) (Freivalds & Niebel, 2014).

![Diagrama de flujo con símbolos ASME de los 18 pasos de prestación del servicio](images/estudios/estudio-flujo-servicio.png)

**Figura 3.** *Diagrama de flujo del proceso de prestación del servicio RecyOps.* *Nota.* Símbolos ASME. La flecha discontinua indica que el soporte detecta nuevas necesidades que vuelven a la etapa comercial. Elaboración propia.

El aprovisionamiento (paso 9) es la operación más automatizada: el módulo `platform` crea el esquema de la empresa, aplica todas las migraciones Flyway, crea el usuario administrador en Supabase Auth y registra la empresa; si un paso falla, deshace lo creado (Equipo SICOFAR-K, 2026a, 2026b). El paso que más tiempo consume es la capacitación, porque los operarios tienen baja alfabetización digital y deben practicar con ingresos reales.

### Proceso de desarrollo y liberación del software

El software se produce por iteraciones de RUP (inicio, elaboración, construcción y transición), como se hizo en el proyecto. Dentro de cada iteración, el flujo de trabajo con Git usa las ramas `develop` y `main`, con *pull requests* revisados por pares. La Figura 4 describe el proceso objetivo de liberación con integración y despliegue continuos (CI/CD). Hoy las pruebas se ejecutan localmente antes de integrar a `develop`; la automatización en GitHub Actions es la primera tarea de la etapa de producción.

![Diagrama de flujo del desarrollo y la liberación del software con integración y despliegue continuos](images/estudios/estudio-flujo-release.png)

**Figura 4.** *Diagrama de flujo del proceso de desarrollo y liberación del software.* *Nota.* Las flechas discontinuas son ciclos de corrección. Elaboración propia.

## Cursograma analítico del proceso de implementación

El cursograma analítico detalla, actividad por actividad, el proceso de implementación de un cliente nuevo, que es el núcleo del servicio y el que consume la capacidad del personal. Registra el tipo de actividad, el tiempo y la distancia recorrida (Freivalds & Niebel, 2014).

**Tabla 17.** *Cursograma analítico del proceso de implementación de un cliente nuevo*

| **N.º** | **Descripción de la actividad** | ○ | ⇒ | D | □ | ▽ | **Tiempo (min)** | **Dist. (m)** |
|---:|:---|:---:|:---:|:---:|:---:|:---:|---:|---:|
| 1 | Recibir la solicitud de demostración (web, WhatsApp o llamada) y registrarla en el CRM | ○ |  |  |  |  | 10 |  |
| 2 | Calificar al prospecto (tamaño, usuarios, conectividad) y agendar la visita | ○ |  |  |  |  | 20 |  |
| 3 | Desplazarse a la bodega del prospecto en Kennedy |  | ⇒ |  |  |  | 35 | 4.500 |
| 4 | Levantar el proceso actual y hacer la demostración en sitio | ○ |  |  |  |  | 90 |  |
| 5 | Regresar a la oficina |  | ⇒ |  |  |  | 35 | 4.500 |
| 6 | Elaborar la propuesta comercial y el plan de implementación | ○ |  |  |  |  | 60 |  |
| 7 | Llevar la propuesta impresa del puesto comercial a la gerencia (ruta 2) |  | ⇒ |  |  |  | 1 | 5 |
| 8 | Revisar y aprobar la propuesta |  |  |  | □ |  | 15 |  |
| 9 | Esperar la decisión del cliente (3 días hábiles) |  |  | D |  |  | 1.440 |  |
| 10 | Recibir al cliente en la entrada y conducirlo a la sala de reuniones (ruta 1) |  | ⇒ |  |  |  | 1 | 8 |
| 11 | Firmar el contrato SaaS y el contrato de transmisión de datos personales | ○ |  |  |  |  | 30 |  |
| 12 | Verificar documentos del cliente (RUT, certificado de existencia, datos de facturación) |  |  |  | □ |  | 15 |  |
| 13 | Llevar el contrato de la sala al archivo para escanearlo (ruta 3) |  | ⇒ |  |  |  | 1 | 6 |
| 14 | Archivar el contrato (físico y digital) |  |  |  |  | ▽ | 5 |  |
| 15 | Aprovisionar la empresa: esquema, migraciones Flyway y administrador en Supabase | ○ |  |  |  |  | 15 |  |
| 16 | Verificar el aprovisionamiento (prueba de humo y de aislamiento) |  |  |  | □ |  | 15 |  |
| 17 | Esperar las plantillas de datos maestros del cliente (2 días hábiles) |  |  | D |  |  | 960 |  |
| 18 | Depurar y cargar datos maestros (materiales, precios, proveedores, bodegas, trabajadores) | ○ |  |  |  |  | 120 |  |
| 19 | Validar los datos cargados con el administrador del cliente (videollamada) |  |  |  | □ |  | 45 |  |
| 20 | Configurar usuarios, roles (ADMIN, OPERARIO) y parámetros | ○ |  |  |  |  | 45 |  |
| 21 | Desplazarse a la bodega para la capacitación |  | ⇒ |  |  |  | 35 | 4.500 |
| 22 | Capacitar a administradores y operarios (2 sesiones de 2 h) | ○ |  |  |  |  | 240 |  |
| 23 | Acompañar la marcha blanca: registro asistido de ingresos reales |  |  |  | □ |  | 120 |  |
| 24 | Regresar a la oficina |  | ⇒ |  |  |  | 35 | 4.500 |
| 25 | Operación en paralelo (papel y RecyOps) con seguimiento remoto (5 días hábiles) |  |  | D |  |  | 2.400 |  |
| 26 | Revisar indicadores de adopción y cerrar incidencias |  |  |  | □ |  | 60 |  |
| 27 | Firmar el acta de salida en vivo (*go-live*) | ○ |  |  |  |  | 20 |  |
| 28 | Archivar el expediente y transferir el cliente a la mesa de ayuda |  |  |  |  | ▽ | 10 |  |
|  | **Totales** | 10 | 7 | 3 | 6 | 2 | **5.878** | **18.019** |

**Tabla 18.** *Resumen del cursograma analítico de implementación*

| **Símbolo** | **Actividad** | **Cantidad** | **Tiempo (min)** | **Tiempo (h)** | **Distancia (m)** |
|:---:|:---|---:|---:|---:|---:|
| ○ | Operación | 10 | 650 | 10,8 | 0 |
| ⇒ | Transporte | 7 | 143 | 2,4 | 18.019 |
| D | Espera (demora) | 3 | 4.800 | 80,0 | 0 |
| □ | Inspección | 6 | 270 | 4,5 | 0 |
| ▽ | Almacenamiento | 2 | 15 | 0,2 | 0 |
|  | **Total** | **28** | **5.878** | **98,0** | **18.019** |
|  | Sin esperas (trabajo efectivo) |  | 1.078 | 18,0 |  |

*Nota.* Tiempos estándar estimados por el equipo (Supuesto) con jornada de 8 h/día para convertir días hábiles en minutos. Las distancias de 4.500 m corresponden a un trayecto promedio oficina–bodega dentro de Kennedy (Supuesto); las de 5 a 8 m se miden sobre el plano de la Figura 5. Elaboración propia.

**Análisis.** El proceso tiene 28 actividades y dura 5.878 minutos hábiles (98,0 h, unos 12,2 días hábiles). Las esperas representan el 81,7 % del tiempo total: son tiempos del cliente (decisión de compra, envío de datos y operación en paralelo), no del equipo. El trabajo efectivo suma 1.078 minutos (18,0 h) repartidos entre varias personas; al especialista de implementación le corresponden 15,1 h por cliente, al comercial 5,0 h, a la gerencia 1,1 h y a QA 1,2 h. La distancia total, 18.019 m, corresponde casi por completo a los cuatro desplazamientos a la bodega del cliente; los movimientos dentro de la oficina suman solo 19 m gracias a la distribución propuesta. Las oportunidades de mejora son: (1) hacer la validación de datos (paso 19) en la misma visita de capacitación cuando el cliente lo permita, eliminando una videollamada; (2) ofrecer plantillas de carga de datos desde la demostración para reducir la espera del paso 17; y (3) agrupar visitas de soporte por sector para disminuir los desplazamientos.

## Diagrama de recorrido

El diagrama de recorrido ubica sobre el plano de la oficina las actividades del cursograma que ocurren dentro de ella (pasos 7, 10 y 13), para verificar que las rutas sean cortas y sin congestión (Freivalds & Niebel, 2014). La Figura 5 muestra las tres rutas.

![Plano de la oficina con las rutas 1, 2 y 3 de las actividades de implementación](images/estudios/estudio-recorrido.png)

**Figura 5.** *Diagrama de recorrido de las actividades de implementación que ocurren en la oficina.* *Nota.* Plano a escala 1:80; P1 a P6 son los puestos del área de desarrollo y soporte. Elaboración propia.

Los clientes no atraviesan el área de desarrollo: entran por la recepción y van directamente a la sala por el corredor (ruta 1), lo que protege la confidencialidad de las pantallas del equipo. Los documentos siguen rutas cortas y en un solo sentido hacia la gerencia y el archivo (rutas 2 y 3). Las rutas 2 y 3 solo coinciden en el corredor frente a la gerencia, pero corresponden a pasos distintos del proceso (7 y 13), que ocurren con días de diferencia, por lo que no generan congestión.

## Selección de la tecnología

### Nivel tecnológico

Los procesos productivos se clasifican, según su grado de automatización, en cuatro niveles: intensivo en mano de obra, mecanizado, altamente mecanizado y automatizado (Sapag Chain y col., 2014). La Tabla 19 clasifica cada subproceso de RecyOps.

**Tabla 19.** *Nivel tecnológico de los subprocesos de RecyOps*

| **Subproceso** | **Nivel** | **Justificación** |
|:---|:---|:---|
| Análisis, diseño y programación | Intensivo en mano de obra (calificada) | Depende del criterio de desarrolladores; las herramientas apoyan pero no reemplazan. |
| Comercialización y capacitación | Intensivo en mano de obra | Exige presencia y acompañamiento humano a usuarios con baja alfabetización digital. |
| Pruebas y control de calidad | Altamente mecanizado | 373 pruebas automatizadas que se ejecutan con un comando; QA diseña casos y revisa resultados. |
| Construcción y despliegue | Altamente mecanizado | Imágenes Docker y CI/CD; la aprobación de la liberación es humana. |
| Aprovisionamiento de clientes | Automatizado | El alta de empresa crea esquema, migra y crea el administrador sin intervención manual. |
| Operación (cálculos, inventario, auditoría, respaldos, monitoreo) | Automatizado | Totales calculados en el servidor, inventario actualizado en la misma transacción, respaldos programados y alertas de monitoreo. |

*Nota.* Elaboración propia.

En conjunto, el proyecto se clasifica como **altamente mecanizado**: la prestación del servicio está automatizada en lo repetitivo (aprovisionar, calcular, respaldar, desplegar) y concentra la mano de obra en lo que no se puede automatizar (diseñar software y formar usuarios). Esta combinación explica la economía de escala de la sección de tamaño.

### Pila tecnológica seleccionada y alternativas

La pila tecnológica es la que se validó en el proyecto: *backend* en Java 21 con Spring Boot, *frontend* en React con TypeScript, PostgreSQL con un esquema por empresa, Supabase Auth para la identidad, Flyway para las migraciones, Docker para el empaquetado y GitHub para el código y la gestión. La Tabla 20 resume las alternativas evaluadas y sus ventajas y desventajas.

**Tabla 20.** *Alternativas tecnológicas consideradas*

| **Capa** | **Seleccionada** | **Alternativas** | **Ventajas y desventajas** |
|:---|:---|:---|:---|
| *Backend* | Java 21 + Spring Boot | Node.js/NestJS; .NET; Django | Spring ofrece seguridad, transacciones y multiempresa de Hibernate maduros, y hay oferta de desarrolladores Java en Bogotá; a cambio, consume más memoria que Node.js (instancias de 4 GB). |
| *Frontend* | React + TypeScript | Angular; Vue | Mayor ecosistema y componentes accesibles; el tipado reduce errores. Angular es más prescriptivo pero con curva más alta. |
| Base de datos | PostgreSQL | MySQL; MongoDB | Esquemas por empresa, ACID y tipos avanzados; MongoDB no se ajusta a datos contables relacionales. |
| Multiempresa | Esquema por empresa | Columna `tenant_id` con RLS; base por empresa | Aislamiento fuerte con un solo proyecto de base de datos; las migraciones se repiten por esquema, viable hasta cientos de clientes (capacidad de diseño). Una base por empresa multiplicaría costos. |
| Identidad | Supabase Auth | Keycloak propio; Auth0; Firebase | Sin contraseñas en el sistema y recuperación incluida; Keycloak exige operar otro servidor; Auth0 es más costoso por usuario. |
| Alojamiento de la API | DigitalOcean | AWS; Render/Railway | Precios fijos y simples; AWS es más flexible pero más complejo de costear; las plataformas PaaS cuestan más por recurso. |
| Despliegue | Docker + CI/CD en GitHub Actions | Despliegue manual; Kubernetes | Reproducible y económico; Kubernetes es excesivo para menos de 200 clientes. |

*Nota.* Elaboración propia a partir de la metodología y el diseño del proyecto (Equipo SICOFAR-K, 2026a, 2026b).

La Figura 6 muestra la vista de despliegue en contenedores definida en el diseño del sistema; en producción, la base de datos es el PostgreSQL gestionado de Supabase y el *frontend* se sirve como sitio estático.

![Vista de despliegue: usuarios, contenedor React con Nginx, API Spring Boot, PostgreSQL y servicios externos Factus y DIAN](images/estudios/estudio-despliegue-docker.png)

**Figura 6.** *Vista de despliegue de RecyOps con contenedores Docker.* *Nota.* El servicio externo de facturación electrónica corresponde a la alianza prevista para 2030. Tomado del diseño del sistema del proyecto SICOFAR-K.

## Selección de maquinaria y equipo

### Equipos de la oficina

La Tabla 21 lista los equipos y el mobiliario del año 1, con su costo de adquisición (precio más IVA del 19 %), instalación, vida útil, mantenimiento anual del 4 % sobre el valor de adquisición y depreciación. La vida útil sigue las tasas máximas de depreciación del artículo 137 del Estatuto Tributario: 20 % anual para equipo de computación y redes (5 años) y 10 % para maquinaria, equipo y muebles (10 años) (Presidencia de la República de Colombia, 1989b). Los portátiles administrativos cuestan menos de 50 UVT (\$2.618.700 en 2026, con UVT de \$52.374; Dirección de Impuestos y Aduanas Nacionales [DIAN], 2025), umbral por debajo del cual el artículo 424 del Estatuto Tributario excluye del IVA a los computadores personales; por prudencia, el estudio les aplica IVA y deja la exclusión como posible ahorro a confirmar con el contador.

**Tabla 21.** *Selección de maquinaria, equipo y mobiliario: costos de adquisición, instalación, vida útil, mantenimiento y depreciación*

| **Equipo** | **Cant.** | **Precio unit. sin IVA** | **IVA 19 %** | **Costo de adquisición** | **Instalación** | **Vida útil (años)** | **Mant. anual (4 %)** | **Deprec. anual** |
|:---|:---:|---:|---:|---:|---:|:---:|---:|---:|
| *Cómputo* |  |  |  |  |  |  |  |  |
| Portátil de desarrollo (Core i7/Ryzen 7, 32 GB RAM, SSD 1 TB) | 2 | \$4.200.000 | \$1.596.000 | \$9.996.000 | – | 5 | \$399.840 | \$1.999.200 |
| Portátil administrativo y de soporte (Core i5/Ryzen 5, 16 GB, SSD 512 GB) | 3 | \$2.350.000 | \$1.339.500 | \$8.389.500 | – | 5 | \$335.580 | \$1.677.900 |
| Monitor de 24 pulgadas FHD IPS con ajuste de altura | 5 | \$560.000 | \$532.000 | \$3.332.000 | – | 5 | \$133.280 | \$666.400 |
| Kit teclado y mouse ergonómico inalámbrico | 5 | \$160.000 | \$152.000 | \$952.000 | – | 5 | \$38.080 | \$190.400 |
| Diadema USB con micrófono y cancelación de ruido | 4 | \$190.000 | \$144.400 | \$904.400 | – | 5 | \$36.176 | \$180.880 |
| Tableta Android de 10 pulgadas (demostraciones y pruebas en bodega) | 2 | \$850.000 | \$323.000 | \$2.023.000 | – | 5 | \$80.920 | \$404.600 |
| NAS de 2 bahías con 2 discos de 4 TB (respaldo local) | 1 | \$2.700.000 | \$513.000 | \$3.213.000 | \$150.000 | 5 | \$128.520 | \$672.600 |
| Impresora multifuncional láser monocromática | 1 | \$950.000 | \$180.500 | \$1.130.500 | – | 5 | \$45.220 | \$226.100 |
| *Redes* |  |  |  |  |  |  |  |  |
| Enrutador/cortafuegos con doble WAN | 1 | \$780.000 | \$148.200 | \$928.200 | – | 5 | \$37.128 | \$185.640 |
| Conmutador gestionable de 16 puertos Gigabit | 1 | \$620.000 | \$117.800 | \$737.800 | – | 5 | \$29.512 | \$147.560 |
| Punto de acceso Wi-Fi 6 de techo | 1 | \$480.000 | \$91.200 | \$571.200 | – | 5 | \$22.848 | \$114.240 |
| Gabinete de pared 9U con bandeja y organizadores | 1 | \$560.000 | \$106.400 | \$666.400 | \$450.000 | 5 | \$26.656 | \$223.280 |
| *Eléctrico* |  |  |  |  |  |  |  |  |
| UPS en línea de 2 kVA (doble conversión) | 1 | \$2.450.000 | \$465.500 | \$2.915.500 | \$250.000 | 10 | \$116.620 | \$316.550 |
| *Equipo de pruebas* |  |  |  |  |  |  |  |  |
| Báscula de plataforma 300 kg con salida RS-232/USB (pruebas) | 1 | \$1.150.000 | \$218.500 | \$1.368.500 | – | 10 | \$54.740 | \$136.850 |
| *Audiovisual* |  |  |  |  |  |  |  |  |
| Televisor de 55 pulgadas 4K para sala de capacitación | 1 | \$1.750.000 | \$332.500 | \$2.082.500 | \$180.000 | 10 | \$83.300 | \$226.250 |
| *Mobiliario* |  |  |  |  |  |  |  |  |
| Puesto de trabajo 1,20 × 0,60 m con pasacables | 6 | \$520.000 | \$592.800 | \$3.712.800 | – | 10 | \$148.512 | \$371.280 |
| Escritorio de gerencia en L | 1 | \$980.000 | \$186.200 | \$1.166.200 | – | 10 | \$46.648 | \$116.620 |
| Silla ergonómica con soporte lumbar y brazos ajustables | 7 | \$690.000 | \$917.700 | \$5.747.700 | – | 10 | \$229.908 | \$574.770 |
| Mesa de reuniones para 6 personas | 1 | \$1.150.000 | \$218.500 | \$1.368.500 | – | 10 | \$54.740 | \$136.850 |
| Silla apilable para reuniones y capacitación | 8 | \$210.000 | \$319.200 | \$1.999.200 | – | 10 | \$79.968 | \$199.920 |
| Archivador metálico de 4 gavetas | 1 | \$640.000 | \$121.600 | \$761.600 | – | 10 | \$30.464 | \$76.160 |
| *Locker* de 6 puestos | 1 | \$750.000 | \$142.500 | \$892.500 | – | 10 | \$35.700 | \$89.250 |
| Sofá de recepción de 2 puestos | 1 | \$850.000 | \$161.500 | \$1.011.500 | – | 10 | \$40.460 | \$101.150 |
| Dotación de cocineta (nevera 250 L, microondas, cafetera) | 1 | \$1.600.000 | \$304.000 | \$1.904.000 | – | 10 | \$76.160 | \$190.400 |
| **Total** |  |  | \$9.224.500 | \$57.774.500 | \$1.030.000 |  | \$2.310.980 | \$9.224.850 |
| **Inversión en equipo (adquisición + instalación)** |  |  |  |  |  |  |  | **\$58.804.500** |

*Nota.* Precios de referencia a 2026 en grandes superficies y mayoristas de Bogotá (Supuesto; cotizar antes de comprar). Costo de adquisición = cantidad × precio unitario + IVA. Vida útil según las tasas máximas del art. 137 del Estatuto Tributario: equipo de computación y redes 20 % anual (5 años); maquinaria, equipo y muebles 10 % anual (10 años). Depreciación en línea recta sobre adquisición más instalación, sin valor residual. Elaboración propia.

La inversión en equipo y mobiliario asciende a \$58.804.500, con un mantenimiento anual de \$2.310.980 y una depreciación anual de \$9.224.850.

### Características de la maquinaria y el equipo

En respuesta al taller “Definir características de maquinaria y equipos”, la Tabla 22 analiza los criterios de selección para los grupos de equipos.

**Tabla 22.** *Características de selección de la maquinaria y el equipo*

| **Criterio** | **Estaciones de trabajo** | **Red, UPS y NAS** | **Infraestructura en la nube** |
|:---|:---|:---|:---|
| Costo de adquisición | Tabla 21: \$4.998.000 (desarrollo) y \$2.796.500 (administrativo) por unidad con IVA. | \$9.032.100 con IVA para todo el conjunto (NAS, enrutador, conmutador, punto de acceso, gabinete y UPS). | Sin inversión: gasto mensual de \$716.856 (configuración A). |
| Instalación | Configuración interna (imagen del sistema, cifrado de disco, antivirus): unas 3 h por equipo. | \$850.000 (técnico de red y UPS); requiere el cableado y el circuito dedicado. | Infraestructura como código y despliegue con Docker; sin costo de instalación. |
| Vida útil | 5 años (art. 137 ET); renovación tecnológica en el año 5. | 5 años (red y NAS); 10 años (UPS), con cambio de baterías cada 3 a 4 años. | No aplica; se paga por uso. |
| Capacidad frente a la demanda | 32 GB de RAM permiten ejecutar IDE, Docker y PostgreSQL de pruebas a la vez; un puesto por persona según la plantilla (Tabla 32). | 16 puertos y Wi-Fi 6 cubren hasta 14 personas (año 5); la UPS de 2 kVA cubre la carga crítica de unos 150 W con amplia autonomía. | Configuración A: 50 clientes; B: 120; C: 200 ([Tabla 9](Estudio-Tecnico-Tamano.md)). |
| Acondicionamiento | Puestos de 1,20 m, sillas ergonómicas, monitor a la altura de los ojos e iluminación de 500 lx. | Gabinete en cuarto técnico ventilado; circuito regulado con polo a tierra. | Regiones en Norteamérica cercanas entre la API y la base de datos. |
| Confiabilidad (garantías) | Garantía del fabricante de 1 año, ampliable a 3 años en sitio. | Garantía de 2 a 3 años en red y UPS; discos con garantía de 3 años. | Acuerdos de nivel de servicio publicados por los proveedores; respaldo diario y copia propia. |
| Modularidad | Se agregan puestos uno a uno según la contratación. | Conmutador gestionable ampliable con otro en cascada; NAS con discos reemplazables. | Escalamiento vertical (tamaño de cómputo) y horizontal (más instancias) en minutos. |

*Nota.* Valores de la Tabla 21. Garantías típicas del mercado colombiano (Supuesto). Elaboración propia.

### Fichas técnicas de los equipos clave

Las Tablas 23 y 24 presentan las fichas técnicas del equipo productivo principal (el portátil de desarrollo) y del equipo de respaldo eléctrico, en el formato de ficha de máquina del curso.

**Tabla 23.** *Ficha técnica: portátil de desarrollo*

| **Característica** | **Especificación** |
|:---|:---|
| Uso | Desarrollo *backend* y *frontend*, pruebas con Testcontainers, QA |
| Procesador (capacidad) | 8 a 10 núcleos, 16 hilos (Intel Core i7 de 13.ª generación o AMD Ryzen 7 serie 7000) |
| Memoria y almacenamiento | 32 GB DDR5; SSD NVMe de 1 TB |
| Velocidad de trabajo | Compilación y ejecución de las 371 pruebas unitarias del *backend* en pocos minutos |
| Pantalla | 14” FHD IPS antirreflejo, más monitor externo de 24” |
| Dimensiones y peso | Aprox. 313 × 220 × 18 mm; 1,4 kg |
| Voltaje | Adaptador USB-C de 100–240 V CA, 50/60 Hz; salida 20 V CC |
| Consumo | 45 W promedio en operación (65 W máximo); batería de 57 Wh |
| Garantía | 1 año del fabricante, ampliable a 3 años en sitio |
| Precio | \$4.200.000 + IVA = \$4.998.000 |

*Nota.* Especificaciones de referencia de equipos de gama empresarial disponibles en Bogotá (Supuesto); verificar con la ficha del modelo cotizado. Elaboración propia.

**Tabla 24.** *Ficha técnica: UPS en línea de 2 kVA*

| **Característica** | **Especificación** |
|:---|:---|
| Uso | Respaldo del gabinete de red, el NAS y los puntos de acceso |
| Capacidad | 2 kVA / 1,8 kW; topología en línea de doble conversión |
| Velocidad (tiempo de transferencia) | 0 ms |
| Voltaje | Entrada 120 V CA (rango aprox. 80–138 V), 60 Hz; salida 120 V ± 1 % |
| Autonomía | Más de 60 min con la carga crítica de unos 150 W; aprox. 12 min a plena carga |
| Dimensiones y peso | Aprox. 190 × 420 × 330 mm; 25 kg |
| Consumo propio | Unos 35 W de pérdidas con la carga prevista (eficiencia cercana al 90 %) |
| Baterías | Plomo-ácido selladas de 12 V; reemplazo cada 3 a 4 años |
| Garantía | 2 años |
| Precio | \$2.450.000 + IVA = \$2.915.500; instalación \$250.000 |

*Nota.* Valores típicos de UPS en línea de 2 kVA del mercado (Supuesto). Elaboración propia.

### Infraestructura en la nube

La infraestructura se organiza en tres entornos: **desarrollo**, en los portátiles con Docker y Testcontainers (las pruebas nunca se conectan a la base de datos real, según ADR-002); **pruebas** (*staging*), réplica reducida de producción; y **producción**. La Tabla 25 dimensiona la configuración inicial y la Tabla 26 su escalamiento.

**Tabla 25.** *Dimensionamiento de la infraestructura en la nube por entorno (configuración inicial, años 1 y 2)*

| **Entorno** | **Componente** | **Especificación** | **USD/mes** | **COP/mes** |
|:---|:---|:---|---:|---:|
| Producción | API Spring Boot en contenedores Docker | 2 Droplets de 2 vCPU, 4 GB RAM, 80 GB SSD | US\$48,00 | \$192.000 |
| Producción | Balanceador de carga (TLS) | 1 nodo | US\$12,00 | \$48.000 |
| Producción | Copias de los Droplets | Semanales (20 % del Droplet) | US\$9,60 | \$38.400 |
| Producción | PostgreSQL + Supabase Auth | Plan Pro con cómputo Small (2 GB RAM, 8 GB disco) | US\$30,00 | \$120.000 |
| Producción | Almacenamiento de objetos (respaldos lógicos, recibos PDF) | 250 GB | US\$5,00 | \$20.000 |
| Producción | Monitoreo (Prometheus + Grafana) | 1 Droplet de 1 vCPU, 2 GB RAM | US\$12,00 | \$48.000 |
| Pruebas (*staging*) | API + *frontend* | 1 Droplet de 2 vCPU, 4 GB RAM | US\$24,00 | \$96.000 |
| Pruebas (*staging*) | Proyecto Supabase de pruebas | Cómputo Micro (1 GB RAM) | US\$10,00 | \$40.000 |
| Todos | *Frontend* estático, DNS, CDN y WAF básico | Cloudflare Pages/plan gratuito | US\$0,00 | \$0 |
| Desarrollo | Entorno local | Docker y Testcontainers en los portátiles | US\$0,00 | \$0 |
| **Subtotal sin IVA** |  |  | US\$150,60 | \$602.400 |
| IVA 19 % sobre servicios digitales del exterior |  |  | US\$28,61 | \$114.456 |
| **Total mensual** |  |  | **US\$179,21** | **\$716.856** |

*Nota.* Precios de lista públicos de DigitalOcean y Supabase consultados en 2026 (DigitalOcean, 2026; Supabase, 2026); el plan Pro de Supabase cuesta US\$25 e incluye US\$10 de crédito de cómputo, de modo que Small (US\$15) suma US\$5. TRM = \$4.000 por dólar (Supuesto). Elaboración propia.

**Justificación del dimensionamiento.** Dos instancias de la API permiten actualizar sin detener el servicio (una se actualiza mientras la otra atiende) y toleran la caída de una de ellas. Cada instancia mantiene un *pool* de 10 conexiones (RNF09), muy por debajo del límite de conexiones del cómputo Small de la base de datos. La carga pico estimada en 2028 es de unas 10 peticiones por segundo ([Tabla 9](Estudio-Tecnico-Tamano.md)). Los respaldos combinan tres capas: el respaldo diario incluido en el plan Pro de Supabase, un respaldo lógico propio (`pg_dump` por esquema) en almacenamiento de objetos y una copia semanal cifrada en el NAS de la oficina, lo que cumple la regla 3-2-1 (tres copias, dos medios, una fuera del sitio).

**Tabla 26.** *Escalamiento de la infraestructura en la nube y costo por año*

| **Año** | **Config.** | **Capacidad (clientes)** | **Datos acumulados (GB)** | **Base USD/mes** | **Disco adicional USD/mes** | **Total con IVA USD/mes** | **COP/mes** | **COP/año** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2027 | A | 50 | 1,2 | US\$150,60 | US\$0,00 | US\$179,21 | \$716.856 | \$8.602.272 |
| 2028 | A | 50 | 5,4 | US\$150,60 | US\$0,00 | US\$179,21 | \$716.856 | \$8.602.272 |
| 2029 | B | 120 | 13,7 | US\$265,20 | US\$0,72 | US\$316,44 | \$1.265.771 | \$15.189.255 |
| 2030 | B | 120 | 27,5 | US\$265,20 | US\$2,44 | US\$318,49 | \$1.273.951 | \$15.287.406 |
| 2031 | C | 200 | 47,5 | US\$401,80 | US\$4,94 | US\$484,02 | \$1.936.064 | \$23.232.763 |

*Nota.* Configuraciones A, B y C según la Tabla 25 y el texto. Datos acumulados = clientes promedio × 14,2 MB/mes (10 KB por ingreso con sus líneas, movimientos de inventario, auditoría e índices; Supuesto). Disco adicional de Supabase a US\$0,125 por GB-mes sobre los 8 GB incluidos. Elaboración propia.

El volumen de datos crece con las transacciones: unos 14,2 MB por cliente al mes, hasta 47,5 GB acumulados en 2031. El costo del disco adicional es marginal; lo que impone los escalones de costo es el cómputo de la base de datos.

## Selección de la materia prima e insumos

Las materias primas de un servicio de software son los recursos que se consumen al producirlo. La Tabla 27, en el formato del curso, cuantifica las cantidades anuales, los proveedores, los precios, la disponibilidad y la mano de obra asociada a cada insumo en el año 1.

**Tabla 27.** *Información de equipos, maquinaria y materias primas: insumos del servicio (año 1)*

| **Etapa del proceso** | **Insumo** | **Unidad de medida** | **Cantidad necesaria (año)** | **Proveedor(es)** | **Precios** | **Disponibilidad de entrega** | **Mano de obra necesaria** | **Costo total (año)** | **Costo mensual** |
|:---|:---|:---|:---|:---|:---|:---|:---|---:|---:|
| Operación del servicio | Nube: cómputo, base de datos, autenticación y respaldos | Servicio/mes | 12 meses | DigitalOcean, Supabase, Cloudflare | US\$179,21 al mes | Inmediata | DevOps o desarrollador (0,2 FTE) | \$8.602.272 | \$716.856 |
| Desarrollo | Repositorios y CI/CD (3.000 min/mes incluidos) | Usuario/mes | 3 usuarios × 12 | GitHub | US\$4/usuario | Inmediata | Equipo técnico | \$685.440 | \$57.120 |
| Desarrollo | IDE IntelliJ IDEA Ultimate | Licencia/mes | 2 × 12 | JetBrains | US\$50/licencia | Inmediata | Desarrolladores | \$5.712.000 | \$476.000 |
| Administración y ventas | Correo, ofimática y almacenamiento colaborativo | Usuario/mes | 5 × 12 | Google Workspace | US\$7/usuario | Inmediata | Todo el personal | \$1.999.200 | \$166.600 |
| Soporte | Mesa de ayuda (tickets, base de conocimiento) | Agente/mes | 2 × 12 | Freshdesk | US\$15/agente | Inmediata | Soporte y QA | \$1.713.600 | \$142.800 |
| Operación del servicio | Monitoreo externo de disponibilidad (*uptime*) | Servicio/mes | 12 | UptimeRobot, Better Stack | US\$10/mes | Inmediata | DevOps | \$571.200 | \$47.600 |
| Todas | Antivirus/EDR para estaciones | Equipo/año | 5 equipos | ESET, Kaspersky | \$150.000 por equipo al año | 1–2 días | Desarrollador (instalación) | \$750.000 | \$62.500 |
| Administración | Software contable y facturación electrónica propia | Suscripción mensual | 12 | Alegra, Siigo | \$160.000/mes | Inmediata | Contador, auxiliar | \$1.920.000 | \$160.000 |
| Operación del servicio | Dominio `.co` y certificados TLS | Dominio/año | 1 dominio | Registradores .co; Let's Encrypt | \$130.000/año | Inmediata | DevOps | \$130.000 | \$10.833 |
| Todas | Internet fibra óptica empresarial 500 Mbps | Servicio/mes | 12 | Claro, ETB, Movistar | \$260.000/mes | 5–10 días hábiles | Proveedor | \$3.120.000 | \$260.000 |
| Todas | Internet de respaldo (segundo proveedor) | Servicio/mes | 12 | Segundo operador | \$95.000/mes | 5–10 días hábiles | Proveedor | \$1.140.000 | \$95.000 |
| Todas | Energía eléctrica | kWh | 4.342 kWh/año | Enel Colombia | \$1.050/kWh | Continua | – | \$4.559.058 | \$379.922 |
| Todas | Acueducto y alcantarillado | Servicio/mes | 12 | EAAB | \$60.000/mes | Continua | – | \$720.000 | \$60.000 |
| Soporte y ventas | Telefonía móvil corporativa con equipo | Línea/mes | 2 líneas | Claro, Movistar, Tigo | \$60.000/línea | 1–3 días | – | \$1.440.000 | \$120.000 |
| Implementación | Transporte a bodegas (demos, capacitación, soporte) | Viaje ida y vuelta | 68 viajes/año | Taxi, plataformas de movilidad | \$32.000/viaje | Inmediata | Comercial, implementación | \$2.160.000 | \$180.000 |
| Implementación | Material impreso de capacitación | Juego por cliente | 15 juegos/año | Imprentas de Kennedy | \$45.000/juego | 2–3 días | Implementación | \$675.000 | \$56.250 |
| Administración | Papelería y tóner | Mes | 12 | Panamericana, papelerías locales | \$120.000/mes | 1–2 días | Auxiliar | \$1.440.000 | \$120.000 |
| Todas | Aseo y cafetería (4 h/semana e insumos) | Mes | 12 | Empresas de aseo de Kennedy | \$450.000/mes | 1 semana | 1 persona externa | \$5.400.000 | \$450.000 |
| **Total de materias primas e insumos** |  |  |  |  |  |  |  | **\$42.737.770** | **\$3.561.481** |

*Nota.* Los precios en dólares se convierten a la TRM supuesta de \$4.000 e incluyen IVA del 19 % sobre servicios digitales del exterior. Los precios en pesos son Supuestos de mercado de Bogotá a 2026, salvo los de listas públicas citadas en el texto. Elaboración propia.

> Nota: en la fuente, 68 viajes × \$32.000 daría \$2.176.000, pero la fila registra \$2.160.000 (\$180.000 al mes), que corresponde a 67,5 viajes sin redondear. Se conservan los valores de la fuente.

El consumo de energía se estimó a partir de las cargas de la oficina (Tabla 28): 361,8 kWh al mes (4.342 kWh al año), con un costo de \$379.922 mensuales.

**Tabla 28.** *Estimación del consumo de energía eléctrica de la oficina*

| **Carga** | **Cant.** | **Potencia (W)** | **Horas/día** | **Días/mes** | **kWh/mes** |
|:---|:---:|---:|---:|---:|---:|
| Portátiles | 5 | 45 | 9,0 | 22 | 44,5 |
| Monitores | 5 | 22 | 9,0 | 22 | 21,8 |
| Red (enrutador, conmutador, AP) | 1 | 45 | 24,0 | 30 | 32,4 |
| NAS | 1 | 25 | 24,0 | 30 | 18,0 |
| Pérdidas de la UPS | 1 | 35 | 24,0 | 30 | 25,2 |
| Iluminación LED (70 m² × 9 W/m²) | 1 | 630 | 10,0 | 22 | 138,6 |
| Impresora (promedio) | 1 | 30 | 9,0 | 22 | 5,9 |
| Televisor | 1 | 120 | 2,0 | 22 | 5,3 |
| Nevera | 1 | 49 | 24,0 | 30 | 35,3 |
| Microondas y cafetera | 1 | 1.200 | 0,5 | 22 | 13,2 |
| Ventilación del cuarto técnico | 1 | 30 | 24,0 | 30 | 21,6 |
| **Total** |  |  |  |  | **361,8** |

*Nota.* Potencias promedio de operación (no de placa). Con una tarifa no residencial de \$1.050/kWh (Supuesto; incluye la contribución del 20 %), el costo es de \$379.922/mes. Elaboración propia.

En total, las materias primas e insumos del año 1 cuestan \$3.561.481 al mes (\$42.737.770 al año). Los volúmenes anuales más relevantes son: 12 meses de infraestructura en la nube para hasta 40 clientes, 68 viajes a bodegas, 15 juegos de material de capacitación y 4.342 kWh de energía. Desde 2029 el costo de la nube sube por los escalamientos de la Tabla 26, y las licencias por usuario crecen con la plantilla.

## Selección del personal de producción

### Estructura y funciones

El personal se clasifica en mano de obra directa (MOD), que produce el servicio; mano de obra indirecta (MOI), que apoya la producción sin transformar directamente el producto; y personal administrativo. La Tabla 29 resume funciones y perfiles.

**Tabla 29.** *Cargos, funciones y perfiles del personal*

| **Cargo** | **Tipo** | **Funciones principales** | **Perfil** |
|:---|:---:|:---|:---|
| Desarrollador *backend* sénior (líder técnico) | MOD | Arquitectura, módulos críticos (multiempresa, seguridad), revisión de código, migraciones. | Ing. de sistemas; 4+ años en Java/Spring. |
| Desarrollador *full-stack* | MOD | Funcionalidades de *frontend* y *backend*, corrección de incidencias. | Ing. de sistemas o tecnólogo; 2+ años en React y Java. |
| Especialista de implementación y soporte | MOD | Demostraciones técnicas, carga de datos, capacitación, mesa de ayuda de primer nivel, visitas. | Tecnólogo en sistemas; habilidades pedagógicas. |
| Analista de calidad (QA) | MOI | Casos de prueba, pruebas de aceptación, segundo nivel de soporte (desde 2028). | Ing. o tecnólogo; pruebas automatizadas. |
| Ingeniero DevOps/SRE | MOI | CI/CD, nube, respaldos, monitoreo, seguridad de la infraestructura (desde 2029). | Ing. de sistemas; Docker, Linux, nube. |
| Gerente general | ADM | Dirección, finanzas, alianzas, responsable del SG-SST y de protección de datos. | Profesional con formación en gestión. |
| Ejecutivo comercial | ADM | Prospección en Kennedy, demostraciones, contratos, relación con clientes. | Técnico o profesional en ventas; conocimiento del sector. |
| Auxiliar administrativo y de cartera | ADM | Facturación propia, cartera, archivo, nómina (desde 2029). | Técnico en contabilidad o administración. |
| Contador público | Externo | Contabilidad, impuestos, nómina electrónica (prestación de servicios). | Contador con tarjeta profesional. |

*Nota.* En 2027, las pruebas de QA y la operación de la nube las asumen los desarrolladores. Elaboración propia.

### Salarios y factor prestacional

Los salarios se fijan con referencia al mercado: según Indeed, un desarrollador *backend* gana en promedio \$5.190.157 al mes en Colombia (\$5.092.681 en Bogotá) y un desarrollador Java \$3.779.492 (Indeed Colombia, 2026a, 2026b); son promedios de pocas observaciones, por lo que se usan como orientación. Para 2026, el salario mínimo es de \$1.750.905 (Presidencia de la República de Colombia, 2025a) y el auxilio de transporte de \$249.095, que se paga a quienes ganan hasta dos salarios mínimos (Presidencia de la República de Colombia, 2025b).

El costo para el empleador se calcula con el factor prestacional colombiano:

- **Prestaciones sociales** (Congreso de la República de Colombia, 1950): cesantías 8,33 %, intereses sobre cesantías 1 % (12 % anual sobre las cesantías), prima de servicios 8,33 % (las tres sobre salario más auxilio de transporte) y vacaciones 4,17 % (sobre salario).
- **Seguridad social y parafiscales**: pensión 12 %, ARL clase de riesgo I 0,522 % (trabajo de oficina) y caja de compensación familiar 4 %.
- **Exoneración**: la empresa será una sociedad (persona jurídica declarante del impuesto de renta) y todos sus trabajadores ganan menos de 10 SMMLV, por lo que está exonerada de la cotización de salud del empleador (8,5 %) y de los aportes a ICBF (3 %) y SENA (2 %), según el artículo 114-1 del Estatuto Tributario (Presidencia de la República de Colombia, 1989b).

Así, el factor prestacional es del 38,35 % sobre el salario (más el efecto del auxilio cuando aplica), o del 51,85 % si no hubiera exoneración. El 33 % que usa la diapositiva del curso es una simplificación que omite parte de la seguridad social y subestima el costo real, como muestra la Tabla 31.

**Tabla 30.** *Personal del año 1 (2027), salarios y costo total para el empleador*

| **Cargo** | **N.º** | **Salario mensual** | **Aux. de transporte** | **Prestaciones sociales** | **Seg. social y parafiscales** | **Total mensual** | **Total anual** |
|:---|:---:|---:|---:|---:|---:|---:|---:|
| *Mano de obra directa* |  |  |  |  |  |  |  |
| Desarrollador *backend* Java sénior (líder técnico) | 1 | \$5.190.000 | – | \$1.132.977 | \$857.492 | \$7.180.469 | \$86.165.626 |
| Desarrollador *full-stack* (Java/React) | 1 | \$3.780.000 | – | \$825.174 | \$624.532 | \$5.229.706 | \$62.756.467 |
| Especialista de implementación y soporte | 1 | \$2.600.000 | \$249.095 | \$611.570 | \$429.572 | \$3.890.237 | \$46.682.846 |
| *Personal administrativo* |  |  |  |  |  |  |  |
| Gerente general | 1 | \$6.000.000 | – | \$1.309.800 | \$991.320 | \$8.301.120 | \$99.613.440 |
| Ejecutivo comercial | 1 | \$2.500.000 | \$249.095 | \$589.740 | \$413.050 | \$3.751.885 | \$45.022.622 |
| *Prestación de servicios (sin prestaciones)* |  |  |  |  |  |  |  |
| Contador público (honorarios) | 1 | \$1.200.000 | – | – | – | \$1.200.000 | \$14.400.000 |
| **Total** |  | \$20.070.000 | \$498.190 | \$4.469.261 | \$3.315.965 | **\$29.553.417** | **\$354.641.001** |

*Nota.* Valores de 2026 (precios constantes). Prestaciones = cesantías 8,33 % + intereses 1 % + prima 8,33 % sobre salario más auxilio, y vacaciones 4,17 % sobre salario. Seguridad social y parafiscales = pensión 12 % + ARL riesgo I 0,522 % + caja de compensación 4 %; salud (8,5 %), ICBF (3 %) y SENA (2 %) exonerados por el art. 114-1 del Estatuto Tributario. Auxilio de transporte solo para salarios ≤ 2 SMMLV (\$3.501.810). Salario, auxilio, prestaciones y seguridad social son valores unitarios por trabajador; los totales multiplican por el número de trabajadores. El analista de QA (\$3.200.000) ingresa en 2028, y el ingeniero DevOps (\$5.500.000) y el auxiliar administrativo (\$1.900.000) en 2029 (Tabla 32). Salarios del *backend* y *full-stack* redondeados de Indeed Colombia (2026a, 2026b); los demás son Supuestos. Elaboración propia.

**Tabla 31.** *Costo mensual por trabajador: factor simplificado del 33 % frente al factor prestacional colombiano*

| **Cargo** | **Con 33 %** | **Real con exoneración** | **Real sin exoneración** | **Diferencia (real/33 %)** |
|:---|---:|---:|---:|---:|
| Desarrollador *backend* Java sénior (líder técnico) | \$6.902.700 | \$7.180.469 | \$7.881.119 | 4,0 % |
| Especialista de implementación y soporte | \$3.707.095 | \$3.890.237 | \$4.241.237 | 4,9 % |

*Nota.* “Con 33 %” = salario × 1,33 + auxilio de transporte cuando aplica. “Real con exoneración” aplica el factor del 38,35 %; “sin exoneración” suma salud, ICBF y SENA (51,85 %). Elaboración propia.

Además, los trabajadores que ganan hasta dos salarios mínimos reciben dotación de calzado y vestido tres veces al año (Congreso de la República de Colombia, 1950), valorada en \$160.000 por entrega (Supuesto). La nómina del año 1 cuesta \$29.553.417 al mes y \$354.641.001 al año, incluidos los honorarios del contador.

### Plantilla por año

La plantilla crece con los clientes para mantener la capacidad instalada de la [Tabla 9](Estudio-Tecnico-Tamano.md): un especialista de soporte por cada 40 clientes y desarrolladores adicionales para el plan de producto (facturación electrónica, alertas, integración con básculas). Se trabaja un turno diurno de lunes a viernes y un turno rotativo de soporte los sábados de 8:00 a 12:00, porque las bodegas operan ese día; las horas del sábado se compensan dentro de la jornada máxima de 42 horas semanales (Congreso de la República de Colombia, 2021). El soporte fuera de horario se limita a incidentes críticos de disponibilidad, con turnos de disponibilidad remunerados y respetando la desconexión laboral (Congreso de la República de Colombia, 2022).

**Tabla 32.** *Plantilla de personal, turnos y costo de nómina por año*

| **Año** | **Operarios MOD** | **MOI** | **Admin.** | **Total empleados** | **Turnos** | **Horas por semana** | **Horas-hombre al año (MOD y MOI)** | **Costo anual de personal** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2027 | 3 | 0 | 2 | 5 | 1 + sábado | 42 | 6.552 | \$354.641.001 |
| 2028 | 3 | 1 | 2 | 6 | 1 + sábado | 42 | 8.736 | \$411.285.191 |
| 2029 | 5 | 2 | 3 | 10 | 1 + sábado | 42 | 15.288 | \$647.098.103 |
| 2030 | 6 | 2 | 4 | 12 | 1 + sábado | 42 | 17.472 | \$738.803.571 |
| 2031 | 8 | 2 | 4 | 14 | 1 + sábado | 42 | 21.840 | \$848.242.884 |

*Nota.* Turno único diurno de lunes a viernes y turno rotativo de soporte el sábado (8:00–12:00) compensado dentro de la jornada máxima de 42 h/semana (Ley 2101 de 2021). Costo anual a precios constantes de 2026, incluye honorarios del contador. MOD: desarrolladores y especialistas de implementación y soporte; MOI: QA y DevOps. Elaboración propia.

## Distribución de la planta

Una buena distribución de la planta es la que proporciona condiciones de trabajo aceptables y permite la operación más económica, manteniendo las condiciones óptimas de seguridad y bienestar para los trabajadores (Baca Urbina, 2013).

### Objetivos y principios

- **Eficiencia:** integrar en un solo espacio abierto a desarrolladores y soporte, que se consultan constantemente, y ubicar la sala de capacitación junto a la entrada.
- **Seguridad:** rutas de evacuación despejadas hacia la única salida, cuarto técnico con acceso restringido y ventilación, y separación entre el área de clientes y el área de trabajo.
- **Comodidad:** 4 m² por puesto en el área abierta, iluminación de 500 lx y ruido controlado mediante divisiones en gerencia y sala.
- **Optimizar la mano de obra y minimizar movimientos:** las rutas internas de la implementación suman solo 19 m (Figura 5).
- **Minimizar la inversión y optimizar el espacio:** 70 m² para seis puestos, gerencia, sala y servicios; circulación de solo el 11 % del área.
- **Flexibilidad:** el área abierta admite hasta ocho puestos reorganizando el mobiliario, y la sala puede convertirse en puestos temporales mientras se ejecuta la ampliación de 2029.

### Pasos del estudio de distribución

Se siguieron los cinco pasos del estudio de distribución en planta (Meyers & Stephens, 2006):

1. **Análisis del producto.** El servicio no tiene un flujo físico de materiales; lo que fluye son personas (clientes y personal) y documentos (propuestas y contratos). Por eso se usa una distribución por funciones, con un área abierta de producción y áreas cerradas para la gerencia y la atención de clientes.
2. **Análisis del equipo.** Seis puestos de 1,20 × 0,60 m con silla, un escritorio de gerencia en L, una mesa de reuniones para seis personas, un gabinete de 9U con UPS y NAS, una impresora y un archivador (Tabla 21).
3. **Espacio total.** Con el método de superficies, cada puesto requiere unos 4 m² (superficie estática del mueble más superficie de gravitación de la silla y superficie de circulación); los seis puestos ocupan 24 m², y la suma de áreas funcionales más circulación da 70 m².
4. **Áreas, incluidos los servicios auxiliares.** Se dimensionaron la recepción, la sala, la gerencia, el archivo, la cocineta, el baño accesible y el cuarto técnico, que concentra la acometida de energía regulada, las acometidas de los dos proveedores de internet, la UPS y el gabinete de red (Tabla 33).
5. **Controles.** Se verificó que las rutas del cursograma sean cortas y no generen congestión, que los clientes no atraviesen el área de desarrollo, que las puertas abran sin obstruir el corredor y que el plano cumpla con una salida señalizada y extintores accesibles.

![Plano a escala 1:80 de la oficina de 10 por 7 metros con sus áreas y cotas](images/estudios/estudio-plano-oficina.png)

**Figura 7.** *Plano a escala de la oficina de RecyOps.* *Nota.* Escala 1:80; cotas en metros. P1 a P6: puestos de trabajo. Elaboración propia.

**Tabla 33.** *Áreas requeridas por la oficina de RecyOps*

| **Descripción** | **Dimensiones (m)** | **Área (m²)** |
|:---|:---:|---:|
| *Áreas productivas* |  |  |
| &emsp; Área abierta de desarrollo y soporte (6 puestos de 1,20 m) | 8,00 × 3,00 | 24,0 |
| &emsp; Sala de reuniones, demostración y capacitación | 4,00 × 3,00 | 12,0 |
| &emsp; **Subtotal** |  | **36,0** |
| *Áreas administrativas* |  |  |
| &emsp; Gerencia | 3,00 × 3,00 | 9,0 |
| &emsp; Recepción y espera | 2,00 × 3,00 | 6,0 |
| &emsp; Archivo, impresora y almacén (incluye RAEE temporal) | 2,00 × 1,00 | 2,0 |
| &emsp; **Subtotal** |  | **17,0** |
| *Servicios auxiliares* |  |  |
| &emsp; Cuarto técnico (gabinete, UPS, NAS, acometidas de internet) | 2,00 × 1,00 | 2,0 |
| &emsp; Baño accesible | 2,00 × 2,00 | 4,0 |
| &emsp; Cocineta | 1,00 × 3,00 | 3,0 |
| &emsp; **Subtotal** |  | **9,0** |
| *Circulaciones* |  |  |
| &emsp; Corredor principal | 8,00 × 1,00 | 8,0 |
| &emsp; **Subtotal** |  | **8,0** |
| **Área total** | 10,00 × 7,00 | **70,0** |

*Nota.* Dimensiones tomadas del plano de la Figura 7. Elaboración propia.

## Obras físicas y adecuaciones

La oficina se arrienda en obra gris o con acabados básicos, por lo que se requieren adecuaciones: cableado estructurado de categoría 6 certificado para diez puntos (seis puestos, gerencia, sala, punto de acceso e impresora), red eléctrica regulada con circuito dedicado para la UPS conforme al Reglamento Técnico de Instalaciones Eléctricas (RETIE), iluminación LED de 500 lx en los puestos, divisiones livianas para la gerencia y la sala, ventilación forzada del cuarto técnico, pintura y señalización, y control de acceso. No se requiere aire acondicionado: el clima templado de Bogotá y la baja carga térmica del gabinete (unos 150 W) se manejan con ventilación forzada. La Tabla 34 valora las obras y los elementos de seguridad y salud en el trabajo.

**Tabla 34.** *Obras físicas, adecuaciones y elementos de seguridad y salud en el trabajo*

| **Concepto** | **Cantidad** | **Valor (IVA incluido)** |
|:---|:---:|---:|
| Cableado estructurado categoría 6 con certificación | 10 puntos | \$1.600.000 |
| Red eléctrica regulada: circuito dedicado a UPS, 10 tomas, tablero (RETIE) | 1 global | \$2.200.000 |
| Iluminación LED (paneles 60 × 60 cm, 500 lx en puestos) | 8 paneles | \$1.260.000 |
| Divisiones livianas para gerencia y sala (*drywall* y vidrio) | 1 global | \$3.500.000 |
| Ventilación forzada del cuarto técnico | 1 global | \$450.000 |
| Pintura y señalización de áreas | 1 global | \$700.000 |
| Cerradura digital y cámara IP en el acceso | 1 global | \$900.000 |
| **Subtotal obras físicas y adecuaciones** |  | **\$10.610.000** |
| Extintor multipropósito ABC de 10 lb | 2 | \$250.000 |
| Extintor de agente limpio de 3.700 g (equipos electrónicos) | 1 | \$390.000 |
| Botiquín de primeros auxilios | 1 | \$180.000 |
| Camilla rígida con inmovilizadores | 1 | \$320.000 |
| Lámparas de emergencia | 4 | \$380.000 |
| Detectores de humo | 4 | \$260.000 |
| Señalización de evacuación (NTC 1461) | 1 | \$250.000 |
| Reposapiés ergonómicos | 6 | \$510.000 |
| **Subtotal elementos de SST y emergencias** |  | **\$2.540.000** |

*Nota.* Valores de referencia de contratistas y ferreterías de Bogotá a 2026 (Supuesto). Elaboración propia.

---

Anterior: [Estudio-Tecnico-Tamano](Estudio-Tecnico-Tamano.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Calidad](Estudio-Tecnico-Calidad.md) · [Referencias](Estudio-Tecnico-Referencias.md)
