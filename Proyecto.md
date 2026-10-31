# El proyecto RecyOps

**RecyOps** es el producto del proyecto académico **SICOFAR-K** (Universidad Central, Ingeniería de Sistemas, Práctica de Ingeniería V): una plataforma web SaaS para la gestión operativa de bodegas de reciclaje, con punto de partida en la localidad de Kennedy, Bogotá.

## El problema

Las bodegas de reciclaje tienen dificultad para **registrar, liquidar y controlar** el material que reciben, porque sus procesos son manuales y desconectados: el peso se anota en un cuaderno, el precio se calcula a mano y nadie puede verificar al día siguiente cuánto entró, cuánto se pagó ni dónde está el material. Las alternativas no encajan: Excel no valida ni integra procesos, los ERP industriales son costosos y el software vertical existente está pensado para chatarra y otros mercados.

## La propuesta

RecyOps permite registrar, liquidar y trazar cada kilo de material, desde la báscula hasta el despacho, en una plataforma web multiempresa que no requiere instalación.

| Pilar | Qué significa |
|---|---|
| Cálculo en el servidor | Peso neto, subtotales y total se calculan en el backend; se ignora lo que envía el cliente. |
| Trazabilidad automática | Cada ingreso y cada entrega mueven el inventario y dejan un movimiento inmutable. |
| Multiempresa | Cada empresa opera en su propio esquema de PostgreSQL, aislada de las demás. |

## Qué hace hoy (versión 0.1.0)

- Ingresos con pesaje, pago y recibo.
- Inventario por bodega alimentado por ingresos y entregas, con ajustes, mermas e historial.
- Entregas bajo convenio con flujo de estados hasta el despacho.
- Catálogos de bodegas, materiales y proveedores.
- Tareas del equipo y gestión de trabajadores.
- Tablero diario y reportes en PDF y Excel.
- Alta de empresas nuevas (multiempresa).

Ver [Requerimientos](Requerimientos.md) para el estado de cada requerimiento y [Historias de usuario](Historias-de-Usuario.md) para el enunciado de cada caso de uso.

## Estado y límites conocidos

- Validado con pruebas automatizadas (unitarias y de integración con PostgreSQL real); **aún no está en producción ni con usuarios reales**.
- No incluye facturación electrónica DIAN; el recibo de ingreso no es una factura.
- Los pesos se digitan manualmente (no hay integración con básculas).
- Alertas: solo stock bajo en pantalla; las alertas de merma y por correo están fuera de alcance.

## Repositorios y wikis

| Parte | Repositorio | Wiki |
|---|---|---|
| Backend (API REST, Spring Boot) | [jnavarrop26/recyops-backend](https://github.com/jnavarrop26/recyops-backend) | esta wiki |
| Frontend (SPA, React) | [jnavarrop26/recyops](https://github.com/jnavarrop26/recyops) | [wiki del frontend](https://github.com/jnavarrop26/recyops/wiki) |

## Equipo

José A. Navarro Parody · Baldwin J. Palencia Serrano · Nicolas Cruz Fandiño · Julian A. Castellanos Pinzón · Kevin López González.
Docente: Germán Niño Tovar.
