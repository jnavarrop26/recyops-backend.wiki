# RecyOps: plataforma SaaS para la gestión operativa de bodegas de reciclaje en la localidad de Kennedy, Bogotá

**Navarro Parody José A.**
jnavarrop@ucentral.edu.co

Profesor: MSc. Sandra Marcela Díaz Calderón

Facultad de Ingeniería y Ciencias Básicas · Formulación y Evaluación de Proyectos

Artículo en PDF: [articulo.pdf](archivos/articulo.pdf) · Ver también: [Presentación](Divulgacion-Presentacion.md) · [Capturas del producto](Divulgacion-Capturas.md)

## Resumen

Las bodegas de reciclaje de Kennedy registran el material que compran en cuadernos o celulares, lo que provoca errores de pesaje y de liquidación y deja sin trazabilidad un eslabón clave de la economía circular. Este artículo formula y evalúa RecyOps, un sistema web SaaS multiempresa que automatiza el registro de ingresos, el inventario, las entregas y la liquidación del material reciclable, alineado con los ODS 12 y 11. Se presentan el estudio de mercado y de tamaño, la ingeniería del proyecto, el prototipo funcional (13 de 14 requisitos funcionales implementados y 373 pruebas automatizadas aprobadas) y la evaluación financiera para una operación atendida por una sola persona entre 2027 y 2029. Con una inversión inicial de \$34,3 millones, el proyecto alcanza ingresos de \$263,3 millones en 2029, margen neto de 41,7 %, razón corriente superior a 3,3 y endeudamiento inferior al 30 %, con una TIR de 136 % y recuperación de la inversión en 1,2 años.

## Palabras clave

Economía circular; reciclaje; software como servicio (SaaS); trazabilidad de materiales; evaluación financiera; ODS 12.

## I. Introducción

Colombia generó 32,53 millones de toneladas de residuos sólidos y productos residuales en 2023, equivalentes a 624 kg por habitante; solo el 10,51 % se recicló o volvió a utilizarse y el 1,2 % terminó directamente en el ambiente (DANE, 2025). Entre 2012 y 2023 la tasa de reciclaje pasó de 4,62 % a 10,51 % (Fig. 1), lo que evidencia un sector en crecimiento cuya base son las bodegas que compran, clasifican y revenden el material. En la localidad de Kennedy, la Alcaldía intervino 564 bodegas de reciclaje entre 2025 y febrero de 2026 (Alcaldía Mayor de Bogotá, 2026). Estas bodegas registran el pesaje y la liquidación de forma manual, lo que genera errores de cálculo, material no contabilizado y desconexión entre lo que entra y lo que sale. El problema de ingeniería es la ausencia de una herramienta asequible que dé trazabilidad y control a estas operaciones, en línea con el ODS 12 (meta 12.5: reducir la generación de desechos mediante reciclaje y reutilización) y el ODS 11 (meta 11.6: gestión de los residuos municipales) (Naciones Unidas, 2015).

![Gráfico de barras con la tasa de aprovechamiento y la tasa de reciclaje y nueva utilización en Colombia, 2012 a 2023p](images/divulgacion/articulo-fig01-tasas-dane.png)

*Fig. 1. Tasa de aprovechamiento y tasa de reciclaje y nueva utilización de residuos sólidos en Colombia, 2012–2023p (p = provisional). Elaboración propia con datos de DANE (2025), gráficos 5 y 6.*

<details>
<summary>Datos de la Fig. 1</summary>

| Año | Tasa de aprovechamiento (%) | Tasa de reciclaje y nueva utilización (%) |
|---|---:|---:|
| 2012 | 50,10 | 4,62 |
| 2013 | 51,87 | 4,90 |
| 2014 | 53,07 | 5,26 |
| 2015 | 52,79 | 4,99 |
| 2016 | 51,31 | 4,94 |
| 2017 | 53,52 | 6,98 |
| 2018 | 53,93 | 7,89 |
| 2019 | 54,68 | 8,99 |
| 2020 | 56,85 | 10,54 |
| 2021 | 57,63 | 11,09 |
| 2022 | 60,98 | 10,68 |
| 2023p | 60,68 | 10,51 |

</details>

