# Tamaño del proyecto

El tamaño de un proyecto es su capacidad de producción durante un período de referencia (Baca Urbina, 2013). En RecyOps, la unidad principal de capacidad es la **empresa cliente atendida** (*tenant*), porque cada cliente consume recursos de infraestructura (cómputo, conexiones a la base de datos, almacenamiento) y, sobre todo, horas de implementación y soporte. Como unidades complementarias se usan los **usuarios**, los **usuarios concurrentes en hora pico**, los **ingresos de material registrados** (la transacción central del sistema) y los **tickets de soporte** por mes.

## Tipos de capacidad

- **Capacidad de diseño:** máximo que puede atender la arquitectura sin rediseñarla. RecyOps comparte un único proyecto de base de datos e identidad con un esquema por empresa (RNF09), una API sin estado que escala horizontalmente (RNF02) y migraciones Flyway que se ejecutan una vez por esquema (Equipo SICOFAR-K, 2026a). Con el cómputo más grande previsto para la base de datos (configuración C) y tres instancias de la API, la capacidad de diseño se fija en **200 empresas cliente y 1.500 usuarios**. Superarla obliga a cambios de arquitectura: separar la base de datos en varios proyectos o fragmentar los esquemas.
- **Capacidad instalada:** la que permiten los recursos efectivamente contratados cada año; es el mínimo entre la capacidad de la infraestructura contratada y la capacidad del personal de soporte e implementación.
- **Capacidad utilizada:** clientes efectivamente atendidos frente a la capacidad instalada.

## Factores que determinan el tamaño

### La demanda

El documento del proyecto establece la magnitud del problema: en 2023 Colombia generó 32,53 millones de toneladas de residuos sólidos y productos residuales, solo el 10,51 % se recicló o volvió a utilizarse y el 36,1 % terminó en vertederos (Departamento Administrativo Nacional de Estadística [DANE], 2025); además, entre el 8 % y el 15 % de los ingresos de una bodega típica se pierden por errores de cálculo y material no contabilizado. Esos datos justifican la necesidad, pero no cuantifican a los clientes. Para ello se usan tres elementos:

1. **Mercado potencial en Kennedy.** No existe un censo público de bodegas por localidad. Como aproximación se toma el número de bodegas de reciclaje intervenidas por la Alcaldía Local de Kennedy entre 2025 y febrero de 2026: 564 (Alcaldía Mayor de Bogotá, 2026). *Supuesto:* esa cifra aproxima el número de establecimientos de reciclaje de la localidad en 2026; puede incluir establecimientos visitados más de una vez o informales, por lo que debe validarse con la UAESP en el estudio de mercado.

2. **Mercado disponible.** *Supuesto:* el 40 % del mercado potencial está formalizado, tiene al menos un computador o teléfono inteligente con internet y puede pagar una suscripción. El resto es informal o carece de conectividad.

3. **Tasa de crecimiento del mercado.** Se deriva de la serie del DANE incluida en el planteamiento del problema, como la tasa de crecimiento anual compuesta (TCAC) de la tasa de reciclaje y nueva utilización entre 2012 y 2023:

   $$
   g = \left(\frac{10{,}51}{4{,}62}\right)^{1/11} - 1 = 7{,}76\,\% \tag{1}
   $$

   La tasa de aprovechamiento total creció más despacio (1,76 % anual en el mismo período). *Supuesto:* el número de establecimientos que demandan herramientas de gestión crece al ritmo de la actividad de reciclaje, es decir, al 7,76 % anual. Es un supuesto optimista frente al crecimiento de la tasa de aprovechamiento; el estudio de mercado debe contrastarlo.

Sobre ese mercado se define la meta de clientes: una penetración gradual en Kennedy y, desde 2028, una expansión a otras localidades (Bosa, Fontibón, Ciudad Bolívar y Puente Aranda) que la arquitectura multiempresa permite sin cambios de código. La Tabla 8 presenta la proyección.

**Tabla 8.** *Proyección de la demanda de RecyOps (2027–2031)*

| **Año** | **Mercado potencial Kennedy** | **Mercado disponible** | **Clientes Kennedy** | **Part. del mercado disp.** | **Clientes otras localidades** | **Clientes totales (fin de año)** | **Altas del año** | **Usuarios** | **Ingresos de material registrados/año** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2027 | 608 | 243 | 15 | 6,2 % | 0 | **15** | 15 | 112 | 131.040 |
| 2028 | 655 | 262 | 30 | 11,5 % | 5 | **35** | 20 | 262 | 436.800 |
| 2029 | 706 | 282 | 45 | 15,9 % | 20 | **65** | 30 | 488 | 873.600 |
| 2030 | 760 | 304 | 55 | 18,1 % | 45 | **100** | 35 | 750 | 1.441.440 |
| 2031 | 819 | 328 | 62 | 18,9 % | 78 | **140** | 40 | 1.050 | 2.096.640 |

