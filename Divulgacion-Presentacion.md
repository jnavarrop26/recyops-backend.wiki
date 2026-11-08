# Presentación: sustentación del proyecto

Reproducción de las 38 diapositivas de la sustentación de RecyOps, en su orden original. Presentación en PDF: [presentacion.pdf](archivos/presentacion.pdf) · Ver también: [Artículo](Divulgacion-Articulo.md) · [Capturas del producto](Divulgacion-Capturas.md)

---

## Diapositiva 1 · Portada

![Logo de la Universidad Central](images/divulgacion/logo-ucentral.png)

*Proyecto SICOFAR-K*

### RecyOps

Gestión operativa para bodegas de reciclaje

**Autores**

- José A. Navarro Parody
- Baldwin J. Palencia Serrano
- Nicolas Cruz Fandiño
- Julian A. Castellanos Pinzón
- Kevin López González

**Universidad**

- Universidad Central
- Ingeniería de Sistemas
- Práctica de Ingeniería V
- Docente: Germán Niño Tovar

---

## Diapositiva 2 · Contenido

| | | |
|---|---|---|
| 1 | Contexto | *La bodega y su problema* |
| 2 | Propuesta | *Qué ofrece RecyOps y qué se buscó* |
| 3 | Desarrollo | *Cómo se construyó* |
| 4 | Producto | *Qué hace hoy, en una demostración* |
| 5 | Resultados | *Qué se comprobó* |
| 6 | Cierre | *Qué falta y qué se concluye* |

---

## Diapositiva 3 · Parte 1 de 6: Contexto

*La bodega y su problema*

---

## Diapositiva 4 · Una tarde cualquiera en una bodega de Kennedy

Un reciclador llega con tres bultos de material. El peso se anota en un cuaderno, el precio se calcula a mano y el pago se hace en efectivo. *Al día siguiente, nadie puede verificar cuánto entró, cuánto se pagó ni dónde está el material.*

**Destino de los residuos sólidos y productos residuales en Colombia, 2023 (provisional)**

![Barra proporcional del destino de los residuos: 10,5 % reciclaje y nueva utilización, 52,2 % otros usos en actividades económicas, 36,1 % vertederos controlados y 1,2 % flujos al ambiente](images/divulgacion/slide04-destino-residuos.png)

| Destino | Porcentaje |
|---|---:|
| Reciclaje y nueva utilización | 10,5 % |
| Otros usos en actividades económicas | 52,2 % |
| Vertederos controlados | 36,1 % |
| Flujos al ambiente | 1,2 % |

*Base: 32,53 millones de toneladas generadas (624 kg por habitante). Fuente: DANE, CAEFM-RS 2022–2023 provisional, boletín técnico del 8 de agosto de 2025.*

---

## Diapositiva 5 · El problema

Las bodegas de reciclaje tienen dificultad para **registrar, liquidar y controlar** el material que reciben, porque sus procesos son **manuales y desconectados**. El resultado: errores de pago, desconfianza y pérdida de trazabilidad.

| | |
|---|---|
| **Registro manual** | Hojas sueltas, cuadernos y celulares, sin estructura ni responsable. |
| **Liquidación opaca** | Tablas de precios diligenciadas a mano; el reciclador no puede verificar el cálculo. |
| **Material sin rastro** | No hay forma de comparar lo que entra con lo que se despacha. |
| **Alternativas** | Excel no valida ni integra procesos; los ERP industriales son costosos y sobredimensionados; el software vertical existente está pensado para chatarra y para otros mercados. |

---

## Diapositiva 6 · Parte 2 de 6: Propuesta

*Qué ofrece RecyOps y qué se buscó*

---

## Diapositiva 7 · Propuesta de valor

**RecyOps** permite a las bodegas de reciclaje registrar, liquidar y trazar cada kilo de material, desde la báscula hasta el despacho, en una plataforma web multiempresa que no requiere instalación.

| | |
|---|---|
| **Cálculo en el servidor** | Peso neto, subtotales y total sin errores de digitación. |
| **Trazabilidad automática** | Cada ingreso y entrega mueve el inventario y deja historial. |
| **Muchas bodegas, una plataforma** | Cada empresa opera con sus datos aislados. |

