# Estudio financiero: requerimientos, equipos, nube, servicios y capacidad

> Proyecciones a precios constantes de 2026, en pesos colombianos (COP), como indica el libro [recyops-consolidado.xlsx](archivos/recyops-consolidado.xlsx). Los valores son proyecciones, no valores reales. Cifras redondeadas al peso.

## Definición de requerimientos

Determinación del tamaño del proyecto - Plataforma RecyOps operada por 1 persona (SICOFAR-K, año 1: 2027)

| Inversión en equipos | Cantidad de equipos | Operarios requeridos | Costo mensual operativo |
|:---|---:|---:|---:|
| \$7.520.800 | 6 | 1 | \$843.200 |

| Etapa del proceso | Equipo / herramienta / servicio | Capacidad (unidad de medida) | Cantidad | Proveedor | Precio unitario (con IVA) | Disponibilidad de entrega | Mano de obra (personas equivalentes) | Costo mensual (COP) | Costo total (COP) |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Desarrollo, soporte y mantenimiento | Portátil de desarrollo, monitor 24 pulgadas y kit ergonómico (1 puesto) | 1 persona; hasta 25 clientes atendidos | 3 | Ktronix, Lenovo Store | \$4.998.000 + \$666.400 + \$190.400 | 3-8 días | 0,7 | \$97.580 | \$5.854.800 |
| Administración, ventas y demostraciones | Diadema USB con micrófono (demos, altas y soporte remotos) | 15 altas en 2027; 10 en 2028 | 1 | Alkosto, Ktronix | \$226.100 | 1-3 días | 0,3 | \$3.768 | \$226.100 |
| Capacitación y reuniones presenciales | Coworking por horas (sala de reuniones) | Reserva por horas según demanda | - | Coworkings de Bogotá | \$100.000 al mes | Inmediata | 0 | \$100.000 | - |
| Puesto de trabajo (en casa) | Escritorio 1,20 m y silla ergonómica | 1 persona/puesto | 2 | Fabricantes de mobiliario | \$618.800 + \$821.100 | 8-15 días | 0 | \$11.999 | \$1.439.900 |
| Operación y alojamiento en la nube | Render (backend), Supabase Pro (BD + Auth + backups), Vercel Pro (frontend), GitHub Actions (CI/CD) | Render 1 CPU/2 GB; hasta 25 clientes; 2.000 min CI/mes | - | Render, Supabase, Vercel, GitHub | US\$70 + IVA al mes | Inmediata | 0 | \$333.200 | - |
| Comunicaciones y servicios de apoyo | Google Workspace, internet y energía, telefonía móvil, dominio, antivirus y papelería | 1 usuario; 50 % del servicio del hogar | - | Google, operador local, registrador .co | \$296.653 al mes | Inmediata | 0 | \$296.653 | - |
|  |  | **Total** | **6** |  |  | **Total** | **1** | **\$843.200** | **\$7.520.800** |

*Nota.* Nota. Costo total = inversión de adquisición con IVA (sin instalación); coincide con la inversión fija de Supuestos!E74. Costo mensual = depreciación mensual de los equipos (costo total / vida útil en meses) o, para nube y servicios, la tarifa mensual con IVA.

Mano de obra = personas equivalentes de tiempo completo: una sola persona (el fundador) reparte su tiempo 70 % operación técnica y 30 % administración y ventas (Supuestos!B32). Su costo se detalla en la hoja 'Capacidad y personal' y no se incluye en el costo mensual operativo.

Tamaño del proyecto: 1 persona atiende como máximo 25 clientes (Supuestos!B34). No se requieren oficina, sala de capacitación, NAS ni báscula de QA: se trabaja desde casa, las capacitaciones son remotas o en coworking, los respaldos los hace Supabase y las pruebas corren en GitHub Actions.

Leyenda: texto azul = datos de entrada editables; texto verde = vínculo a otra hoja; texto negro = fórmulas. Fuente: hoja Supuestos de este libro y estudio técnico SICOFAR-K. Elaboración propia.

## Detalle de equipos por etapa

Detalle de equipos por etapa - operación con 1 persona (precios con IVA 19 %)