Las soluciones existentes se ubican en dos extremos. Por un lado, hojas de cálculo como Excel, sin control de acceso, validación ni integración entre procesos; por otro, sistemas ERP industriales costosos y sobredimensionados para organizaciones de base. Entre las alternativas especializadas, Recypuntos conecta consumidores con recicladores (Recon Colombia, 2022); Nexus y ReMatter atienden a chatarrerías con licencias planas (Capterra, 2025); FieldMotion gestiona trabajo en campo (Fieldmotion, 2025); y la digitalización con IoT avanza en América Latina (BID, 2025; AMCS, 2025). Ninguna cubre de forma integral el ingreso por pesaje, el inventario y la liquidación de una bodega pequeña o mediana.

La solución propuesta es RecyOps, una plataforma SaaS multiempresa desarrollada con el Proceso Unificado Racional (RUP), requisitos bajo IEEE 830 (IEEE, 1998) y evaluación de calidad alineada con ISO/IEC 25010 (ISO/IEC, 2011). La formulación del proyecto integra el estudio de mercado, el estudio técnico de tamaño y requerimientos, y la evaluación financiera con estados proyectados a tres años.

El documento se organiza así: la sección II presenta la solución propuesta, el cliente, el entorno competitivo y la ingeniería del proyecto; la sección III describe el prototipo, sus requisitos y costos; la sección IV expone los resultados técnicos, los estados financieros y la evaluación financiera; y la sección V presenta las conclusiones.

## II. Solución propuesta: SaaS multiempresa formulado con RUP

### II-A. Descripción del servicio

RecyOps es un software como servicio al que cada bodega accede por navegador. Incluye los módulos de ingreso de material (peso bruto, tara, neto, precio por kilogramo, recibo y pago), inventario con ajustes y mermas, entregas bajo convenio con recibo en PDF, catálogo de bodegas y materiales (categoría, resina y color), equipo y tareas, tablero con reportes en PDF y Excel, alertas de stock bajo, control de acceso por roles y auditoría. La facturación electrónica ante la DIAN queda como trabajo futuro mediante la API de Factus (Factus, 2025). El servicio se comercializa en tres planes (Tabla I).

**Tabla I. Planes y tarifas de RecyOps (sin IVA)**

| Plan | Alcance | Mezcla | Tarifa/mes | Implementación |
|---|:---:|:---:|---:|---:|
| Básico | 1 bodega | 50 % | \$590.000 | \$800.000 |
| Profesional | hasta 3 | 35 % | \$850.000 | \$1.500.000 |
| Empresarial | ilimitadas | 15 % | \$1.900.000 | \$3.000.000 |
| **Promedio ponderado** | | | **\$877.500** | **\$1.375.000** |

### II-B. Cliente y usuario

El cliente son las bodegas de reciclaje pequeñas y medianas, las estaciones de clasificación y aprovechamiento (ECA) y las asociaciones de recicladores de Kennedy, en especial de Patio Bonito, donde se concentra la mayor parte de las bodegas. Los usuarios son tres: el operario de bodega, que registra los ingresos; el administrador de la empresa, que gestiona inventario, convenios y reportes; y el superadministrador de la plataforma, que da de alta a las empresas. Los requisitos se levantaron mediante entrevistas en una bodega de la localidad.

### II-C. Entorno competitivo (cinco fuerzas de Porter)

*Rivalidad:* media; existen soluciones para chatarra (Nexus, ReMatter) y para el ciudadano (Recypuntos), pero no una centrada en la bodega local. *Amenaza de sustitutos:* alta, porque el cuaderno y la hoja de cálculo son gratuitos; RecyOps compite mostrando la reducción de errores de liquidación. *Poder de los clientes:* alto, por ser microempresas sensibles al precio, lo que justifica el plan Básico de \$590.000. *Poder de los proveedores:* bajo; la infraestructura en la nube se contrata con precios de lista públicos (Render, 2026; Supabase, 2026; Vercel, 2026). *Amenaza de nuevos entrantes:* media; la barrera técnica es baja, pero el conocimiento del proceso de la bodega y el aislamiento de datos entre empresas son difíciles de replicar.

### II-D. Ingeniería del proyecto

La arquitectura es un monolito modular de 14 módulos (Fig. 2): un frontend React 18 con TypeScript consume la API REST en Spring Boot 4.1 con Java 21; la autenticación se delega a Supabase Auth con JWT ES256, y los datos residen en PostgreSQL con un esquema por empresa, lo que aísla la información de cada cliente. Cada petición pasa por una cadena de filtros de límite de peticiones (120 por minuto por IP), validación del token, rol y resolución de la empresa.