---

## Diapositiva 8 · Objetivos y su evidencia

**Objetivo general**

*Desarrollar RecyOps, un sistema web SaaS para la gestión operativa de bodegas de reciclaje en Kennedy, automatizando el registro de ingresos, la trazabilidad, el inventario y la liquidación del material.*

| Objetivo específico | Evidencia | Estado |
|---|---|---:|
| Definir los requisitos | ERS bajo IEEE 830: 14 RF, 9 RNF, 12 reglas de negocio (Anexo I) | Cumplido |
| Diseñar la arquitectura | UML completo y 2 decisiones de arquitectura registradas (Anexo II) | Cumplido |
| Implementar el sistema | RecyOps 0.1.0: 13 de 14 requerimientos funcionales implementados | Cumplido |
| Evaluar la calidad | 373 pruebas en verde; cobertura de líneas ≥ 93 % en servicios | Cumplido |

---

## Diapositiva 9 · Parte 3 de 6: Desarrollo

*Cómo se construyó*

---

## Diapositiva 10 · Metodología: Proceso Unificado (RUP)

![Línea de las cuatro fases de RUP: Inicio, Elaboración, Construcción y Transición](images/divulgacion/slide10-fases-rup.png)

| Fase | Actividades |
|---|---|
| Inicio | Visión y requisitos. Riesgos: autenticación externa y aislamiento entre empresas. |
| Elaboración | Arquitectura validada con un prototipo de *auth*, *tenant* y *usuario*; modelo de datos. |
| Construcción | 14 módulos repartidos entre los 5 integrantes. |
| Transición | Revisión cruzada, hallazgos corregidos (ADR-002) y plan de pruebas. |

| | |
|---|---|
| **Decisión clave** | Validar primero los riesgos más altos (identidad y multiempresa) antes de construir la lógica de negocio. |
| **Gestión del trabajo** | GitHub Projects (Kanban), ramas `main`/`develop`, pull requests y decisiones registradas como ADR. |

---

## Diapositiva 11 · Arquitectura de la solución

![Diagrama de contexto: tres actores acceden al frontend SPA, que llama a la API RecyOps; la API usa Supabase Auth y PostgreSQL; Prometheus y Grafana supervisan la API](images/divulgacion/contexto.png)

**Recorrido de un ingreso**

1. El operario diligencia el formulario en el navegador.
2. La API valida su identidad con Supabase.
3. Identifica **su empresa** y abre solo su esquema de base de datos.
4. Calcula pesos y totales, guarda el ingreso y **suma al inventario** en una sola transacción.
5. Prometheus y Grafana supervisan el servicio.

---

## Diapositiva 12 · Tecnologías y criterios de elección

| Tecnología | Función | Razón de elección |
|---|---|---|
| Java 21 + Spring Boot 4.1 | *API y reglas de negocio* | Seguridad integrada, transacciones declarativas y un ecosistema maduro para APIs empresariales |
| PostgreSQL (Supabase) | *Datos* | Un **esquema por empresa** da aislamiento real sin pagar una base de datos por cliente |
| Supabase Auth | *Identidad* | No se almacenan contraseñas; tokens firmados (ES256) con rol y empresa |
| Flyway | *Evolución del esquema* | Aplica cada cambio a **todos** los esquemas y registra su versión (ADR-001) |
| React 18 + TypeScript | *Interfaz* | Componentes reutilizables y tipado que evita errores en formularios críticos |
| React Hook Form + Zod | *Validación* | Una sola fuente de verdad para validar lo que digita el operario |
| Testcontainers | *Pruebas* | Pruebas contra PostgreSQL real, nunca contra la base de producción (ADR-002) |
| Prometheus + Grafana | *Observabilidad* | Métricas del servicio en un puerto no expuesto al público |
| Claude Code, Codex y OpenCode | *Asistentes de desarrollo* | Agentes de IA para explorar el código, escribir pruebas y documentar |

---

## Diapositiva 13 · Parte 4 de 6: Producto

*Qué hace hoy, en una demostración*

---

## Diapositiva 14 · El producto

![Logo de RecyOps](images/divulgacion/logo-recyops.png)

*Resultado tangible del proyecto SICOFAR-K*