*Nota.* Mercado potencial = 564 establecimientos (año base 2026) $\times (1+g)^t$, con *g* = 7,76 %. Mercado disponible = 40 % del potencial (Supuesto). Clientes = empresas suscritas (*tenants*). Usuarios = clientes × 7,5 (Supuesto). Ingresos de material registrados = clientes promedio del año × 56 ingresos/día × 26 días × 12 (Supuesto). Elaboración propia.

La participación en el mercado disponible de Kennedy pasa de 6,2 % en 2027 a 18,9 % en 2031. *Supuesto:* las metas de clientes (15 en 2027 y 140 en 2031) son las del equipo y deben confirmarse con la encuesta del estudio de mercado.

### La tecnología y los insumos

La tecnología no restringe el tamaño: los servicios en la nube se contratan por escalones y se amplían en minutos, y el sistema ya fue diseñado para escalar (API sin estado, paginación acotada a 100 elementos, límites de 120 peticiones por minuto por IP). Lo que sí impone escalones es el plan de la base de datos gestionada, cuyo cómputo se compra por tamaños (Micro, Small, Medium, Large) (Supabase, 2026). Los insumos (cómputo, licencias, internet) tienen disponibilidad inmediata y múltiples proveedores, de modo que tampoco limitan el tamaño.

### La mano de obra

El recurso que realmente limita el tamaño es el tiempo del personal de implementación y soporte. La capacidad de un especialista de tiempo completo (FTE) se calcula así:

- Horas por mes: 42 h/semana (jornada vigente desde el 15 de julio de 2026 según la Ley 2101 de 2021; Congreso de la República de Colombia, 2021) × 52 / 12 = 182,0 h.
- Horas productivas: 70 % (Supuesto: se descuentan reuniones, capacitación interna y ausencias) = 127,4 h.
- Carga de soporte por cliente: 2,5 tickets/mes × 45 min (Supuesto) = 1,875 h/mes.
- Carga de implementación: 12 altas por FTE al año (Supuesto) × 15,1 h por alta (cursograma, [Tabla 17](Estudio-Tecnico-Ingenieria.md)) / 12 = 15,1 h/mes.

$$
\text{Clientes por FTE} = \frac{127{,}4 - 15{,}1}{1{,}875} = 59{,}9 \tag{2}
$$

Con una reserva del 30 % para picos de incidentes y para el acompañamiento intensivo de los primeros meses de cada cliente, se adopta una capacidad de **40 clientes por especialista**.

### El financiamiento y la organización

El proyecto se financia con aportes de los socios y, eventualmente, con líneas de emprendimiento para empresas de base tecnológica. Un tamaño inicial pequeño reduce la inversión y el capital de trabajo, y permite crecer por escalones financiados con los ingresos de las suscripciones. La organización también condiciona el tamaño: con un equipo de cinco personas en 2027 no es posible atender más de 40 clientes con calidad.

## Capacidad por año

La Tabla 9 integra los factores anteriores. La capacidad instalada crece por escalones de infraestructura (configuraciones A, B y C de la nube) y de personal (un especialista adicional por cada 40 clientes).

**Tabla 9.** *Capacidad de diseño, instalada y utilizada por año*

| **Año** | **Cap. de diseño (clientes)** | **Cap. de la infraestructura (clientes)** | **FTE soporte e implementación** | **Cap. del personal (clientes)** | **Cap. instalada (clientes)** | **Clientes atendidos** | **Cap. utilizada** | **Usuarios** | **Usuarios concurrentes (pico)** | **Petic. por s (pico)** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2027 | 200 | 50 | 1 | 40 | **40** | 15 | 37,5 % | 112 | 45 | 4,5 |
| 2028 | 200 | 50 | 1 | 40 | **40** | 35 | 87,5 % | 262 | 105 | 10,5 |
| 2029 | 200 | 120 | 2 | 80 | **80** | 65 | 81,2 % | 488 | 195 | 19,5 |
| 2030 | 200 | 120 | 3 | 120 | **120** | 100 | 83,3 % | 750 | 300 | 30,0 |
| 2031 | 200 | 200 | 4 | 160 | **160** | 140 | 87,5 % | 1.050 | 420 | 42,0 |