![Diagrama de contexto: tres actores acceden al frontend SPA, que llama a la API RecyOps; la API usa Supabase Auth y PostgreSQL; Prometheus y Grafana supervisan la API](images/divulgacion/contexto.png)

*Fig. 2. Diagrama de contexto de RecyOps: actores, API y servicios externos.*

La Fig. 2 muestra el sistema desde fuera. A la izquierda están los tres actores humanos (operario, administrador de empresa y superadministrador de la plataforma), que acceden por el frontend SPA. El frontend envía cada petición a la API con un token JWT en la cabecera; la API consulta a Supabase Auth para el inicio de sesión y la recuperación de contraseña y obtiene de allí las llaves públicas (JWKS) con que valida los tokens. Los datos se guardan en PostgreSQL, en el esquema público y en un esquema por empresa que la API selecciona con `search_path`. En la parte inferior, Prometheus recoge las métricas de la API y Grafana las presenta.

El cálculo central del ingreso de material aplica las reglas de negocio RB01 y RB02: si no se indica precio se usa el precio base del material.

$$
w_{\text{neto}} = \max\left(0,\; w_{\text{bruto}} - w_{\text{tara}}\right) \tag{1}
$$

$$
\text{Subtotal} = w_{\text{neto}} \times p_{\text{kg}} \tag{2}
$$

El tamaño del proyecto lo determina la capacidad del recurso humano. Con una sola persona que reparte su tiempo entre operación técnica (70 %) y administración y ventas (30 %), la capacidad máxima es de $C=25$ clientes. Los clientes atendidos al cierre de cada año son

$$
N_t = \min\left(D_t,\; C\right), \tag{3}
$$

donde $D_t$ es la demanda proyectada: 15, 35 y 65 clientes para 2027, 2028 y 2029. Así, se atienden 15 clientes en 2027 y 25 en 2028 y 2029, con 10 y 40 clientes de demanda no atendida. Los ingresos de cada año se calculan como

$$
I_t = \bar{N}_t \cdot 12 \cdot \bar{T} + A_t \cdot \bar{F}, \tag{4}
$$

donde $\bar{N}_t$ es el promedio de clientes del año, $\bar{T}$ = \$877.500 la tarifa mensual ponderada, $A_t$ las altas del año y $\bar{F}$ = \$1.375.000 el cobro ponderado de implementación. Para 2027, $I = 7{,}5\cdot 12\cdot 877.500 + 15\cdot 1.375.000$ = \$99.600.000.

## III. Prototipo de la solución

El prototipo funcional es la versión 0.1.0 de RecyOps, una aplicación web que se usa desde el navegador del computador o del celular. Las capturas de esta sección se tomaron en un ambiente de pruebas recién creado, con los usuarios de demostración *Administrador Demo* y *Operador Demo*; por eso varias pantallas aparecen sin registros.

La Fig. 3 muestra el formulario de registro de ingreso. Está dividido en tres bloques: los datos del cliente que entrega el material (cédula, nombre, teléfono y correo); la procedencia y recepción (entidad con convenio, ciudad, lugar, bodega de destino, encargado de la recepción, fecha y placa del vehículo); y los materiales, donde por cada uno se elige el material y se digitan el peso bruto y la tara. El peso neto y el total se calculan automáticamente con (1) y (2), y el servidor los vuelve a calcular para evitar manipulaciones.

![Formulario de registro de ingreso con los bloques Cliente, Procedencia y recepción y Materiales](images/divulgacion/05-ingreso-registrar.jpg)

*Fig. 3. Prototipo: formulario de registro de ingreso de material.*

La Fig. 4 presenta el tablero de inicio, la primera pantalla después de iniciar sesión. Resume la actividad diaria de la operación en el rango elegido (por defecto, los últimos 7 días): una gráfica de barras compara el número de ingresos con el de entregas, una gráfica de líneas compara el peso ingresado con el recibido en kilogramos, y una tabla desglosa por día los ingresos, el peso, su valor en pesos y las entregas, con el total del rango en la última fila. La Fig. 5 muestra el historial de ingresos, que separa los ingresos del día de los anteriores y permite filtrar por rango de fechas con paginación. La Fig. 6 corresponde al inventario: se elige una bodega y se consulta el stock de cada material; el interruptor *Solo bajo el mínimo* filtra los materiales que necesitan reposición, base de las alertas de stock bajo (RF07).

