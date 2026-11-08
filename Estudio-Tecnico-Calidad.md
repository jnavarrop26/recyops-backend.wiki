# Control de calidad

El control de calidad en RecyOps actúa sobre dos objetos: el **producto de software**, cuya calidad se mide con el modelo ISO/IEC 25010, y el **servicio**, cuya calidad se mide con acuerdos de nivel de servicio (ANS) y con un sistema de gestión orientado a ISO 9001.

## Calidad del producto: modelo ISO/IEC 25010

El proyecto definió su plan de pruebas con base en ISO/IEC 25010:2011 (ISO/IEC, 2011). La revisión de 2023 de la norma reorganiza el modelo en nueve características, entre ellas la capacidad de interacción (antes usabilidad) y la protección (*safety*) (International Organization for Standardization [ISO] and International Electrotechnical Commission [IEC], 2023); la Tabla 35 usa las características aplicables a RecyOps y las conecta con los requerimientos no funcionales (RNF) de la especificación, sus métricas y sus metas.

**Tabla 35.** *Características de calidad, métricas y metas de RecyOps*

| **Característica** | **RNF** | **Métrica y meta** | **Estado en la versión 0.1.0** |
|:---|:---|:---|:---|
| Adecuación funcional | RF01–RF14 | Requerimientos implementados y aceptados: 100 % de los priorizados. | 13 de 14 implementados; RF07 parcial. |
| Eficiencia de desempeño | RNF06 | Registro de ingreso con P95 < 800 ms; listados de máximo 100 elementos. | Paginación acotada; faltan pruebas de carga. |
| Compatibilidad | – | Funciona en las dos últimas versiones de Chrome, Edge y Firefox, y en tabletas Android. | Por verificar en el piloto. |
| Capacidad de interacción (usabilidad) | RNF01 | SUS ≥ 80; ≥ 80 % de usuarios registran un ingreso sin ayuda; máximo 2 clics al registro. | Por validar con ≥ 5 usuarios en el piloto. |
| Fiabilidad | RNF03, RNF07 | Disponibilidad mensual ≥ 99,5 %; cero actualizaciones perdidas de inventario (conflicto 409). | Bloqueo optimista y transacciones implementados. |
| Seguridad | RNF04, RNF05 | Cero vulnerabilidades críticas abiertas; cero fugas entre empresas; límite de peticiones. | Prueba de aislamiento entre empresas aprobada. |
| Mantenibilidad | RNF08 | Cobertura de la capa de servicio ≥ 70 %; toda modificación de esquema con migración nueva. | 373 pruebas en verde; cobertura de líneas > 93 %. |
| Flexibilidad (portabilidad) | RNF02 | Alta de empresa sin cambios de código; API sin estado en contenedores. | Implementado (ADR-001). |

*Nota.* Metas tomadas de la especificación de requerimientos del proyecto; la disponibilidad y la compatibilidad son metas nuevas del servicio (Supuesto). Elaboración propia.

## Estrategia de pruebas

La estrategia combina niveles de prueba con controles en el flujo de liberación ([Figura 4](Estudio-Tecnico-Ingenieria.md)):

- **Pruebas unitarias** (371 en 27 clases): controladores con `MockMvc` y servicios con Mockito; verifican reglas de negocio, validaciones, paginación, transiciones de estado y conflictos. Se ejecutan sin Docker con `./mvnw test`.
- **Pruebas de integración** (2 clases con base común): levantan PostgreSQL real con Testcontainers y verifican el arranque completo y que una empresa no puede ver datos de otra. Se ejecutan con `./mvnw verify`.
- **Cobertura**: JaCoCo con umbral del 70 % en la capa de servicio como criterio de aceptación de la integración continua.
- **Pruebas pendientes** que se incorporan antes de la producción: extremo a extremo de la cadena de seguridad, carga (para verificar el P95 de 800 ms con la concurrencia de la [Tabla 9](Estudio-Tecnico-Tamano.md)), integración del bloqueo optimista y usabilidad con usuarios reales en la etapa piloto.

## Revisión de código e integración continua

Ningún cambio llega a `develop` sin un *pull request* revisado por otra persona. La lista de verificación de la revisión incluye: validación de entradas, uso del esquema de la empresa del token, ausencia de trazas de pila en las respuestas de error, migración nueva para cualquier cambio de esquema y pruebas para la regla de negocio modificada. La integración continua bloquea la integración si falla la compilación, alguna prueba o el umbral de cobertura. Las decisiones de arquitectura se registran como ADR, como ya se hizo con ADR-001 y ADR-002 (Equipo SICOFAR-K, 2026a, 2026b).

## Calidad del servicio: acuerdos de nivel de servicio

**Tabla 36.** *Acuerdos de nivel de servicio (ANS) ofrecidos a los clientes*

| **Indicador** | **Meta** |
|:---|:---|
| Disponibilidad mensual de la plataforma | ≥ 99,5 % (máximo unas 3,6 h de indisponibilidad no programada al mes), excluidas ventanas de mantenimiento anunciadas con 48 h |
| Respuesta a incidentes críticos (plataforma caída) | Primera respuesta en 1 h; solución o alternativa en 4 h |
| Respuesta a incidentes altos (un módulo no funciona) | Primera respuesta en 4 h hábiles; solución en 2 días hábiles |
| Solicitudes y consultas | Primera respuesta en 1 día hábil |
| Punto objetivo de recuperación (RPO) | 24 h (respaldo diario); 1 h si se contrata recuperación a un punto en el tiempo |
| Tiempo objetivo de recuperación (RTO) | 4 h |
| Satisfacción del cliente (encuesta trimestral) | ≥ 4,0 sobre 5 |

*Nota.* Metas propuestas por el equipo (Supuesto), coherentes con el monitoreo de RNF07. Elaboración propia.

Los indicadores se miden con Prometheus y Grafana (disponibilidad, errores 5xx, latencia P50 y P95), con la mesa de ayuda (tiempos de respuesta y solución, tickets por cliente) y con el registro de auditoría de RecyOps (operaciones fallidas por módulo). Se revisan mensualmente en un comité de calidad.

## Sistema de gestión de calidad orientado a ISO 9001

Sin buscar la certificación en los primeros años, la empresa organiza su gestión según ISO 9001:2015 (International Organization for Standardization [ISO], 2015), que aplica el ciclo planificar–hacer–verificar–actuar (PHVA) con enfoque basado en riesgos:

- **Planificar:** política y objetivos de calidad (los ANS de la Tabla 36), mapa de procesos (comercial, implementación, desarrollo, soporte, gestión) y matriz de riesgos.
- **Hacer:** procedimientos documentados para implementación (cursograma de la [Tabla 17](Estudio-Tecnico-Ingenieria.md)), liberación ([Figura 4](Estudio-Tecnico-Ingenieria.md)), gestión de incidentes y respaldos.
- **Verificar:** indicadores mensuales, encuestas de satisfacción y una auditoría interna anual.
- **Actuar:** acciones correctivas registradas como *issues*, lecciones aprendidas por iteración y revisión anual por la gerencia.

La certificación se evaluará cuando la base de clientes la haga rentable o cuando la exijan clientes institucionales, como asociaciones que contratan con el distrito.

---

Anterior: [Estudio-Tecnico-Ingenieria](Estudio-Tecnico-Ingenieria.md) · [Índice del estudio técnico](Estudio-Tecnico.md) · Siguiente: [Estudio-Tecnico-Seguridad](Estudio-Tecnico-Seguridad.md) · [Referencias](Estudio-Tecnico-Referencias.md)
