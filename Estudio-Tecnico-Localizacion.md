# Localización del proyecto

La localización óptima es la que contribuye en mayor medida a que el proyecto logre la mayor rentabilidad sobre el capital o el menor costo unitario (Baca Urbina, 2013). Para un servicio en la nube podría pensarse que la ubicación es irrelevante, porque la plataforma se aloja en centros de datos externos y los usuarios acceden desde cualquier lugar. Sin embargo, la oficina de RecyOps sí importa, por tres razones propias de este mercado:

1. **La implementación es presencial.** El cursograma de la [Tabla 17](Estudio-Tecnico-Ingenieria.md) muestra que cada cliente nuevo requiere al menos dos visitas a su bodega (demostración y capacitación) y un acompañamiento de marcha blanca. Los usuarios operativos tienen baja alfabetización digital (RNF01 de la especificación), por lo que la capacitación remota no basta.
2. **El soporte también lo es, en parte.** Cuando falla la conectividad de una bodega, cambia el personal o se configura una bodega nueva, el especialista debe desplazarse. Cada viaje cuesta dinero y horas productivas.
3. **La confianza se construye con cercanía.** El problema que resuelve RecyOps es de confianza entre recicladores, bodegas y proveedores; una oficina visible y cercana a las bodegas refuerza la credibilidad del servicio.

Por eso, la localización se decide con los mismos métodos del curso, ponderando los factores que afectan a una empresa de servicios de software con clientes concentrados geográficamente.

## Factores que influyen en la localización

Los factores que condicionan la ubicación de RecyOps se agrupan así (Sapag Chain y col., 2014):

- **Mercado:** cercanía a las bodegas y Estaciones de Clasificación y Aprovechamiento (ECA) de Kennedy, que son los clientes objetivo, y acceso a las localidades vecinas para la expansión (Bosa, Fontibón, Puente Aranda, Ciudad Bolívar).
- **Mano de obra:** disponibilidad de desarrolladores Java/React, personal de soporte y comerciales; Bogotá concentra la mayor oferta de talento TI del país.
- **Infraestructura y servicios:** fibra óptica empresarial con al menos dos operadores, suministro eléctrico estable, transporte público troncal (TransMilenio) y servicios de apoyo.
- **Costos:** canon de arrendamiento, administración, transporte a clientes e impuestos locales (en Bogotá, industria y comercio).
- **Normatividad:** uso de suelo compatible con oficinas según el Plan de Ordenamiento Territorial (Alcaldía Mayor de Bogotá, 2021).
- **Seguridad y entorno:** seguridad del sector para el personal y los equipos, e imagen ante los clientes.

Las materias primas, que en un proyecto industrial pesan mucho en la localización, aquí no la condicionan: la infraestructura en la nube se contrata en línea y se aloja en centros de datos fuera del país, y su costo no varía con la ubicación de la oficina.

## Etapas del análisis de localización

El análisis se hace en dos etapas sucesivas: la **macrolocalización**, que elige la región o ciudad, y la **microlocalización**, que elige el sector y el inmueble dentro de esa ciudad (Baca Urbina, 2013). El procedimiento seguido fue:

1. Identificar los factores relevantes y asignarles un peso según su importancia para el servicio (los pesos suman 1,00).
2. Preseleccionar alternativas viables (tres para la macro y cuatro para la micro).
3. Calificar cada alternativa en cada factor en una escala de 0 a 10, con base en datos de la localidad, avisos de arriendo y visitas de reconocimiento del equipo.
4. Multiplicar calificación por peso, sumar las ponderaciones y elegir la alternativa de mayor puntaje.
5. Contrastar el resultado con una comparación de costos mensuales de ocupación y verificar el uso de suelo.

## Macrolocalización

### Macroanálisis: Bogotá D. C.