| | |
|---|---|
| **Para quién** | Operarios de báscula, administradores de bodega y asociaciones de reciclaje. |
| **Qué resuelve** | Registros manuales, liquidaciones opacas e inventario sin rastro. |
| **Qué hace hoy** | Ingresos con pesaje, pago y recibo; inventario por bodega con historial; entregas bajo convenio y despacho; tareas del equipo y reportes PDF/Excel; varias empresas con datos aislados. |

---

## Diapositiva 15 · Funcionalidades principales

| | |
|---|---|
| **Ingreso que se calcula solo** | Peso neto = $\max(0,\ \text{bruto}-\text{tara})$; el servidor recalcula el total e ignora lo que envía el cliente. |
| **Inventario sin edición manual** | Ingresos y entregas mueven el stock; cada cambio deja un movimiento inmutable. Si dos personas editan a la vez, ninguna pierde su cambio. |
| **Entregas con reglas** | Solo avanzan al estado siguiente; el despacho descuenta stock y bloquea la eliminación. |
| **Multiempresa real** | Una bodega nueva se crea en un paso: esquema, migraciones y administrador. Si algo falla, todo se revierte. |

![Formulario de ingreso con varias líneas de material y el total calculado](images/divulgacion/05-ingreso-registrar.jpg)

---

## Diapositiva 16 · Demostración: un día en la bodega

*Un reciclador trae PET, cartón y vidrio. Se sigue ese material desde la báscula hasta el despacho.*

![Recorrido de seis estaciones: Acceso, Pesaje y Recibo en la báscula; Inventario, Despacho y Resultado en la bodega](images/divulgacion/slide16-recorrido-demo.png)

| Grupo | # | Estación | Descripción |
|---|---:|---|---|
| En la báscula | 1 | Acceso | *El operario inicia sesión* |
| En la báscula | 2 | Pesaje | *Tres líneas con bruto y tara* |
| En la báscula | 3 | Recibo | *Total calculado y pago* |
| En la bodega | 4 | Inventario | *El administrador ve el stock sumado* |
| En la bodega | 5 | Despacho | *Entrega bajo convenio* |
| En la bodega | 6 | Resultado | *Tablero y reporte PDF/Excel* |

**Mensaje central**

El operario solo digita pesos; el sistema calcula, guarda, mueve el inventario y deja todo trazado.

---

## Diapositiva 17 · Recorrido: la operación diaria

![Tablero de inicio](images/divulgacion/01-inicio.jpg)

**Inicio** · *Ingresos y entregas del rango elegido*

![Formulario de registro de ingreso](images/divulgacion/05-ingreso-registrar.jpg)

**Registrar ingreso** · *Cliente, procedencia y líneas de material*

![Historial de ingresos](images/divulgacion/06-ingreso-historial.jpg)

**Historial de ingresos** · *Consulta por rango de fechas*

![Inventario por bodega](images/divulgacion/07-inventario.jpg)

**Inventario** · *Stock por bodega y alerta bajo el mínimo*

---

## Diapositiva 18 · Recorrido: catálogos de la bodega

![Gestión de bodegas](images/divulgacion/08-bodegas.jpg)

**Bodegas** · *Ocupación y tipo de organización*

![Catálogo de materiales](images/divulgacion/09-materiales.jpg)

**Materiales** · *Categoría, resina, color, empaque y precio base*

![Gestión de proveedores](images/divulgacion/10-proveedores.jpg)

**Proveedores** · *Búsqueda por nombre o NIT*

---

## Diapositiva 19 · Recorrido: el equipo de trabajo

![Gestión de trabajadores](images/divulgacion/02-trabajadores.jpg)

**Trabajadores** · *Personal, rol y bodega asignada*

![Tablero de tareas](images/divulgacion/03-tareas.jpg)

**Tareas** · *Tablero por estado para el administrador*

![Vista Mis tareas](images/divulgacion/04-mis-tareas.jpg)

**Mis tareas** · *Lo asignado al operario, por urgencia*

---

## Diapositiva 20 · Antes y después