![Tablero de inicio con gráficas de ingresos, entregas y pesos y tabla por día](images/divulgacion/01-inicio.jpg)

*Fig. 4. Tablero de inicio con ingresos, entregas y pesos por día.*

![Historial de ingresos con filtros de fecha desde y hasta](images/divulgacion/06-ingreso-historial.jpg)

*Fig. 5. Historial de ingresos con filtro por fechas.*

![Pantalla de inventario con selector de bodega e interruptor Solo bajo el mínimo](images/divulgacion/07-inventario.jpg)

*Fig. 6. Inventario por bodega con filtro de stock bajo el mínimo.*

Los catálogos que alimentan la operación aparecen en las Figs. 7–9. En la pantalla de bodegas (Fig. 7) el administrador crea las bodegas de la empresa y las busca por nombre, estado y tipo de organización. El catálogo de materiales (Fig. 8) es la base de la liquidación: cada material se describe por categoría (metal, papel, cartón o plástico), resina para los plásticos (por ejemplo, HDPE o LDPE), color, empaque (paca o granel), precio base por kilogramo y estado; ese precio base se aplica en un ingreso cuando el operario no indica otro (regla RB02). La pantalla de proveedores (Fig. 9) registra a quienes venden material a la bodega y permite buscarlos por nombre o NIT y por estado.

![Pantalla de bodegas con filtros por nombre, estado y tipo de organización](images/divulgacion/08-bodegas.jpg)

*Fig. 7. Gestión de bodegas con filtros por nombre, estado y tipo.*

![Catálogo de materiales con categoría, resina, color, empaque, precio base y estado](images/divulgacion/09-materiales.jpg)

*Fig. 8. Catálogo de materiales con categoría, resina, color, empaque y precio base.*

![Pantalla de proveedores con búsqueda por nombre o NIT y filtro por estado](images/divulgacion/10-proveedores.jpg)

*Fig. 9. Gestión de proveedores de material reciclable.*

La gestión del personal se ilustra en las Figs. 10–12. La pantalla de trabajadores (Fig. 10) lista a cada usuario con su nombre, usuario, correo, rol (ADMIN u OPERARIO), bodega y estado, y permite crearlos o editarlos. El tablero de tareas (Fig. 11) organiza el trabajo del equipo en cinco columnas según su estado: pendiente, en progreso, completada, revisión y cancelada. Por último, la vista *Mis tareas* (Fig. 12) muestra al operario solo lo que tiene asignado, ordenado por urgencia.

![Lista de trabajadores con nombre, usuario, correo, rol, bodega y estado](images/divulgacion/02-trabajadores.jpg)

*Fig. 10. Gestión de trabajadores con rol, bodega y estado.*

![Tablero de tareas con cinco columnas por estado](images/divulgacion/03-tareas.jpg)

*Fig. 11. Tablero de tareas del equipo por estado.*

![Vista Mis tareas sin tareas asignadas](images/divulgacion/04-mis-tareas.jpg)

*Fig. 12. Vista* Mis tareas *del operario.*

La Tabla II resume los requisitos funcionales (RF) y no funcionales (RNF) especificados en el Anexo I del proyecto.

**Tabla II. Requisitos funcionales y no funcionales**

| ID | Descripción |
|---|---|
| RF01–RF02 | Registro de ingresos (pesaje, precio y total), pago y recibo |
| RF03 | Entregas bajo convenio con estados |
| RF04 | Inventario con ajustes, mermas e historial |
| RF05 | Tablero y reportes en PDF y Excel |
| RF06, RF13 | Control de acceso por roles; autenticación y recuperación |
| RF07 | Alertas de stock bajo (parcial) |
| RF08–RF11 | Bodegas, materiales, proveedores, convenios, tareas y trabajadores |
| RF12, RF14 | Alta de empresas (multiempresa); logs y auditoría |
| RNF01 | Usabilidad: SUS ≥ 80; ingreso en máximo 2 clics |
| RNF04–05 | Seguridad y aislamiento de datos entre empresas |
| RNF06 | Rendimiento: registro de ingreso con P95 &lt; 800 ms |
| RNF07 | Disponibilidad y observabilidad (Prometheus, Grafana) |
| RNF08 | Mantenibilidad: cobertura de servicios ≥ 70 % |
| RNF02, 03, 09 | Escalabilidad, confiabilidad y costo |