| Etapa del proceso | Equipo | Cantidad | Precio unitario sin IVA (COP) | Precio unitario con IVA (COP) | Costo total (COP) | Vida útil (años) | Costo mensual - depreciación (COP) | Fuente del precio sin IVA |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|
| Desarrollo, soporte y mantenimiento | Portátil de desarrollo (Core i7/Ryzen 7, 32 GB, SSD 1 TB) | 1 | \$4.200.000 | \$4.998.000 | \$4.998.000 | 5 | \$83.300 | Supuestos!A68:D68 (precio con IVA / 1,19). |
| Desarrollo, soporte y mantenimiento | Monitor de 24 pulgadas FHD IPS | 1 | \$560.000 | \$666.400 | \$666.400 | 5 | \$11.107 | Supuestos!A69:D69 (precio con IVA / 1,19). |
| Desarrollo, soporte y mantenimiento | Kit teclado y mouse ergonómico | 1 | \$160.000 | \$190.400 | \$190.400 | 5 | \$3.173 | Supuestos!A70:D70 (precio con IVA / 1,19). |
| Administración, ventas y demostraciones | Diadema USB con micrófono (demos, altas y soporte remotos) | 1 | \$190.000 | \$226.100 | \$226.100 | 5 | \$3.768 | Supuestos!A71:D71 (precio con IVA / 1,19). |
| Puesto de trabajo (en casa) | Escritorio 1,20 x 0,60 m | 1 | \$520.000 | \$618.800 | \$618.800 | 10 | \$5.157 | Supuestos!A73:D73 (precio con IVA / 1,19). |
| Puesto de trabajo (en casa) | Silla ergonómica | 1 | \$690.000 | \$821.100 | \$821.100 | 10 | \$6.842 | Supuestos!A72:D72 (precio con IVA / 1,19). |
| **Total** |  | **6** |  |  | **\$7.520.800** |  | **\$113.348** |  |

IVA: 19 % (hoja Supuestos (IVA 19 %).).

*Nota.* Fuente: hoja Supuestos, filas 68-74 (inversión inicial, equipo mínimo para 1 persona), cuyos precios con IVA provienen del estudio técnico SICOFAR-K. Vida útil según art. 137 E.T. (cómputo 5 años; muebles 10 años). Depreciación lineal sin valor residual. El total debe coincidir con Supuestos!E74 (\$7.520.800).

## Infraestructura en la nube y CI/CD

Infraestructura en la nube y CI/CD - operación con 1 persona

| Parámetro | Valor | Fuente |
|:---|---:|---:|
| TRM (COP por USD) | \$4.000 | Supuestos!B37. |
| IVA servicios digitales del exterior | 19 % | Supuestos!B38 (art. 437 E.T.). |

| Entorno | Componente | Especificación | USD/mes | COP/mes | Fuente |
|:---|---:|---:|---:|---:|---:|
| Producción | Render - backend Spring Boot (Docker) | Instancia de 1 CPU y 2 GB RAM | US\$25 | \$100.000 | Supuestos!B39. |
| Producción | Render - workspace | Plan Hobby | US\$0 | \$0 | Supuestos!B40. |
| Producción | Supabase Pro - PostgreSQL + Auth | Cómputo Micro incluido, backups diarios | US\$25 | \$100.000 | Supuestos!B41. |
| Producción | Vercel Pro - frontend | Plan Pro (Hobby no permite uso comercial) | US\$20 | \$80.000 | Supuestos!B42. |
| Todos | GitHub Free - repositorios y Actions CI/CD | 2.000 min/mes de CI (pruebas automatizadas) | US\$0 | \$0 | Supuestos!B43. |
| Pruebas (staging) | Render free + Supabase free | Planes gratuitos | US\$0 | \$0 | Supuestos!B44. |
| Producción | Monitoreo de disponibilidad | UptimeRobot plan gratuito | US\$0 | \$0 | Supuestos!B45. |
| Subtotal sin IVA |  |  | US\$70 | \$280.000 |  |
| IVA 19 % |  |  | US\$13,30 | \$53.200 |  |
| **Total mensual** |  |  | **US\$83,30** | **\$333.200** |  |

*Nota.* Fuente: hoja Supuestos, filas 36-46 (precios de lista Render, Supabase, Vercel y GitHub, oct-2026). El total debe coincidir con Supuestos!B46 (\$333.200/mes). Los respaldos los cubre Supabase Pro (backups diarios); no se requiere NAS local.

## Servicios mensuales de apoyo

Servicios mensuales de apoyo - operación con 1 persona

