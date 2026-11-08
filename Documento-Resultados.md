# Resultados

El resultado principal del proyecto SICOFAR-K es **RecyOps 0.1.0**, una plataforma SaaS multiempresa funcional para la gestión operativa de bodegas de reciclaje. Los resultados se presentan frente a cada objetivo específico.

## Requerimientos (Objetivo 1)

Se elaboró la ERS bajo IEEE 830 (Anexo I) con 14 requerimientos funcionales, 9 no funcionales y 12 reglas de negocio, cada uno con criterios de aceptación verificables. De los 14 requerimientos funcionales, **13 están implementados** y uno, las alertas (RF07), está implementado de forma parcial: RecyOps alerta en pantalla sobre el stock bajo el mínimo, pero no genera alertas de merma ni envía notificaciones.

## Arquitectura (Objetivo 2)

El diseño quedó documentado en el Anexo II con diagramas de contexto, componentes, paquetes, clases, actividad, secuencia y estados, y dos registros de decisión de arquitectura. La arquitectura resultante es un monolito modular organizado por dominio, con 14 módulos que repiten la misma estructura interna, y un modelo multiempresa con un esquema de base de datos por cliente.

## Implementación (Objetivo 3)

RecyOps implementa los módulos de ingresos, inventario, entregas, convenios, catálogos, tareas, trabajadores, tablero, reportes, logs y alta de empresas. La Tabla 8 resume sus dimensiones.

**Tabla 8.** *Dimensiones de RecyOps 0.1.0 (backend)*

| Elemento | Cantidad |
|---|---:|
| Módulos | 14 |
| Controladores REST | 14 |
| Servicios (interfaz e implementación) | 13 |
| Entidades JPA | 15 |
| Repositorios | 13 |
| DTOs | 49 |
| Excepciones de negocio | 26 |
| Migraciones de base de datos por empresa | 7 |
| Registros de decisión de arquitectura | 2 |

## Calidad (Objetivo 4)

El backend cuenta con 373 pruebas automatizadas, todas en verde. La cobertura de la capa de servicio, medida con JaCoCo, supera el umbral de 70 % definido en RNF08 en todas las clases (Tabla 9). Las pruebas de integración confirman sobre una base de datos real que una empresa no puede ver los datos de otra, que es el requisito más crítico de una plataforma multiempresa (RNF05).

**Tabla 9.** *Cobertura de la capa de servicio (JaCoCo)*

| Clase | Instrucciones | Líneas | Ramas |
|---|---:|---:|---:|
| `InventarioServiceImpl` | 100,0 % | 100,0 % | 100,0 % |
| `EntregaServiceImpl` | 100,0 % | 100,0 % | 100,0 % |
| `DashboardServiceImpl` | 100,0 % | 100,0 % | 100,0 % |
| `TareaServiceImpl` | 100,0 % | 100,0 % | 96,2 % |
| `UsuarioServiceImpl` | 100,0 % | 100,0 % | 95,0 % |
| `IngresoServiceImpl` | 99,0 % | 100,0 % | 89,3 % |
| `ConvenioServiceImpl` | 97,8 % | 100,0 % | 100,0 % |
| `MaterialServiceImpl` | 96,4 % | 100,0 % | 25,0 % |
| `PlataformaServiceImpl` | 95,9 % | 93,9 % | 85,0 % |
| `LogServiceImpl` | 95,2 % | 93,7 % | 81,8 % |
| `AuthServiceImpl` | 94,2 % | 97,1 % | 81,2 % |
| `ProveedorServiceImpl` | 100,0 % | 100,0 % | 75,0 % |
| `BodegaServiceImpl` | 100,0 % | 100,0 % | — |

*Nota.* `BodegaServiceImpl` no tiene ramas condicionales, por lo que su cobertura de ramas no aplica.

La revisión de código registrada en ADR-002 identificó siete hallazgos, tres críticos y cuatro altos — entre ellos, pruebas que se conectaban a la base de datos real y un inventario sin control de concurrencia —, y los siete fueron corregidos (Equipo SICOFAR-K, 2026b).

---

Anterior: [Desarrollo](Documento-Desarrollo.md) · [Índice](Documento-Principal.md) · [Referencias](Documento-Referencias.md) · Siguiente: [Discusión](Documento-Discusion.md)
