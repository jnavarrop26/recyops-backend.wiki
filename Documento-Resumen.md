# Resumen

Las bodegas de reciclaje de la localidad de Kennedy, en Bogotá, registran el ingreso, la clasificación y la liquidación del material de forma manual, lo que produce errores de cálculo, pérdida de información y desconfianza entre recicladores, proveedores y bodegas. El proyecto SICOFAR-K aborda este problema con el diseño y la implementación de RecyOps, una plataforma web ofrecida como servicio (SaaS) que digitaliza el pesaje y registro de ingresos, su pago y recibo, el inventario por bodega y material, las entregas bajo convenios comerciales, las tareas del personal y los reportes operativos. La plataforma es multiempresa: cada cliente opera con sus datos aislados en un esquema propio de PostgreSQL, con autenticación delegada en Supabase y migraciones versionadas con Flyway. El desarrollo siguió el Proceso Unificado de Rational (RUP), con requisitos especificados bajo IEEE 830 y decisiones de arquitectura registradas como ADR. El backend, construido con Java 21 y Spring Boot, cuenta con 373 pruebas automatizadas, unitarias y de integración sobre una base de datos real en contenedores, con una cobertura de líneas en la capa de servicio superior al 93 %. Como resultado, RecyOps 0.1.0 implementa trece de los catorce requerimientos funcionales especificados y deja definidos como trabajo futuro la facturación electrónica, las notificaciones y la integración con básculas.

## Abstract

Recycling warehouses in the Kennedy district of Bogotá record incoming material, sorting and payments by hand, which leads to calculation errors, lost information and mistrust between waste pickers, suppliers and warehouses. The SICOFAR-K project addresses this problem through the design and implementation of RecyOps, a web platform offered as Software as a Service (SaaS) that digitizes weighing and intake records, payments and receipts, inventory per warehouse and material, deliveries under commercial agreements, staff tasks and operational reports. The platform is multi-tenant: each customer works with its data isolated in its own PostgreSQL schema, with authentication delegated to Supabase and versioned Flyway migrations. Development followed the Rational Unified Process (RUP), with requirements specified under IEEE 830 and architecture decisions recorded as ADRs. The Java 21 and Spring Boot backend has 373 automated unit and integration tests, and service-layer line coverage above 93 %. RecyOps 0.1.0 implements thirteen of the fourteen specified functional requirements, and leaves electronic invoicing, notifications and scale integration as future work.

**Palabras clave:** SICOFAR-K, RecyOps, reciclaje, bodegas de reciclaje, SaaS, multiempresa, trazabilidad, inventario, Spring Boot, economía circular.

## Agradecimientos

Los autores agradecen al programa de Ingeniería de Sistemas de la Universidad Central por los recursos bibliográficos y el acompañamiento académico durante el desarrollo del proyecto SICOFAR-K, y al personal de la bodega de reciclaje REMAREK por compartir la información sobre su operación que sirvió de base para los requerimientos de RecyOps.

---

Anterior: [Documento principal](Documento-Principal.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Introducción](Documento-Introduccion.md)
