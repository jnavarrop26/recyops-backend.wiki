# Seguridad industrial y de la información

La seguridad industrial de una empresa de software se centra en los riesgos de un trabajo de oficina (ergonómicos, psicosociales, eléctricos y locativos) y en los de las visitas de campo a las bodegas de reciclaje. A ella se suman dos dimensiones propias del servicio: la seguridad de la información de los clientes y el manejo ambiental de los residuos electrónicos.

## Sistema de Gestión de la Seguridad y Salud en el Trabajo (SG-SST)

Todo empleador en Colombia debe implementar el SG-SST según el Decreto 1072 de 2015 (Ministerio del Trabajo, 2015), con los estándares mínimos de la Resolución 0312 de 2019 (Ministerio del Trabajo, 2019). Las empresas de diez o menos trabajadores clasificadas en riesgo I, II o III cumplen siete estándares; las de once a cincuenta trabajadores, veintiuno. RecyOps pasa de 5 empleados en 2027 a 10 en 2029 y 14 en 2031, por lo que debe planear desde el inicio la transición a los veintiún estándares. Los siete estándares iniciales son:

1. Asignación de una persona que diseñe el SG-SST (asesor externo con licencia en SST y el curso de 50 horas; la gerencia es la responsable).
2. Afiliación de todos los trabajadores al Sistema de Seguridad Social Integral (salud, pensión, ARL en riesgo I).
3. Capacitación en SST (inducción, pausas activas, manejo de emergencias, visitas seguras a bodegas).
4. Plan anual de trabajo firmado por el empleador y el responsable del SG-SST.
5. Evaluaciones médicas ocupacionales de ingreso, periódicas y de egreso, con énfasis osteomuscular y visual.
6. Identificación de peligros y evaluación y valoración de riesgos (matriz GTC 45).
7. Medidas de prevención y control frente a los peligros identificados.

## Identificación de peligros y valoración de riesgos (GTC 45)

La Tabla 37 resume la matriz de peligros elaborada con la metodología de la GTC 45 (Instituto Colombiano de Normas Técnicas y Certificación [ICONTEC], 2012). Ningún riesgo resultó en nivel I; los de nivel II requieren control específico inmediato.

**Tabla 37.** *Resumen de la matriz de identificación de peligros y valoración de riesgos (GTC 45)*

| **Actividad** | **Peligro (clasificación)** | **Efectos posibles** | **ND** | **NE** | **NP** | **NC** | **NR** | **Nivel** | **Aceptabilidad** | **Medidas de intervención** |
|:---|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|:---|
| Trabajo con computador | Biomecánico: postura sedente prolongada | Lumbalgia, fatiga | 6 | 4 | 24 (MA) | 10 | 240 | II | No aceptable o aceptable con control específico | Sillas ergonómicas, pausas activas, puestos regulables |
| Trabajo con computador | Biomecánico: movimientos repetitivos (digitación) | Síndrome del túnel carpiano | 6 | 4 | 24 (MA) | 10 | 240 | II | No aceptable o aceptable con control específico | Kit ergonómico, pausas cada 2 h, rotación de tareas |
| Soporte y desarrollo | Psicosocial: carga mental, plazos, disponibilidad | Estrés, agotamiento | 6 | 3 | 18 (A) | 10 | 180 | II | No aceptable o aceptable con control específico | Batería psicosocial, turnos rotativos, desconexión laboral |
| Trabajo con pantallas | Físico: iluminación deficiente y reflejos | Fatiga visual | 2 | 4 | 8 (M) | 10 | 80 | III | Aceptable (mejorable) | Iluminación de 500 lx, monitores mate, regla 20-20-20 |
| Uso de equipos | Condición de seguridad: eléctrico (contacto indirecto) | Quemaduras, electrocución | 2 | 3 | 6 (M) | 25 | 150 | II | No aceptable o aceptable con control específico | Instalación según RETIE, polo a tierra, UPS |
| Circulación en oficina | Locativo: caídas al mismo nivel (cables) | Contusiones, esguinces | 2 | 2 | 4 (B) | 25 | 100 | III | Aceptable (mejorable) | Canaletas, orden y aseo |
| Cuarto técnico | Tecnológico: incendio por equipos o baterías | Quemaduras, pérdidas | 2 | 2 | 4 (B) | 60 | 240 | II | No aceptable o aceptable con control específico | Extintor de agente limpio, detectores, ventilación |
| Visitas a bodegas | Público: hurto o agresión en el desplazamiento | Lesiones, pérdida de equipos | 6 | 2 | 12 (A) | 25 | 300 | II | No aceptable o aceptable con control específico | Protocolo de visitas, horario diurno, transporte por plataforma |
| Visitas a bodegas | Condición de seguridad: accidente de tránsito | Lesiones graves | 2 | 2 | 4 (B) | 60 | 240 | II | No aceptable o aceptable con control específico | PESV básico, vehículos de plataforma, no motocicleta |
| Visitas a bodegas | Biológico: contacto con residuos contaminados y vectores | Infecciones | 6 | 1 | 6 (M) | 25 | 150 | II | No aceptable o aceptable con control específico | EPP en visita (guantes, tapabocas, calzado cerrado), vacunación |