Los costos de construcción y operación se definieron para una operación de una persona que trabaja desde casa (Tabla III). La inversión en equipos es de \$7.520.800 con IVA y el costo mensual operativo, sin incluir la mano de obra, es de \$843.201; la nube (Render, Supabase Pro, Vercel Pro y GitHub) cuesta US\$70 más IVA al mes, es decir, \$333.200 a una TRM de \$4.000. La viabilidad de construcción está demostrada porque el prototipo ya existe y la infraestructura se contrata bajo demanda, sin compras de servidores propios.

**Tabla III. Requerimientos de equipos y servicios**

| Requerimiento | Inversión | Costo/mes |
|---|---:|---:|
| Portátil de desarrollo, monitor y kit ergonómico | \$5.854.800 | \$97.580 |
| Diadema USB (demos y soporte remotos) | \$226.100 | \$3.768 |
| Escritorio y silla ergonómica | \$1.439.900 | \$11.999 |
| Coworking por horas (capacitaciones) | -- | \$100.000 |
| Nube y CI/CD (Render, Supabase, Vercel, GitHub) | -- | \$333.200 |
| Comunicaciones y servicios de apoyo | -- | \$296.653 |
| **Total** | **\$7.520.800** | **\$843.201** |

*Costo mensual de equipos = depreciación lineal (5 años cómputo, 10 años muebles). Mano de obra: 1 persona, 0,7 operación técnica y 0,3 administración y ventas.*

## IV. Resultados

### IV-A. Resultados técnicos del prototipo

Se implementaron 13 de los 14 requisitos funcionales y uno quedó parcial (RF07, alertas). El backend cuenta con 14 controladores REST, 13 servicios, 15 entidades JPA y 7 migraciones de base de datos. Se ejecutaron 373 pruebas automatizadas en 29 clases, todas aprobadas: 371 unitarias y 2 de integración con Testcontainers que verifican que una empresa no puede ver los datos de otra. La cobertura de líneas de la capa de servicio, medida con JaCoCo, está entre 93,7 % y 100 %, por encima del 70 % exigido por RNF08; la excepción es la cobertura de ramas de `MaterialServiceImpl`, de solo 25 %. La revisión de código registró 7 hallazgos (3 críticos y 4 altos), todos corregidos. No se realizaron pruebas de carga ni validación con usuarios finales, por lo que RNF01 y RNF06 quedan pendientes para el piloto.

### IV-B. Inversión inicial

La inversión inicial asciende a \$34.343.960 y la financia el fundador con recursos propios (Tabla IV). El capital de trabajo cubre 90 días de costos y gastos del primer año.

**Tabla IV. Inversión inicial (apertura 2026)**

| Concepto | Valor (COP) |
|---|---:|
| Inversión fija (equipos y mobiliario) | 7.520.800 |
| Inversión diferida (constitución, marca, asesoría, SG-SST) | 4.590.000 |
| Imprevistos (5 % de fija y diferida) | 605.540 |
| Capital de trabajo (90 días) | 21.627.620 |
| **Total** | **34.343.960** |

### IV-C. Estados financieros

La Tabla V presenta el estado de resultados proyectado a precios constantes de 2026. En 2027 la utilidad es baja porque solo se atienden en promedio 7,5 clientes; en 2028 los ingresos se duplican al llegar a la capacidad máxima, y en 2029 el crecimiento proviene solo de las suscripciones, porque ya no hay altas nuevas. El costo del servicio es casi fijo, pues su mayor componente es la parte operativa del salario del fundador (\$43,9 millones al año), lo que explica el fuerte apalancamiento operativo (Fig. 13).

**Tabla V. Estado de resultados proyectado 2027–2029 (COP)**

| Concepto | 2027 | 2028 | 2029 |
|---|---:|---:|---:|
| Ingresos operacionales | 99.600.000 | 224.350.000 | 263.250.000 |
| (–) Costo del servicio | 50.522.292 | 50.617.292 | 49.527.292 |
| Utilidad bruta | 49.077.708 | 173.732.708 | 213.722.708 |
| (–) Gastos admón. y ventas | 37.189.722 | 44.632.307 | 46.953.081 |
| EBITDA | 11.887.986 | 129.100.401 | 166.769.627 |
| (–) Depreciación y amortización | 2.278.170 | 2.278.170 | 2.278.170 |
| (+) Ingresos no operacionales | 666.995 | 960.192 | 4.458.060 |
| Utilidad antes de impuestos | 10.276.811 | 127.782.423 | 168.949.517 |
| (–) Impuesto de renta (35 %) | 3.596.884 | 44.723.848 | 59.132.331 |
| **Utilidad neta** | **6.679.927** | **83.058.575** | **109.817.186** |