Bogotá es la alternativa natural porque allí está el mercado objetivo. La localidad de Kennedy tenía 1.019.748 habitantes en 2023 según las proyecciones del DANE recogidas por la Secretaría Distrital de Cultura, Recreación y Deporte (2024), lo que la convierte en una de las localidades más pobladas de la ciudad, y concentra una alta actividad de reciclaje: solo entre 2025 y febrero de 2026 la Alcaldía Local intervino 564 bodegas de reciclaje en su territorio (Alcaldía Mayor de Bogotá, 2026). A escala nacional, la tasa de reciclaje y nueva utilización pasó del 4,62 % en 2012 al 10,51 % en 2023 (Departamento Administrativo Nacional de Estadística [DANE], 2025), lo que indica un sector en crecimiento que necesita herramientas de gestión.

Frente a Bogotá se evaluaron dos municipios de la Sabana con menores costos de arriendo y cercanía relativa a Kennedy: Soacha, al sur, y el eje Mosquera–Funza, al occidente. La Tabla 4 aplica el método cualitativo por puntos.

**Tabla 4.** *Macrolocalización: método cualitativo por puntos*

| **Factor relevante** | **Peso** | Bogotá D. C. — Calif. | Bogotá D. C. — Pond. | Soacha — Calif. | Soacha — Pond. | Mosquera–Funza — Calif. | Mosquera–Funza — Pond. |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Cercanía a los clientes objetivo (bodegas de Kennedy) | 0,30 | 10 | 3,00 | 6 | 1,80 | 5 | 1,50 |
| Disponibilidad de talento TI (desarrolladores, soporte) | 0,20 | 10 | 2,00 | 5 | 1,00 | 6 | 1,20 |
| Conectividad (fibra óptica empresarial, redundancia) | 0,15 | 10 | 1,50 | 7 | 1,05 | 7 | 1,05 |
| Costo de arriendo de oficinas | 0,10 | 6 | 0,60 | 9 | 0,90 | 8 | 0,80 |
| Acceso a clientes de expansión (otras localidades) | 0,10 | 10 | 1,00 | 5 | 0,50 | 5 | 0,50 |
| Servicios de apoyo (bancos, notarías, Cámara de Comercio) | 0,10 | 10 | 1,00 | 6 | 0,60 | 6 | 0,60 |
| Incentivos y trámites (ventanilla única, programas TI) | 0,05 | 8 | 0,40 | 6 | 0,30 | 6 | 0,30 |
| **Total** | **1,00** |  | **9,50** |  | **6,15** |  | **5,95** |

*Nota.* Calificación de 0 a 10 (10 = condición más favorable). Ponderación = peso × calificación. Pesos y calificaciones asignados por el equipo del proyecto (Supuesto) a partir de los criterios explicados en el texto. Elaboración propia.

Bogotá obtiene 9,50 puntos, frente a 6,15 de Soacha y 5,95 de Mosquera–Funza. Las alternativas de la Sabana solo ganan en costo de arriendo, que pesa el 10 %, y pierden en los factores que más importan para un servicio de software con implementación presencial: cercanía a los clientes, talento TI y conectividad. Se elige **Bogotá D. C.** como macrolocalización.

## Microlocalización

### Microanálisis: localidad de Kennedy

Dentro de Bogotá, la oficina debe estar en Kennedy, donde se delimitó el proyecto y donde están las primeras empresas cliente. La localidad se organiza en doce Unidades de Planeamiento Zonal (UPZ): Américas, Carvajal, Castilla, Kennedy Central, Timiza, Tintal Norte, Calandaima, Corabastos, Gran Britalia, Patio Bonito, Las Margaritas y Bavaria. Los operativos de la Alcaldía sobre bodegas de reciclaje se concentran en el occidente y el sur de la localidad (Patio Bonito, Corabastos, Gran Britalia, Bavaria y Américas) (Alcaldía Mayor de Bogotá, 2026), mientras que la oferta de oficinas, bancos y transporte troncal se concentra en el eje de la avenida Primero de Mayo, la avenida de Las Américas y el sector de Plaza de las Américas.

Se preseleccionaron cuatro alternativas:

- **A. Kennedy Central–Américas:** oficinas en las supermanzanas de Kennedy Central y el sector Américas–Mandalay; acceso por la avenida Primero de Mayo, la avenida de Las Américas y el Portal de Las Américas; a una distancia promedio de 4 a 5 km de las zonas con bodegas.
- **B. Castilla:** sector residencial y comercial del norte de la localidad, cerca de la avenida Boyacá; buena seguridad, pero más lejos de las bodegas del sur y el occidente.
- **C. Patio Bonito:** la zona con mayor concentración de bodegas y la de menor canon, pero con poca oferta de inmuebles de oficina, menor seguridad y conectividad empresarial limitada.
- **D. Coworking en el sector Américas:** puestos de trabajo con servicios incluidos; flexible y con buena imagen, pero con el mayor costo por puesto y poca posibilidad de adecuar un cuarto técnico.

### Método cualitativo por puntos

La Tabla 5 justifica los pesos y la Tabla 6 aplica el método.

**Tabla 5.** *Justificación de los pesos de los factores de microlocalización*

| **Factor** | **Peso** | **Justificación** |
|:---|:---:|:---|
| Cercanía a los clientes | 0,20 | Cada alta exige dos visitas y cada cliente una o dos visitas de soporte al semestre; la distancia define tiempo improductivo y costo de transporte. |
| Costo de arriendo y administración | 0,15 | Es el principal costo fijo distinto de la nómina. |
| Conectividad | 0,15 | El equipo trabaja contra repositorios, la nube y videollamadas; una caída de internet detiene la producción. Se exigen dos operadores. |
| Seguridad del sector | 0,12 | Protege al personal, los equipos portátiles y la imagen ante clientes que visitan la oficina. |
| Accesibilidad y transporte | 0,12 | Facilita el desplazamiento del personal y de los clientes a capacitaciones. |
| Oferta de inmuebles con uso de suelo compatible | 0,10 | Se necesita un inmueble de unos 70 m² con uso de oficinas permitido por el POT (Alcaldía Mayor de Bogotá, 2021). |
| Calidad del suministro eléctrico | 0,06 | Mitigable con la UPS, por eso pesa poco. |
| Servicios de apoyo | 0,05 | Bancos, restaurantes y papelerías cercanos. |
| Imagen corporativa | 0,05 | Influye en la confianza del cliente, pero no es determinante. |
| **Total** | **1,00** |  |

*Nota.* Pesos asignados por consenso del equipo (Supuesto). Elaboración propia.

**Tabla 6.** *Microlocalización: método cualitativo por puntos*

| **Factor relevante** | **Peso** | A — Calif. | A — Pond. | B — Calif. | B — Pond. | C — Calif. | C — Pond. | D — Calif. | D — Pond. |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Cercanía a los clientes (bodegas y ECA de Kennedy) | 0,20 | 8 | 1,60 | 7 | 1,40 | 10 | 2,00 | 7 | 1,40 |
| Costo de arriendo y administración | 0,15 | 7 | 1,05 | 7 | 1,05 | 9 | 1,35 | 5 | 0,75 |
| Conectividad (fibra óptica empresarial y redundancia) | 0,15 | 9 | 1,35 | 9 | 1,35 | 6 | 0,90 | 9 | 1,35 |
| Seguridad del sector | 0,12 | 7 | 0,84 | 8 | 0,96 | 4 | 0,48 | 8 | 0,96 |
| Accesibilidad y transporte (TransMilenio, vías arterias) | 0,12 | 9 | 1,08 | 7 | 0,84 | 6 | 0,72 | 9 | 1,08 |
| Oferta de inmuebles de oficina con uso de suelo compatible | 0,10 | 8 | 0,80 | 7 | 0,70 | 4 | 0,40 | 9 | 0,90 |
| Calidad del suministro eléctrico | 0,06 | 9 | 0,54 | 9 | 0,54 | 7 | 0,42 | 9 | 0,54 |
| Servicios de apoyo (bancos, restaurantes, papelerías) | 0,05 | 9 | 0,45 | 8 | 0,40 | 6 | 0,30 | 9 | 0,45 |
| Imagen corporativa ante clientes | 0,05 | 8 | 0,40 | 8 | 0,40 | 5 | 0,25 | 9 | 0,45 |
| **Total** | **1,00** |  | **8,11** |  | **7,64** |  | **6,82** |  | **7,88** |

