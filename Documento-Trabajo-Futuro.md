# Trabajo Futuro

El trabajo futuro se organiza en tres frentes.

**Producto.**

- Facturación electrónica ante la DIAN, integrada con un proveedor tecnológico autorizado.

- Alertas de merma usando el umbral que ya se registra por material, y notificaciones por correo.

- Trazabilidad por lote y por etapa de procesamiento, para atribuir la merma a cada etapa.

- Indicadores de negocio: volumen procesado, tiempos de ciclo de tareas, rotación de inventario, cartera pendiente y salud de convenios.

- Clasificación asistida de materiales mediante un servicio de visión por computador, integrado a la API.

- Integración con básculas digitales para eliminar la digitación manual del peso.

**Plataforma.**

- Despliegue en producción, con solo el puerto público de la API expuesto y las migraciones como paso del despliegue.

- Integración continua que ejecute las pruebas en cada cambio.

- Versionado de la API y documentación con OpenAPI.

- Reversión del inventario cuando un ingreso cambia a despachado o rechazado, y validación del estado del convenio al registrar una entrega.

**Validación.**

- Etapa piloto con asociaciones de reciclaje de Kennedy, para validar la usabilidad con usuarios reales.

- Pruebas de extremo a extremo de la cadena de seguridad y pruebas de carga para verificar los umbrales de rendimiento.

- Pruebas de integración del bloqueo optimista del inventario y de la reversión del alta de empresas.

---

Anterior: [Discusión](Documento-Discusion.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Conclusiones](Documento-Conclusiones.md)