| Balance general (cierre) | 2027 | 2028 | 2029 |
|---|---:|---:|---:|
| Efectivo | 32.006.401 | 148.601.986 | 271.935.408 |
| Cuentas por cobrar | 8.300.000 | 18.695.833 | 21.937.500 |
| PP&E e intangibles netos | 9.832.630 | 7.554.460 | 5.276.290 |
| **Total activos** | **50.139.031** | **174.852.279** | **299.149.198** |
| Pasivos corrientes | 9.115.144 | 50.769.817 | 65.249.550 |
| Pasivos no corrientes | 0 | 0 | 0 |
| Capital | 34.343.960 | 34.343.960 | 34.343.960 |
| Utilidades acumuladas | 6.679.927 | 89.738.502 | 199.555.689 |
| **Total patrimonio** | **41.023.887** | **124.082.462** | **233.899.648** |
| **Pasivo + patrimonio** | **50.139.031** | **174.852.279** | **299.149.198** |

![Gráfico de barras de ingresos, EBITDA y utilidad neta en millones de COP para 2027, 2028 y 2029](images/divulgacion/articulo-fig13-resultados.png)

*Fig. 13. Ingresos, EBITDA y utilidad neta proyectados, 2027–2029.*

El punto de equilibrio con la estructura de costos de 2027 se obtiene dividiendo los costos fijos ($CF$ = \$81.453.048, que excluyen mercadeo, ICA, transporte y material de capacitación) entre la contribución anual por cliente:

$$
N_{eq} = \frac{CF}{12\,\bar{T}\,(1-0{,}0597) - 64.000} \approx 8{,}3 \text{ clientes}, \tag{5}
$$

donde 0,0597 corresponde a mercadeo (5 %) e ICA (0,966 %) sobre los ingresos y \$64.000 a dos visitas de soporte por cliente al año. Por tanto, se requieren 9 clientes activos en promedio, cifra que se supera desde 2028.

### IV-D. Evaluación financiera

La Tabla VI presenta los indicadores de liquidez, endeudamiento y rentabilidad calculados con los estados financieros. La razón corriente es igual a la prueba ácida porque el servicio no maneja inventarios. El endeudamiento corresponde solo a pasivos corrientes (impuesto de renta, cesantías y proveedores), ya que no se toma crédito bancario.

**Tabla VI. Indicadores financieros**

| Indicador | 2027 | 2028 | 2029 |
|---|---:|---:|---:|
| *Liquidez* | | | |
| Razón corriente (AC/PC) | 4,42 | 3,30 | 4,50 |
| Capital de trabajo neto (M\$) | 31,2 | 116,5 | 228,6 |
| *Endeudamiento* | | | |
| Endeudamiento (PT/AT) | 18,2 % | 29,0 % | 21,8 % |
| Apalancamiento (PT/Patrimonio) | 22,2 % | 40,9 % | 27,9 % |
| *Rentabilidad* | | | |
| Margen bruto | 49,3 % | 77,4 % | 81,2 % |
| Margen EBITDA | 11,9 % | 57,5 % | 63,4 % |
| Margen neto | 6,7 % | 37,0 % | 41,7 % |
| ROA (UN/AT) | 13,3 % | 47,5 % | 36,7 % |
| ROE (UN/Patrimonio) | 16,3 % | 66,9 % | 47,0 % |

Para evaluar el proyecto se tomó el flujo de caja libre de cada año (flujo de operación más flujo de inversión): \$9.773.242, \$116.595.585 y \$123.333.422, frente a la inversión inicial de \$34.343.960, sin valor de rescate al final del horizonte. Con una tasa de descuento de referencia de 17 % E.A., igual a la tasa de crédito supuesta en el modelo, se obtiene

$$
VPN = -I_0 + \sum_{t=1}^{3}\frac{FCL_t}{(1+i)^t} = \$136.189.651, \tag{6}
$$

una TIR de 136,4 %, una relación beneficio/costo de 4,97 y un periodo de recuperación de 1,2 años. El proyecto no requiere aportes adicionales después de la inversión inicial, porque la caja nunca cae por debajo del mínimo de un mes de costos y gastos.