| Etapa del proceso | Servicio | Base de cálculo | COP/mes | Fuente |
|:---|---:|---:|---:|---:|
| Comunicaciones y servicios de apoyo | Google Workspace (1 usuario) | US\$7 x 4.000 x 1,19 | \$33.320 | Supuestos!B49. |
| Comunicaciones y servicios de apoyo | Internet y energía | 50 % del servicio del hogar | \$150.000 | Supuestos!B50. |
| Comunicaciones y servicios de apoyo | Telefonía móvil | Plan mensual | \$60.000 | Supuestos!B51. |
| Comunicaciones y servicios de apoyo | Dominio .co y certificados TLS | \$130.000 al año / 12; TLS gratuito | \$10.833 | Supuestos!B52. |
| Comunicaciones y servicios de apoyo | Antivirus para el portátil | \$150.000 al año / 12 | \$12.500 | Supuestos!B53. |
| Comunicaciones y servicios de apoyo | Papelería | Consumo mensual | \$30.000 | Supuestos!B54. |
| Comunicaciones y servicios de apoyo | IDE (IntelliJ Community / VS Code) | Herramienta gratuita | \$0 | Supuestos!B55. |
| Comunicaciones y servicios de apoyo | Facturación electrónica | Facturador gratuito DIAN | \$0 | Supuestos!B56. |
| Capacitación y reuniones presenciales | Coworking por horas (sala de reuniones) | No hay oficina; se reserva por horas | \$100.000 | Supuestos!B58. |
| **Total** |  |  | **\$396.653** |  |

*Nota.* Fuente: hoja Supuestos, filas 48-58. Comunicaciones = Supuestos!B57 (\$296.653/mes); coworking = Supuestos!B58 (\$100.000/mes).

## Capacidad y personal

Tamaño del proyecto: capacidad y personal (1 persona)

| Parámetro | Valor | Fuente |
|:---|---:|---:|
| Personas en el proyecto (fundador) | 1 | Supuestos!A29: única persona del proyecto |
| Salario mensual del fundador | \$3.780.000 | Supuestos!B30 |
| Factor prestacional + seguridad social | 38,35 % | Supuestos!B31 |
| Tiempo dedicado a operación técnica | 70 % | Supuestos!B32 |
| Capacidad máxima de clientes que atiende 1 persona | 25 | Supuestos!B34 |
| Costo mensual total del fundador | \$5.229.630 | Salario x (1 + factor) |
| FTE operación técnica (desarrollo, soporte, mantenimiento) | 0,7 | Personas x % operativo |
| FTE administración y ventas | 0,3 | Personas x (1 - % operativo) |
| Costo mensual mano de obra - operación técnica | \$3.660.741 | Supuestos!D95 / 12 |
| Costo mensual mano de obra - administración y ventas | \$1.568.889 | Supuestos!D97 / 12 |

| Clientes al cierre | Apertura 2026 | 2027 | 2028 | 2029 | 2030 | 2031 |
|:---|---:|---:|---:|---:|---:|---:|
| Demanda proyectada (estudio técnico) | 0 | 15 | 35 | 65 | 100 | 140 |
| Clientes atendidos (limitado por la capacidad) | 0 | 15 | 25 | 25 | 25 | 25 |
| Altas del año (clientes nuevos) |  | 15 | 10 | 0 | 0 | 0 |
| Demanda no atendida |  | 0 | 10 | 40 | 75 | 115 |
| Uso de la capacidad |  | 60 % | 100 % | 100 % | 100 % | 100 % |

> Nota: la demanda de 2030 y 2031 (100 y 140 clientes) está digitada en esta hoja, sin vínculo con la hoja Supuestos (que llega hasta 2029), y queda fuera del horizonte de los estados financieros (2029). Comentario del libro: «Dato de la versión a 5 años de los requerimientos. La hoja Supuestos actual llega hasta 2029, por lo que no tiene vínculo.»

Las demás celdas de demanda se vinculan a Supuestos (fila 91).

La capacidad de 1 persona (25 clientes) define el tamaño del proyecto: desde 2028 la demanda supera la capacidad y no se atiende el excedente. Fuente: hoja Supuestos, filas 29-34 y 90-94.

Los años 2030 y 2031 (demanda digitada aquí) solo muestran la capacidad; los estados financieros llegan hasta 2029.

---

[Estudio financiero](Estudio-Financiero.md) · [Supuestos](Estudio-Financiero-Supuestos.md) · [Presupuestos](Estudio-Financiero-Presupuestos.md) · [Estados financieros](Estudio-Financiero-Estados.md)