*Nota.* Capacidad instalada = mínimo entre la capacidad de la infraestructura y la del personal de soporte (40 clientes por FTE, véase el cálculo en el texto). Concurrencia pico = 40 % de los usuarios y 0,1 peticiones/s por usuario activo (Supuestos). Elaboración propia.

La utilización arranca baja en 2027 (37,5 %) porque el equipo mínimo para operar ya puede atender 40 clientes; desde 2028 se mantiene entre el 80 % y el 90 %, un rango sano que deja holgura para picos sin pagar capacidad ociosa. La carga técnica es baja: en 2031 se esperan unas 42 peticiones por segundo en hora pico, muy por debajo de lo que soportan tres instancias de 4 vCPU de una API Spring Boot de operaciones transaccionales simples. El volumen anual de transacciones crece de 131.040 ingresos de material registrados en 2027 a más de dos millones en 2031 (Tabla 8).

## Optimización del tamaño

El tamaño óptimo es el que minimiza el costo unitario sin dejar demanda sin atender. La Tabla 10 compara tres capacidades iniciales para los dos primeros años.

**Tabla 10.** *Optimización del tamaño: alternativas de capacidad instalada inicial (años 1 y 2)*

| **Alternativa** | **Utilización años 1/2** | **Costo total años 1–2** | **Costo mensual por cliente** | **Observación** |
|:---|:---:|:---:|:---:|:---|
| I. Mínima: 20 clientes (0,5 FTE soporte, nube A) | 75 % / 100 % | \$892,4 M | \$2.288.193 | Se satura en el año 2 (35 clientes > 20); obliga a ampliar a mitad del año 2 |
| II. Elegida: 40 clientes (1 FTE, nube A) | 38 % / 88 % | \$939,1 M | \$2.407.893 | Cubre los años 1 y 2 (utilización hasta 88 %); ampliación en el año 3 |
| III. Sobredimensionada: 120 clientes (3 FTE, nube B) | 12 % / 29 % | \$1.138,9 M | \$2.920.260 | Utilización de 13 % y 29 %: capacidad ociosa pagada durante dos años |

*Nota.* En la alternativa I el especialista se contrata a medio tiempo hasta el año 2; en la III se contratan dos especialistas adicionales y la configuración B de la nube desde el año 1. El costo por cliente usa los clientes promedio de los años 1 y 2. Elaboración propia.

> Nota: en la fuente, la columna de utilización de la alternativa III dice 12 % para el año 1 y la observación dice 13 %. Se conservan ambos valores tal como aparecen (15/120 = 12,5 %).

La alternativa I ahorra medio salario de especialista, pero se satura en 2028, cuando la demanda (35 clientes) supera su capacidad; ampliar a mitad de año implica contratar y capacitar con urgencia, con riesgo de deteriorar el servicio justo cuando se consolida la reputación. La alternativa III paga durante dos años capacidad que no se usa. La alternativa II, elegida, cubre la demanda de 2027 y 2028 con la menor estructura viable y difiere las ampliaciones a 2029, cuando la demanda las justifica.

## Economía del tamaño

En un servicio SaaS multiempresa casi todos los costos son fijos o semifijos (personal, oficina, licencias por usuario interno), y el costo variable por cliente adicional es pequeño (una fracción de la nube, transporte y material de capacitación). Por eso el costo por cliente cae rápidamente a medida que crece la base de clientes: es la economía de escala típica del software, en la que el mismo código y la misma infraestructura compartida atienden a más clientes (Sapag Chain y col., 2014).

**Tabla 11.** *Economía del tamaño: costo de operación por cliente atendido*

| **Año** | **Clientes promedio** | **Costos fijos anuales** | **Costos variables anuales** | **Costo total anual** | **Costo mensual por cliente promedio** | **Costo mensual por cliente (fin de año)** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 2027 | 7,5 | \$428,4 M | \$11,4 M | \$439,9 M | \$4.887.504 | \$2.443.752 |
| 2028 | 25,0 | \$485,9 M | \$13,3 M | \$499,2 M | \$1.664.010 | \$1.188.578 |
| 2029 | 50,0 | \$773,1 M | \$23,1 M | \$796,2 M | \$1.327.035 | \$1.020.796 |
| 2030 | 82,5 | \$867,0 M | \$26,1 M | \$893,1 M | \$902.096 | \$744.229 |
| 2031 | 120,0 | \$989,2 M | \$37,2 M | \$1.026,4 M | \$712.746 | \$610.925 |