## V. Conclusiones

RecyOps responde a una necesidad concreta del sector del reciclaje: dar trazabilidad y control al registro, pesaje y liquidación del material en las bodegas de Kennedy, eslabón de la economía circular que hoy opera de forma manual y que contribuye a los ODS 12 y 11.

El prototipo demuestra la viabilidad técnica: 13 de 14 requisitos funcionales implementados, 373 pruebas automatizadas aprobadas y aislamiento de datos entre empresas verificado. Sin embargo, el sistema está listo para un piloto, no para producción, porque faltan la facturación electrónica, el despliegue, las pruebas de carga y la validación con usuarios.

El tamaño del proyecto lo limita el recurso humano y no la tecnología: una sola persona atiende como máximo 25 clientes, por lo que desde 2028 queda demanda sin atender. Con esa restricción, el proyecto es financieramente viable en un horizonte de tres años: requiere una inversión de \$34,3 millones, supera el punto de equilibrio de 9 clientes en el segundo año, mantiene una liquidez holgada y un endeudamiento bajo, y genera un VPN positivo de \$136,2 millones y una TIR de 136,4 %. El principal riesgo es la concentración de toda la operación en una persona; contratar soporte adicional permitiría atender la demanda excedente.

## VI. Referencias

- Alcaldía Mayor de Bogotá. (2026, 19 de febrero). *En Kennedy se han recuperado más de 22 mil metros cuadrados de espacio público afectados por residuos*. <https://bogota.gov.co/en/node/287936>
- Grupo AMCS. (2025). *7 formas en que la tecnología potencia la gestión de residuos y las empresas de reciclaje*. <https://www.amcsgroup.com/es/recursos/blogs/7-formas-en-que-la-tecnologia-potencia-la-gestion-de-residuos-y-las-empresas-de-reciclaje/>
- Banco Interamericano de Desarrollo [BID]. (2025). *Transformación digital de la gestión de residuos sólidos*. BID Publications.
- Capterra. (2025). *Nexus: opiniones, precios y características*. Capterra Colombia.
- Departamento Administrativo Nacional de Estadística [DANE]. (2025). *Cuenta ambiental y económica de flujos de materiales de residuos sólidos (CAEFM-RS) 2022–2023 provisional* [Boletín técnico]. <https://www.dane.gov.co/index.php/estadisticas-por-tema/ambientales/cuenta-satelite-ambiental-csa>
- Factus S.A.S. (2025). *Factus API: documentación oficial*. <https://developers.factus.com.co/>
- Fieldmotion. (2025). *Fieldmotion: job management software for field workers*. <https://fieldmotion.com/>
- Institute of Electrical and Electronics Engineers [IEEE]. (1998). *IEEE recommended practice for software requirements specifications* (IEEE Std 830-1998). <https://doi.org/10.1109/IEEESTD.1998.88286>
- ISO/IEC. (2011). *Systems and software engineering: Systems and software quality requirements and evaluation (SQuaRE): System and software quality models* (ISO/IEC 25010:2011). International Organization for Standardization.
- Naciones Unidas. (2015). *Transformar nuestro mundo: la Agenda 2030 para el Desarrollo Sostenible* (A/RES/70/1). Asamblea General de las Naciones Unidas.
- Recon Colombia. (2022). *Recypuntos, el ecosistema digital de economía circular que se fortalece para reducir el plástico*.
- Render. (2026). *Pricing*. Recuperado en octubre de 2026, de <https://render.com/pricing>
- Supabase. (2026). *Pricing*. Recuperado en octubre de 2026, de <https://supabase.com/pricing>
- Vercel. (2026). *Pricing*. Recuperado en octubre de 2026, de <https://vercel.com/pricing>

## VII. Anexos

Se adjuntan como archivos complementarios con permiso de visualización:

- `Estados_financieros_RecyOps_1persona.xlsx`: supuestos, presupuestos, estado de resultados, balance general y flujo de caja 2027–2029.
- `Definicion_requerimientos_RecyOps.xlsx`: requerimientos de equipos, nube, servicios, capacidad y personal.
- Anexo I: especificación de requisitos de software (IEEE 830).
- Anexo II: diseño del sistema (diagramas UML de contexto, componentes, clases, actividad y secuencia).

> Nota: estos anexos no forman parte de esta página. Los dos archivos `.xlsx` citados no se encontraron con esos nombres en el material fuente, por lo que no se enlazan.
