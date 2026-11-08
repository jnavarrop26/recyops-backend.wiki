# Discusión

RecyOps responde a la pregunta generadora: es posible construir un sistema integral que gestione la recolección, la clasificación y la liquidación de materiales reciclables, siempre que el alcance se ajuste a lo que una bodega pequeña necesita y puede adoptar. Los resultados, sin embargo, deben leerse con tres matices.

**El alcance cambió durante el proyecto.** SICOFAR-K se planteó inicialmente como un sistema de control y facturación para una bodega. Durante la Elaboración, el equipo priorizó dos riesgos que no estaban en el planteamiento original — la autenticación externa y el aislamiento entre empresas — porque definen si el producto puede ofrecerse como servicio a varias bodegas. Esa decisión convirtió el sistema en una plataforma multiempresa, justificó el nombre RecyOps y desplazó la facturación electrónica ante la DIAN a trabajo futuro. El resultado es un producto con más potencial de escalar, pero que todavía no resuelve la obligación tributaria de las bodegas; RecyOps emite recibos operativos, no facturas.

**La trazabilidad es por movimiento, no por lote.** El planteamiento inicial proponía seguir cada lote de material a través de sus etapas de procesamiento y medir la merma de cada una. RecyOps implementa una trazabilidad más simple: el inventario depende estrictamente de los ingresos y las entregas, y cada cambio de stock deja un movimiento inmutable con su origen. Esto resuelve la desconexión entre lo que entra y lo que sale, que era la queja central de las bodegas, pero no permite atribuir la merma a una etapa concreta del proceso.

**La calidad está verificada en el código, no en el terreno.** Las 373 pruebas y la cobertura superior al 93 % de líneas en la capa de servicio dan confianza en la corrección de las reglas de negocio, y la prueba de aislamiento entre empresas cubre el riesgo más grave de la plataforma. Sin embargo, la cadena de seguridad completa no tiene una prueba de extremo a extremo, no se han ejecutado pruebas de carga que verifiquen los umbrales de rendimiento, y los requisitos de usabilidad (RNF01) solo pueden validarse en la etapa piloto con usuarios reales de las bodegas.

Frente al estado del arte, RecyOps ocupa el espacio intermedio que se identificó: más estructurado que las hojas de cálculo y los cuadernos, y mucho más simple y económico que un ERP industrial. Su diferencia frente a las soluciones verticales revisadas es que está diseñado para el reciclaje colombiano y para organizaciones de base, con un modelo multiempresa que reduce el costo por bodega.

---

Anterior: [Resultados](Documento-Resultados.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Trabajo futuro](Documento-Trabajo-Futuro.md)