*Nota.* ND = nivel de deficiencia (2, 6, 10); NE = nivel de exposición (1 a 4); NP = ND × NE (B bajo, M medio, A alto, MA muy alto); NC = nivel de consecuencia (10, 25, 60, 100); NR = NP × NC. Niveles: I (600–4.000), II (150–500), III (40–120), IV (20). Valoración inicial del equipo (Supuesto), por validar con el asesor de SST. Elaboración propia según Instituto Colombiano de Normas Técnicas y Certificación [ICONTEC] (2012).

## Medidas de prevención y control

### Ergonomía del trabajo de oficina

Los riesgos biomecánicos son los de mayor probabilidad en una empresa de software. Las medidas son: sillas con soporte lumbar y brazos regulables, monitor externo con el borde superior a la altura de los ojos, reposapiés y kit de teclado y ratón ergonómicos (incluidos en la inversión); un programa de **pausas activas** de 5 a 10 minutos cada dos horas, guiado por la ARL; la regla 20-20-20 para la fatiga visual (cada 20 minutos, mirar a 20 pies durante 20 segundos); y una evaluación anual de puestos de trabajo.

### Riesgo psicosocial

La presión de las fechas de entrega y los turnos de soporte generan carga mental. Se aplica la batería de riesgo psicosocial (Ministerio del Trabajo, 2022), se planifican las iteraciones con capacidad realista, los turnos del sábado y de disponibilidad rotan entre el personal y se respeta la desconexión laboral (Congreso de la República de Colombia, 2022).

### Seguridad eléctrica

Instalación eléctrica certificada según el RETIE, con polo a tierra, circuito dedicado para la UPS, tomacorrientes regulados identificados, prohibición de multitomas en cascada y canaletas para los cables, que además eliminan el riesgo de caídas. El cuarto técnico tiene extintor de agente limpio, apto para equipos eléctricos energizados.

### Plan de emergencias y evacuación

El plan de prevención, preparación y respuesta ante emergencias incluye: análisis de vulnerabilidad (sismo, incendio, emergencias médicas, atraco); una brigada de emergencias formada por dos trabajadores capacitados en primeros auxilios y manejo de extintores; ruta de evacuación señalizada desde el área de desarrollo por el corredor hasta la salida (máximo unos 14 m de recorrido); punto de encuentro en el espacio público frente al edificio; detectores de humo, lámparas de emergencia, botiquín y camilla; y un simulacro anual.

### Visitas a bodegas de reciclaje

Las visitas a las bodegas exponen al personal a riesgos biológicos, de tránsito y de seguridad pública. El protocolo de visita establece: desplazamiento en servicio de transporte por plataforma o taxi (nunca en motocicleta), visitas en horario diurno y previamente agendadas, reporte de llegada y salida, elementos de protección personal (guantes, tapabocas y calzado cerrado) y esquema de vacunación (tétanos e influenza) al día.

## Seguridad de la información

RecyOps almacena datos personales de recicladores, proveedores y trabajadores de las bodegas, y datos económicos de cada cliente. Su seguridad es parte esencial de la calidad del servicio.

### Protección de datos personales