*Nota.* M = millones de pesos. Fijos: personal, oficina (70 m² en años 1–2; 110 m² desde el año 3), sucursal en coworking (años 3–5), mantenimiento e insumos fijos. Variables: nube, transporte a clientes y material de capacitación. Precios constantes de 2026; no incluye depreciación ni costos comerciales de mercadeo. Elaboración propia.

![Gráfica de líneas: costo mensual de operación por cliente, 2027 a 2031, sobre clientes promedio y sobre clientes al cierre del año](images/estudios/estudio-economia-tamano.png)

**Figura 1.** *Economía del tamaño: costo mensual de operación por cliente.* *Nota.* Datos de la Tabla 11. Elaboración propia.

El costo mensual por cliente al cierre del año baja de \$2.443.752 en 2027 a \$610.925 en 2031. Este resultado es un insumo clave para el estudio financiero: la tarifa promedio ponderada de los planes, más los ingresos por implementación, debe superar ese costo para que el proyecto sea rentable, y el punto de equilibrio depende más del número de clientes que de cualquier otra variable técnica.

## Definición de requerimientos para el tamaño elegido

La Tabla 12, en el formato del curso, resume para cada etapa del proceso los equipos, su capacidad, cantidad, proveedor, precio, disponibilidad y mano de obra del año 1. El detalle de cada equipo está en la [Tabla 21](Estudio-Tecnico-Ingenieria.md) y el de los insumos en la [Tabla 27](Estudio-Tecnico-Ingenieria.md).

**Tabla 12.** *Definición de requerimientos – Determinación del tamaño del proyecto (año 1)*

| **Etapa del proceso** | **Equipo/ herramientas/ mobiliario** | **Capacidad (unidad de medida)** | **Cantidad** | **Proveedor** | **Precio (con IVA)** | **Disponibilidad de entrega** | **Mano de obra (operarios)** | **Costo mensual** | **Costo total** |
|:---|:---|:---|:---:|:---|:---|:---|:---:|---:|---:|
| Comercialización y demostración | Portátil administrativo + tableta de demostración | 1 demo/visita; 38 demos/año | 1 + 2 | Alkosto, Falabella | \$2.796.500 + \$1.011.500 | 1–3 días | 1 | \$80.325 | \$4.819.500 |
| Implementación (*onboarding*) | Portátil de soporte, diadema | 40 clientes/FTE; 15,1 h por alta | 1 + 2 | Alkosto, Ktronix | \$2.796.500 + \$226.100 | 1–3 días | 1 | \$54.145 | \$3.248.700 |
| Capacitación | Sala con televisor de 55 pulgadas, mesa y 8 sillas | 8 personas/sesión | 1 sala | Alkosto, fabricantes de mobiliario | \$2.082.500 + \$1.368.500 + \$249.900 | 5–10 días | 1 | \$45.418 | \$5.450.200 |
| Desarrollo de software | Portátil de desarrollo, monitor, kit ergonómico | 1 desarrollador/puesto | 2 puestos | Ktronix, Lenovo Store | \$4.998.000 + \$666.400 + \$190.400 | 3–8 días | 2 | \$195.160 | \$11.709.600 |
| Control de calidad (QA) | Báscula de plataforma para pruebas de integración (QA a cargo de los desarrolladores en 2027) | 300 kg; 373+ pruebas automatizadas por ciclo | 1 | Proveedores de pesaje | \$1.368.500 | 3–8 días | 0 | \$11.404 | \$1.368.500 |
| Operación y alojamiento | Infraestructura en la nube (configuración A) | 50 clientes; 375 usuarios | 1 conjunto | DigitalOcean, Supabase | US\$179,21 al mes | Inmediata | 0,2 | \$716.856 | – |
| Respaldo local y red | NAS, enrutador, conmutador, AP, gabinete, UPS 2 kVA | 8 TB brutos; 16 puertos; 2 kVA | 1 conjunto | Mayoristas TI (Bogotá) | \$3.213.000 + \$928.200 + \$737.800 + \$571.200 + \$666.400 + \$2.915.500 | 5–10 días | 0,1 | \$126.239 | \$9.032.100 |
| Puestos de trabajo | Puesto 1,20 m, silla ergonómica | 1 persona/puesto | 6 + 7 | Fabricantes de mobiliario | \$618.800 + \$821.100 | 8–15 días | 0 | \$78.838 | \$9.460.500 |
| **Total** |  |  |  |  |  |  |  | **\$1.308.385** | **\$45.089.100** |