| Antes | | Con RecyOps |
|---|:---:|---|
| *Peso y precio anotados en cuaderno* | → | Formulario validado; totales calculados en el servidor |
| *Cualquiera anota, nadie responde* | → | Cada operación registra usuario, empresa y hora |
| *Inventario estimado a ojo* | → | Stock por bodega que cambia solo con ingresos, entregas, ajustes y mermas |
| *Datos dispersos en hojas y celulares* | → | Información centralizada y consultable |
| *Sin estadísticas* | → | Tablero diario y reportes PDF/Excel |
| *Un sistema por bodega, en el mejor caso* | → | Una plataforma para muchas bodegas, cada una aislada |

*Los tiempos por operación se medirán en la etapa piloto; no se presentan cifras que aún no se han medido.*

---

## Diapositiva 21 · Parte 5 de 6: Resultados

*Qué se comprobó*

---

## Diapositiva 22 · Pruebas y validación

**373 / 373**

*pruebas automatizadas en verde*

- 371 unitarias, sobre controladores y servicios.
- 2 de integración, sobre PostgreSQL real.
- Verificado: **una empresa no puede ver los datos de otra**.
- 7 hallazgos de revisión, 3 críticos, todos corregidos.

![Gráfico de barras horizontales de cobertura de líneas por servicio](images/divulgacion/slide22-cobertura-servicios.png)

*Capa de servicio (JaCoCo); meta: 70 %. Cobertura de líneas (%).*

| Servicio | Cobertura de líneas (%) |
|---|---:|
| Inventario | 100 |
| Entrega | 100 |
| Dashboard | 100 |
| Tarea | 100 |
| Usuario | 100 |
| Bodega | 100 |
| Proveedor | 100 |
| Material | 100 |
| Convenio | 100 |
| Ingreso | 100 |
| Auth | 97.1 |
| Plataforma | 93.9 |
| Log | 93.7 |

---

## Diapositiva 23 · Resultados en cifras

| | |
|---:|---|
| **13 de 14** | requerimientos funcionales implementados |
| **14** | módulos de negocio y plataforma |
| **≥ 93 %** | cobertura de líneas en la capa de servicios |
| **0** | accesos cruzados entre empresas en las pruebas de aislamiento con base de datos real |
| **7** | versiones del esquema aplicadas por empresa |
| **2** | decisiones de arquitectura documentadas (ADR) |

*El requerimiento parcial corresponde a las alertas: hoy se avisa de stock bajo en pantalla; las alertas de merma y por correo son trabajo futuro.*

---

## Diapositiva 24 · Diferenciadores frente a las alternativas

| | Cuaderno / Excel | ERP industrial | Software chatarra | RecyOps |
|---|:---:|:---:|:---:|:---:|
| Cálculo automático y validado | Parcial | Sí | Sí | **Sí** |
| Inventario ligado a cada operación | No | Sí | Sí | **Sí** |
| Pensado para bodegas colombianas | No | No | No | **Sí** |
| Accesible para una bodega pequeña | Sí | No | Parcial | **Sí** |
| Facturación electrónica DIAN | No | Sí | No | **No** |

*Software chatarra: ReMatter, Nexus. La facturación electrónica es la brecha principal de RecyOps y está incluida en la hoja de ruta.*

---

## Diapositiva 25 · Aporte y usuarios potenciales

**Aporte académico y técnico**

- Un modelo **multiempresa por esquema** con migraciones automáticas por cliente, documentado y probado.
- Un inventario como **historial inmutable** con control de concurrencia optimista.
- Requisitos trazables de extremo a extremo: caso de uso → requerimiento → módulo → prueba.
- Decisiones de arquitectura registradas y verificadas, no solo implementadas.

**Usuarios potenciales**

- Bodegas pequeñas y medianas de reciclaje.
- Asociaciones de recicladores que operan varias bodegas.
- Alcaldías locales y operadores de aseo que necesitan indicadores de aprovechamiento.

*Punto de partida: localidad de Kennedy, Bogotá.*

---

## Diapositiva 26 · Parte 6 de 6: Cierre

*Qué falta y qué se concluye*

---

## Diapositiva 27 · Limitaciones y hoja de ruta

**Estado actual**

Validado con pruebas automatizadas; aún **no está en producción ni con usuarios reales**, no incluye facturación electrónica y los pesos se digitan manualmente.

