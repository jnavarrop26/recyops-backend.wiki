# Justificación

Las bodegas de reciclaje sostienen un eslabón crítico de la economía circular colombiana, sin embargo, operan bajo un modelo de gestión que lleva décadas sin transformarse. A través de la observación directa en el entorno laboral, se ha evidenciado un desorden sistémico en el manejo de los procesos de recolección, clasificación y facturación de materiales reciclables: cuadernos de control, hojas sueltas, notas no estructuradas en dispositivos móviles. Esta dependencia de metodologías manuales y análogas no es simplemente una cuestión de ineficiencia — es una barrera estructural que compromete la viabilidad del sector en su conjunto.

Las consecuencias de esta falta de sistematización se despliegan en cuatro frentes que justifican con urgencia la intervención tecnológica. En primer lugar, la **pérdida de información crítica**: los registros en papel son inherentemente vulnerables al extravío, deterioro o borrado accidental, y su pérdida compromete de forma irreparable la trazabilidad de materiales, cantidades y valores. En segundo lugar, los **errores humanos y la opacidad del proceso**: la diligencia manual de registros y facturas genera equivocaciones aritméticas y de registro que, sin mecanismos de validación automática, se acumulan silenciosamente y erosionan la confianza de recicladores y proveedores que conocen el valor exacto de su materia prima.

En tercer lugar, la **ineficiencia operativa y administrativa**: sin flujos de trabajo digitalizados, la conciliación de inventarios, la generación de informes y los procesos de auditoría consumen recursos humanos que deberían destinarse a actividades de mayor valor. Y en cuarto lugar, la **limitada capacidad de toma de decisiones**: sin datos estructurados, confiables y accesibles, es imposible analizar el desempeño, identificar cuellos de botella o planificar estratégicamente. Las bodegas que no pueden medir su operación no pueden mejorarla, y las que no pueden mejorarla están condenadas al estancamiento.

La consecuencia de no actuar es clara: las bodegas continuarían operando con procesos rudimentarios, vulnerables a la pérdida de información y al error humano. La desconfianza erosionaría las relaciones comerciales, la retención de proveedores se dificultaría y la incapacidad de modernizarse limitaría el crecimiento a largo plazo, poniendo en riesgo tanto la sostenibilidad económica del negocio como su aporte efectivo a la cadena de valor del reciclaje.

- **Aportes e Impacto Esperado.** El proyecto SICOFAR-K propone una respuesta concreta, técnica y escalable a este problema. A través del diseño e implementación de RecyOps, una plataforma web modular, el proyecto busca automatizar y centralizar la gestión operativa de las bodegas de reciclaje, interviniendo directamente sobre cada uno de los puntos de falla identificados. El sistema permitirá descomponer y modelar los flujos de trabajo actuales de recepción, clasificación y liquidación, identificando oportunidades de mejora que se traducirán en un diseño lógico y eficiente adaptado a la realidad del sector.

  La arquitectura modular del sistema garantiza que sus componentes — ingresos, inventario, entregas, convenios y trazabilidad — puedan integrarse progresivamente y adaptarse al crecimiento futuro de cada bodega. La integridad de los datos se asegura mediante bases de datos relacionales y sistemas de validación automática que eliminan el margen de error humano en los cálculos críticos. Y reconociendo que muchos operadores no poseen un alto nivel de alfabetización digital, el desarrollo prioriza una interfaz intuitiva y accesible que maximice la adopción real del sistema en el terreno.

  El impacto esperado es transformador en tres dimensiones. Operativamente, las bodegas alcanzarán una eficiencia significativamente mayor, con tiempos de procesamiento reducidos, inventarios en tiempo real y eliminación de los errores que hoy consumen entre el 8% y el 15% de sus ingresos. En términos de confianza, la transparencia en la liquidación del material y la trazabilidad completa del flujo de materiales fortalecerán las relaciones con recicladores y proveedores, consolidando vínculos comerciales más sólidos y duraderos. Y a nivel sectorial, SICOFAR-K contribuye a la profesionalización de un sector que, modernizado, puede generar más empleo formal, recuperar más materiales y aportar de manera más efectiva a la economía circular y al medio ambiente colombiano.

## Alcance del Proyecto

El proyecto SICOFAR-K produce **RecyOps**, una plataforma web concebida como **Software as a Service (SaaS)** para digitalizar, automatizar y centralizar la gestión operativa de las bodegas de reciclaje. Su desarrollo parte de una necesidad real y localizada, con una hoja de ruta hacia una escala mayor.

- **Delimitación inicial:** el proyecto se delimita a la **localidad de Kennedy, en Bogotá**, una de las zonas con mayor concentración de bodegas y asociaciones de reciclaje de la ciudad. Esta delimitación permite validar la solución en un entorno real y controlado antes de escalar, y garantiza que las funcionalidades respondan a necesidades concretas del terreno.

  En esta fase, RecyOps atiende los procesos críticos de la bodega:

  - **Ingreso de materiales:** pesaje y registro digital con cálculo automático del peso neto y del valor, pago y recibo.

  - **Inventario y clasificación:** existencias por bodega y material, alimentadas por los ingresos y las entregas, con ajustes, mermas e historial de movimientos.

  - **Entregas y convenios:** recepción y despacho de material bajo convenios comerciales con proveedores.

  - **Gestión del equipo:** trabajadores, roles y tareas asignadas.

  - **Reportes:** tablero de actividad y reportes exportables a PDF y Excel.

- **Fuera del alcance de esta versión:** la facturación electrónica ante la DIAN, la integración directa con básculas, los portales de autoservicio para proveedores y compradores, las notificaciones por correo o SMS y la operación sin conexión. Los recibos que emite RecyOps son soportes operativos y no reemplazan la factura electrónica.

Antes de una implementación definitiva, el proyecto contempla una **etapa piloto** en la que las asociaciones seleccionadas usarán la plataforma en su operación cotidiana. Durante esta fase, el equipo brindará el soporte técnico y la capacitación básica necesarios para que los usuarios — muchos de ellos con baja alfabetización digital — se apropien del sistema con confianza. La retroalimentación de estos usuarios alimentará un ciclo de mejora continua que asegure que el producto responda a la realidad operativa del sector.

- **Proyección y escalabilidad:** RecyOps está diseñado desde su arquitectura para **escalar a otras localidades de Bogotá** y a otras ciudades del país. Al ser multiempresa, una nueva bodega o asociación se incorpora como un cliente más de la plataforma, con su propia base de datos aislada y sin cambios en el código. La arquitectura modular permite, además, integrar progresivamente nuevas funcionalidades — alertas automáticas, indicadores de negocio, facturación electrónica — sin reingeniería del sistema base. En síntesis, SICOFAR-K comienza en Kennedy, pero RecyOps está construido para crecer.

---

Anterior: [Problema](Documento-Problema.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Estado del arte](Documento-Estado-del-Arte.md)