*Nota.* Costo total = inversión de adquisición con IVA (sin instalación). Costo mensual = depreciación mensual de los equipos (costo total / vida útil en meses) o, para la nube, la tarifa mensual con IVA. Mano de obra en personas equivalentes de tiempo completo asignadas a la etapa. Precios: Supuestos de la [Tabla 21](Estudio-Tecnico-Ingenieria.md). Elaboración propia.

## Planes de ampliación y ensanche

Para cubrir la demanda proyectada se prevén las tres formas de crecimiento del curso:

- **Ampliación de las instalaciones.** En 2029 la plantilla pasa de 6 a 10 personas y la oficina de 70 m² queda pequeña (seis puestos en el área abierta). Se prevé trasladarse a una oficina de unos 110 m² en el mismo sector, con cuatro puestos nuevos, y escalar la nube de la configuración A a la B. En 2031 la nube pasa a la configuración C.
- **Establecimiento de sucursales.** Desde 2029, la expansión a Bosa, Ciudad Bolívar y Fontibón se apoya en un punto de atención en coworking en Bosa (dos puestos, tres desde 2031), que acorta los desplazamientos de implementación y soporte a las nuevas localidades sin comprometer un arriendo de largo plazo.
- **Fusión y alianzas.** En 2030 se integra la facturación electrónica mediante una alianza con un proveedor tecnológico habilitado por la DIAN, como el que ya se consideró en el diseño del sistema (Factus S.A.S., 2025); es el requerimiento que más piden las bodegas y que hoy está fuera de alcance. En 2031 se evalúa una alianza o fusión con una empresa de software local o con una asociación gremial de recicladores para acelerar la llegada a otras ciudades.

La Tabla 13 establece las inversiones necesarias para cubrir la demanda, en respuesta al taller del curso.

**Tabla 13.** *Planes de ampliación y ensanche: inversiones para cubrir la demanda proyectada*

| **Año** | **Tipo** | **Descripción** | **Inversión** |
|:---:|:---|:---|---:|
| 2028 | Ampliación de capacidad | Puesto del analista de calidad (QA) con portátil de desarrollo | \$7.294.700 |
| 2029 | Ampliación de instalaciones | Traslado a oficina de 110 m² en Kennedy Central: adecuaciones (6 puntos de red, eléctrico, divisiones) | \$5.760.000 |
| 2029 | Ampliación de instalaciones | Cuatro puestos nuevos (desarrollador *full-stack* n.º 2, DevOps, especialista n.º 2, auxiliar administrativo) | \$24.775.800 |
| 2029 | Ampliación de capacidad | Escalamiento de la nube de A a B (incremento anual con IVA) | \$6.545.952 |
| 2029 | Establecimiento de sucursal | Punto de atención en coworking en Bosa (2 puestos): 2 monitores, tableta de demostración y material de exhibición | \$2.944.300 |
| 2030 | Ampliación de capacidad | Puestos para el especialista n.º 3 y el ejecutivo comercial n.º 2 | \$10.186.400 |
| 2030 | Alianza estratégica | Integración con proveedor tecnológico de facturación electrónica habilitado por la DIAN (p. ej., Factus): 480 h de desarrollo y certificación | \$13.792.630 |
| 2031 | Ampliación de capacidad | Escalamiento de la nube de B a C (incremento anual con IVA) | \$7.802.592 |
| 2031 | Establecimiento de sucursal | Puestos del desarrollador *full-stack* n.º 3 y del especialista n.º 4 (este último en la sucursal, que pasa a 3 puestos) | \$12.387.900 |
| 2031 | Alianza / fusión | Due diligence técnico y legal para alianza o fusión con una empresa de software local o una asociación gremial de recicladores | \$6.000.000 |
| **Total de inversiones de ampliación (2028–2031)** |  |  | **\$97.490.274** |

*Nota.* Un puesto completo incluye portátil, monitor, kit ergonómico, escritorio y silla con IVA. Las horas de la alianza de facturación electrónica se valoran al costo por hora del desarrollador *full-stack*. Los incrementos de nube son gastos de operación, se incluyen para mostrar el esfuerzo total de ampliación. Precios constantes de 2026 (Supuesto). Elaboración propia.

El total de las inversiones de ampliación entre 2028 y 2031 es de \$97.490.274 a precios constantes de 2026; el estudio financiero debe incorporarlas en el año en que ocurren.

---

Anterior: [Estudio-Tecnico-Localizacion](Estudio-Tecnico-Localizacion.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Ingenieria](Estudio-Tecnico-Ingenieria.md) · [Referencias](Estudio-Tecnico-Referencias.md)