![Hoja de ruta en tres horizontes: corto, mediano y largo plazo](images/divulgacion/slide27-hoja-de-ruta.png)

| Corto plazo | Mediano plazo | Largo plazo |
|---|---|---|
| Piloto con bodegas de Kennedy | Facturación electrónica DIAN | Clasificación de material con IA |
| Despliegue en la nube | Alertas de merma y por correo | Integración con básculas |
| Integración continua | Tasa de aprovechamiento (definición DANE) | Aplicación móvil |
| Medición de tiempos antes y después | Reportes ambientales | Oferta para alcaldías |

*De prototipo a operación: despliegue, piloto y facturación electrónica son los tres pasos indispensables.*

---

## Diapositiva 28 · Conclusiones

| | |
|---:|---|
| **1** | **El problema es de trazabilidad, no solo de digitalización.** Atar el inventario a cada operación resolvió la desconexión entre lo que entra y lo que sale. |
| **2** | **Pensar en muchas bodegas desde el inicio cambió el producto.** El modelo multiempresa convirtió un sistema local en una plataforma SaaS. |
| **3** | **Documentar y probar las decisiones evitó errores graves.** La revisión encontró pruebas que tocaban la base de producción y un inventario sin control de concurrencia; ambos se corrigieron antes de cualquier uso real. |
| **4** | **El siguiente paso es el terreno.** La calidad está demostrada en el código; el valor se demostrará en el piloto con bodegas reales. |

---

## Diapositiva 29 · Gracias

*Quedamos atentos a sus preguntas.*

**Equipo SICOFAR-K**

- José A. Navarro Parody
- Baldwin J. Palencia Serrano
- Nicolas Cruz Fandiño
- Julian A. Castellanos Pinzón
- Kevin López González

![Logo de la Universidad Central](images/divulgacion/logo-ucentral.png)

![Logo de RecyOps](images/divulgacion/logo-recyops.png)

---

## Diapositiva 30 · Anexos

*Material de respaldo*

*Requerimientos, historias de usuario, modelos UML y decisiones de arquitectura.*

---

## Diapositiva 31 · Requerimientos funcionales

| | | |
|---|---|---:|
| **RF01** | Registro de ingresos de material | Sí |
| **RF02** | Pago y recibo de ingresos | Sí |
| **RF03** | Entregas bajo convenio con estados | Sí |
| **RF04** | Inventario, ajustes, mermas e historial | Sí |
| **RF05** | Tablero y reportes PDF/Excel | Sí |
| **RF06** | Control de acceso por roles | Sí |
| **RF07** | Alertas de stock bajo | Parcial |
| **RF08** | Catálogo de bodegas y materiales | Sí |
| **RF09** | Proveedores y convenios | Sí |
| **RF10** | Tareas del personal | Sí |
| **RF11** | Gestión de trabajadores | Sí |
| **RF12** | Alta de empresas (multiempresa) | Sí |
| **RF13** | Autenticación y recuperación | Sí |
| **RF14** | Consulta de logs y auditoría | Sí |

*Especificación completa, 9 requerimientos no funcionales y 12 reglas de negocio: Anexo I.*

---

## Diapositiva 32 · Historias de usuario (1 de 2)

| Historia | Enunciado | Criterios de aceptación |
|---|---|---|
| **HU-001**<br>UC01 · RF01 | *Como* operario de báscula, *quiero* registrar un ingreso con varias líneas de material, peso bruto y tara, *para* que el peso neto y el total se calculen sin errores de digitación | No se guarda sin bodega destino ni material en cada línea. Peso neto = $\max(0,\ \text{bruto}-\text{tara})$; el servidor recalcula el total. |
| **HU-002**<br>UC02 · RF02 | *Como* administrador, *quiero* registrar el pago de un ingreso y emitir su recibo, *para* que el reciclador pueda verificar lo que se le pagó | Todo ingreso nace por pagar; el pago en efectivo o transferencia lo marca como pagado. El recibo muestra líneas, pesos, precio y total. |
| **HU-003**<br>UC03 · RF03 | *Como* administrador, *quiero* registrar entregas bajo un convenio y seguir su avance hasta el despacho, *para* saber en qué estado está cada lote de material | Convenio, bodega y al menos una línea con peso mayor a cero son obligatorios. Los estados solo avanzan al siguiente; una entrega despachada no se elimina. |
| **HU-004**<br>UC04 · RF04 | *Como* administrador, *quiero* ver el stock de cada material por bodega y registrar ajustes y mermas, *para* conocer las existencias reales | Ingresos y entregas mueven el stock; ajustes y mermas exigen un motivo. El stock nunca queda negativo y cada movimiento queda en el historial. |