*Nota.* A = Kennedy Central–Américas (UPZ 47 y 44); B = Castilla (UPZ 46); C = Patio Bonito (UPZ 82); D = puesto en coworking del sector Américas. Calificación de 0 a 10. Pesos y calificaciones: Supuesto del equipo, justificados en la Tabla 5. Elaboración propia.

La alternativa A obtiene 8,11 puntos y supera a la D (7,88), a la B (7,64) y a la C (6,82). Patio Bonito gana en cercanía y en costo, pero sus debilidades en seguridad, conectividad y oferta de oficinas la descartan. El coworking queda en segundo lugar: es una buena opción de transición o para una sucursal, pero su costo por puesto es alto y no permite instalar el cuarto técnico con la UPS y el respaldo local.

### Comparación de costos

Como verificación, la Tabla 7 compara el costo mensual de ocupación de cada alternativa, sumando canon, IVA, administración, otros costos propios del sector y el transporte a los clientes del año 1.

**Tabla 7.** *Comparación de costos mensuales de ocupación por alternativa de microlocalización*

| **Alternativa** | **Canon/m²** | **Canon (70 m²)** | **IVA 19 %** | **Admón.** | **Otros** | **Visitas** | **Total mes** |
|:---|---:|---:|---:|---:|---:|---:|---:|
| A. Kennedy Central–Américas | \$36.000 | \$2.520.000 | \$478.800 | \$350.000 | \$0 | \$120.000 | **\$3.468.800** |
| B. Castilla | \$35.000 | \$2.450.000 | \$465.500 | \$330.000 | \$0 | \$150.000 | **\$3.395.500** |
| C. Patio Bonito | \$25.000 | \$1.750.000 | \$332.500 | \$200.000 | \$260.000 | \$96.000 | **\$2.638.500** |
| D. Coworking (6 puestos) | – | \$3.720.000 | incl. | incl. | \$360.000 | \$120.000 | **\$4.200.000** |

*Nota.* Supuestos: cánones por m² dentro del rango observado en avisos de oficinas en Kennedy (aprox. \$22.000 a \$77.000/m²; Ciencuadras, 2026); arrendador responsable de IVA; en C, “Otros” = vigilancia privada adicional; en D, “Otros” = 8 horas/mes de sala de capacitación a \$45.000/h y el puesto fijo (\$620.000) incluye IVA, servicios e internet. “Visitas” = transporte a clientes del año 1 ajustado por distancia relativa a las bodegas. Elaboración propia.

Patio Bonito es la opción más barata, pero la diferencia frente a A no compensa sus desventajas cualitativas; el coworking es la más costosa (\$4.200.000 frente a \$3.468.800 de A). El análisis de costos confirma la decisión del método por puntos.

## Resultado de la localización

La oficina de RecyOps se ubicará en **Bogotá D. C., localidad de Kennedy, sector Kennedy Central–Américas**, en un inmueble de 70 m² con uso de oficinas, sobre el eje de la avenida Primero de Mayo o de la avenida de Las Américas. Antes de firmar el contrato de arrendamiento debe verificarse el uso de suelo del predio en la curaduría o en la Secretaría Distrital de Planeación. La infraestructura de producción del servicio se aloja en la nube, de modo que la localización de la oficina no limita la cobertura geográfica del servicio: la expansión a otras localidades se apoya en una sucursal en coworking (sección de tamaño).

---

Anterior: [Estudio-Tecnico-Introduccion](Estudio-Tecnico-Introduccion.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Tamano](Estudio-Tecnico-Tamano.md) · [Referencias](Estudio-Tecnico-Referencias.md)
