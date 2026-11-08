# Introducción

La experiencia laboral de uno de los autores permitió observar de cerca las dificultades operativas de varias bodegas de reciclaje, incluidas algunas con las que su lugar de trabajo mantiene convenios. Estas observaciones evidenciaron la necesidad de un sistema que mejore y automatice la gestión de los materiales reciclables. Las principales deficiencias detectadas fueron tres:

- **Falta de un control eficiente del ingreso de materiales.** El registro se hace a mano, primero en hojas sueltas y luego en libros de control o en celulares, sin una estructura estandarizada. No existe un responsable claro del registro: cualquier persona puede anotar la entrada del material, lo que compromete la trazabilidad y la confiabilidad de los datos.

- **Un proceso de liquidación ambiguo y rudimentario.** Se usa una tabla manual con la lista de materiales, sus precios y la cantidad en kilogramos, que se diligencia a mano. Esto genera inconformidad en quienes entregan el material, porque conocen el valor de la materia prima y esperan mayor transparencia.

- **Desconexión entre el material que ingresa y el que sale.** Una vez ingresado, el material se clasifica, se limpia, se separa por colores y luego se peletiza o compacta. Es normal que pierda peso durante el proceso, pero no existe un mecanismo que permita verificar de forma objetiva la correspondencia entre lo recibido y lo despachado.

Estas observaciones llevaron a una pregunta: *¿es posible diseñar una herramienta que gestione de forma integral y eficiente la recolección, la clasificación y la liquidación de materiales reciclables?* Esa pregunta dio origen al proyecto **SICOFAR-K** (*Sistema de control y facturación para empresas dedicadas a la recolección, compra y tratamiento de residuos sólidos plásticos en la localidad de Kennedy*).

## SICOFAR-K y RecyOps

A lo largo de este documento se distinguen dos nombres. **SICOFAR-K** es el proyecto académico: el problema, la investigación, los requisitos, el método y la evaluación. **RecyOps** es el nombre que adopta el producto de software resultante, una plataforma ofrecida como servicio (SaaS) a las empresas de reciclaje. El cambio de nombre responde a que el producto dejó de ser un sistema para una sola bodega de Kennedy y pasó a ser una plataforma multiempresa, en la que cada cliente opera con sus datos aislados; también refleja que su alcance actual es la operación completa de la bodega (ingresos, inventario, entregas, convenios, tareas y reportes) y no la facturación electrónica.

## Organización del documento

La primera parte plantea el problema, su justificación y alcance, el estado del arte, la pregunta generadora y los objetivos. La segunda presenta el marco referencial y la metodología. La tercera describe el desarrollo de RecyOps: requerimientos, diseño, implementación y pruebas. La cuarta reporta los resultados, los discute frente a los objetivos, plantea el trabajo futuro y cierra con las conclusiones. La especificación de requerimientos (Anexo I) y el diseño detallado del sistema (Anexo II) se entregan como documentos anexos.

---

Anterior: [Resumen](Documento-Resumen.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Problema](Documento-Problema.md)