---

## Diapositiva 33 · Historias de usuario (2 de 2)

| Historia | Enunciado | Criterios de aceptación |
|---|---|---|
| **HU-005**<br>UC05 · RF05 | *Como* administrador, *quiero* consultar un tablero diario y exportar reportes, *para* tomar decisiones con datos consolidados | Actividad diaria con cantidad, kilogramos y valor de ingresos y entregas. Reportes de entregas, proveedores y bodegas por período, en PDF y Excel. |
| **HU-006**<br>UC06 · RF06, RF11, RF13 | *Como* administrador de la bodega, *quiero* que cada trabajador acceda solo a lo que su rol permite, *para* evitar la manipulación no autorizada de la información | Toda operación exige sesión, salvo el inicio de sesión y la recuperación de contraseña. Una acción no permitida para el rol se rechaza; el operario solo registra ingresos, consulta catálogos y gestiona sus tareas. |
| **HU-007**<br>UC07 · RF07 | *Como* administrador, *quiero* ver un aviso cuando un material esté por debajo del mínimo, *para* reaccionar a tiempo ante faltantes | El inventario se filtra por líneas bajo el mínimo y muestra cuántas hay. Los umbrales los define solo el administrador. *Estado: parcial.* |

*Formato: Como [rol], quiero [acción], para [beneficio]. Criterios completos de cada requerimiento en el Anexo I.*

---

## Diapositiva 34 · Modelo de clases

![Diagrama de clases con Entrega, Tarea, Convenio, IngresoMaterial, LineaEntrega, AvanceTarea, Proveedor, Usuario, LineaInventario, DetalleIngreso, Rol, Bodega, Material, MovimientoInventario y OpcionCatalogo](images/divulgacion/clases.png)

---

## Diapositiva 35 · Componentes y cadena de seguridad

![Diagrama de componentes: cadena de filtros, módulos de dominio y servicios de apoyo hasta PostgreSQL](images/divulgacion/componentes.png)

- Límite de peticiones: 120/min por IP; 10/min en autenticación.
- Tokens ES256 validados contra las llaves públicas de Supabase.
- Reglas por ruta y rol (OPERARIO, ADMIN, SUPERADMIN).
- El nombre de esquema del token se valida para evitar inyección SQL.
- Errores sin trazas de pila hacia el cliente.
- Métricas en un puerto de gestión no público.

---

## Diapositiva 36 · Secuencia del registro de un ingreso

![Diagrama de secuencia del registro de un ingreso, desde el operario hasta PostgreSQL pasando por filtros, controlador y servicios](images/divulgacion/seq-peticion.png)

---

## Diapositiva 37 · Flujo y estados de una entrega

![Diagrama de actividad de una entrega: validación de datos, registro, y acciones del administrador de descargar recibo, eliminar o avanzar estado](images/divulgacion/act-entrega.png)

![Diagrama de estados de una entrega: RECIBIDA, EN_PROCESO, PROCESADA y DESPACHADA, con eliminación y reversión antes del despacho](images/divulgacion/est-entrega.png)

---

## Diapositiva 38 · Decisiones de arquitectura

| | |
|---|---|
| **ADR-001**<br>Flyway por esquema de empresa | Antes, cada cambio de esquema se copiaba a mano a una plantilla; una columna huérfana demostró que ese mecanismo ya había fallado. Ahora, dar de alta una empresa aplica todas las migraciones y cada esquema registra su versión. |
| **ADR-002**<br>Endurecimiento de seguridad y confiabilidad | Siete hallazgos corregidos, entre ellos: pruebas aisladas con Testcontainers, bloqueo optimista en inventario, timeouts en llamadas a Supabase, paginación acotada (máximo 100) y alta de empresas transaccional. |