Según la Ley 1581 de 2012 y su reglamentación (Congreso de la República de Colombia, 2012; Presidencia de la República de Colombia, 2013), cada bodega cliente es **responsable** del tratamiento de los datos de sus recicladores y trabajadores, y RecyOps actúa como **encargado**. Por eso cada contrato incluye un contrato de transmisión de datos personales; la empresa adopta una política de tratamiento de la información, atiende consultas y reclamos en los plazos de ley, y verifica las condiciones para la transferencia internacional, ya que la nube está alojada fuera de Colombia. Los accesos no autorizados y la alteración de datos son, además, delitos informáticos (Congreso de la República de Colombia, 2009).

### Controles de ISO/IEC 27001

La empresa adopta los controles del anexo A de ISO/IEC 27001:2022 (International Organization for Standardization [ISO] and International Electrotechnical Commission [IEC], 2022) más relevantes para un servicio SaaS. Varios ya están implementados en RecyOps (Tabla 38).

**Tabla 38.** *Controles de ISO/IEC 27001:2022 aplicados en RecyOps*

| **Control** | **Nombre** | **Implementación en RecyOps** |
|:---|:---|:---|
| 5.15 | Control de acceso | Control de acceso basado en roles (RBAC): `SUPERADMIN`, `ADMIN`, `OPERARIO`; aislamiento por esquema de empresa. |
| 5.23 | Seguridad de servicios en la nube | Evaluación de proveedores ([Tabla 14](Estudio-Tecnico-Ingenieria.md)); secretos en variables de entorno. |
| 5.24 | Gestión de incidentes | Procedimiento de mesa de ayuda con severidades y tiempos de la [Tabla 36](Estudio-Tecnico-Calidad.md). |
| 6.3 | Concienciación y formación | Inducción en seguridad de la información y protección de datos para todo el personal. |
| 7.11 | Servicios de soporte | UPS en línea y doble proveedor de internet en la oficina. |
| 8.5 | Autenticación segura | Supabase Auth con JWT firmados con ES256; límite de 10 peticiones por minuto en autenticación. |
| 8.13 | Respaldo de la información | Regla 3-2-1: respaldo diario del proveedor, respaldo lógico propio y copia cifrada en el NAS; prueba de restauración trimestral. |
| 8.15 / 8.16 | Registro y monitoreo | Auditoría de cada operación de negocio; Prometheus y Grafana en puerto de gestión separado. |
| 8.24 | Uso de criptografía | HTTPS obligatorio (TLS); cifrado de discos de los portátiles. |
| 8.25 / 8.28 | Desarrollo y codificación seguros | Revisión de código, validación del nombre de esquema contra inyección SQL, sin trazas de pila en errores. |
| 8.31 | Separación de entornos | Desarrollo, pruebas y producción separados; las pruebas nunca usan la base real. |
| 8.32 | Gestión de cambios | Migraciones Flyway versionadas; liberación con etiquetas SemVer. |

*Nota.* Elaboración propia a partir de los ADR del proyecto (Equipo SICOFAR-K, 2026b).

## Aspecto ambiental: residuos de aparatos eléctricos y electrónicos

Una empresa que ayuda a mejorar el reciclaje debe gestionar bien sus propios residuos. Los computadores, monitores, equipos de red y baterías de la UPS se convierten en RAEE al terminar su vida útil (5 a 10 años). Según la Ley 1672 de 2013 y el Decreto 284 de 2018 (Congreso de la República de Colombia, 2013; Ministerio de Ambiente y Desarrollo Sostenible, 2018), como generador la empresa debe entregarlos a los sistemas de recolección y gestión de los productores o a gestores autorizados, nunca a la basura común. El plan contempla: (1) priorizar la reutilización (donar equipos funcionales a fundaciones o asociaciones de recicladores, con borrado seguro de la información); (2) entregar los equipos no funcionales a programas posconsumo de los fabricantes; (3) entregar las baterías de plomo-ácido de la UPS al distribuidor al cambiarlas; (4) almacenar temporalmente los RAEE en el archivo de la oficina, separados y rotulados; y (5) reducir el papel con recibos y contratos digitales.

---

Anterior: [Estudio-Tecnico-Calidad](Estudio-Tecnico-Calidad.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Inversiones](Estudio-Tecnico-Inversiones.md) · [Referencias](Estudio-Tecnico-Referencias.md)
