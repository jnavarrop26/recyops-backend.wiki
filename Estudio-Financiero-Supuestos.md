# Estudio financiero: supuestos

> Proyecciones a precios constantes de 2026, en pesos colombianos (COP), como indica el libro [recyops-consolidado.xlsx](archivos/recyops-consolidado.xlsx). Los valores son proyecciones, no valores reales. Cifras redondeadas al peso.

Supuestos del modelo financiero - RecyOps operado por 1 persona

Leyenda del libro original: texto azul con fondo amarillo = dato editable; texto negro = fórmula.

## Identificación

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| Razón social | RecyOps S.A.S. (proyecto SICOFAR-K) |  |
| NIT | Por asignar |  |

## Planes y tarifas (sin IVA)

| Plan | Mezcla de clientes | Tarifa mensual | Implementación (cobro único) |
|:---|---:|---:|---:|
| Básico | 50 % | \$590.000 | \$800.000 |
| Profesional | 35 % | \$850.000 | \$1.500.000 |
| Empresarial | 15 % | \$1.900.000 | \$3.000.000 |
| Promedio ponderado | 100 % | \$877.500 | \$1.375.000 |

*Nota.* Tarifas: propuesta aprobada por el equipo (Básico ajustado a \$590.000). Mezcla: Tabla de planes del estudio técnico.

## Tasas, políticas y parámetros

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| Mercadeo y ventas (% de ingresos) | 5 % | Propuesta pendiente de validar: el estudio técnico excluye costos de mercadeo. |
| ICA Bogotá (tarifa sobre ingresos) | 0,966 % | Supuesto 9,66 por mil (actividades de software). Verificar tarifa vigente del CIIU 6201. |
| Impuesto de renta | 35 % | Tarifa general art. 240 E.T. Pérdidas fiscales compensables (art. 147 E.T.). |
| Seguro todo riesgo (% de PP&E bruto) | 1,2 % | Estudio técnico, tabla de costos de operación. |
| Rendimiento de la caja (E.A.) | 3 % | Supuesto: cuenta de ahorros / CDT sobre la caja al inicio del año. |
| Caja mínima (meses de costos y gastos) | 1 | Política financiera: si la caja cae por debajo, los socios aportan capital. |
| Días de cartera (cuentas por cobrar) | 30 | Política: facturación mensual con pago a 30 días. |
| Días de pago a proveedores | 30 | Política: pago a 30 días. |
| Vida útil de las ampliaciones (años) | 5 | Mayoría equipo de cómputo (art. 137 E.T.). |
| Inversión inicial financiada con deuda | 0 % | Supuesto: el fundador financia con recursos propios; cambie el % si toma un crédito. |
| Tasa del crédito (E.A.) | 17 % | Supuesto de mercado 2026; verificar con la entidad financiera. |
| Plazo del crédito (años, abono constante a capital) | 5 | Supuesto. |

## Fundador: única persona del proyecto (desarrollo, soporte, ventas y mantenimiento)

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| Salario mensual del fundador | \$3.780.000 | Salario del desarrollador full-stack del estudio técnico (Indeed 2026). |
| Factor prestacional + seguridad social | 38,35 % | Prestaciones 21,83 % + seguridad social y parafiscales 16,52 % (estudio técnico, salud/ICBF/SENA exonerados). |
| Tiempo dedicado a operación técnica | 70 % | Supuesto: 70 % desarrollo, soporte y mantenimiento; 30 % administración y ventas. |
| Honorarios del contador (mensual) | \$600.000 | Supuesto: contador externo para una S.A.S. micro. |
| Capacidad máxima de clientes que atiende 1 persona | 25 | Supuesto: el estudio técnico usa 40 clientes por FTE de soporte; aquí la misma persona también desarrolla y vende. |

## Infraestructura en la nube y CI/CD (USD/mes, precios de lista oct-2026)

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| TRM (COP por USD) | \$4.000 | Supuesto del estudio técnico. |
| IVA servicios digitales del exterior | 19 % | Art. 437 E.T. |
| Render - backend Spring Boot (instancia 1 CPU, 2 GB RAM) | US\$25 | render.com/pricing. Spring Boot necesita más de 512 MB, por eso no se usa Starter. |
| Render - workspace Hobby | US\$0 | Hobby \$0 (orientado a proyectos personales); Pro cuesta US\$25 si se requiere. |
| Supabase Pro - PostgreSQL + Auth (cómputo Micro incluido, backups diarios) | US\$25 | supabase.com/pricing: US\$25 con US\$10 de crédito de cómputo. |
| Vercel Pro - frontend | US\$20 | vercel.com/pricing: Hobby no permite uso comercial. |
| GitHub Free - repositorios y Actions CI/CD (2.000 min/mes) | US\$0 | github.com/pricing. Team cuesta US\$4/usuario con 3.000 min. |
| Entorno de pruebas (Render free + Supabase free) | US\$0 | Planes gratuitos para staging. |
| Monitoreo de disponibilidad (UptimeRobot free) | US\$0 | Plan gratuito. |
| Total nube y CI/CD (COP/mes con IVA) | \$333.200 |  |

## Otros servicios y gastos (COP/mes)

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| Google Workspace (1 usuario, US\$7 con IVA) | \$33.320 | 7 x 4.000 x 1,19. |
| Internet y energía (proporción del trabajo en casa) | \$150.000 | Supuesto: 50 % del servicio del hogar. |
| Telefonía móvil | \$60.000 | Estudio técnico. |
| Dominio .co y certificados TLS | \$10.833 | \$130.000 al año; TLS gratis (Let's Encrypt / Vercel). |
| Antivirus para el portátil | \$12.500 | \$150.000 al año. |
| Papelería | \$30.000 | Supuesto. |
| IDE (IntelliJ Community / VS Code) | \$0 | Herramientas gratuitas. |
| Facturación electrónica (facturador gratuito DIAN) | \$0 | Supuesto. |
| Total otros servicios (mensual) | \$296.653 |  |
| Coworking por horas para reuniones y capacitaciones (mensual) | \$100.000 | Supuesto: no hay oficina; se trabaja desde casa. |
| Costo por viaje a una bodega | \$32.000 | Estudio técnico. |
| Viajes por cliente nuevo (demo, alta, capacitación) | 3 | Supuesto. |
| Viajes de soporte por cliente al año | 2 | Supuesto. |
| Material de capacitación por cliente nuevo | \$45.000 | Estudio técnico. |
| Exámenes médicos periódicos (anual) | \$70.000 | Estudio técnico. |
| Mantenimiento de equipos (% anual) | 4 % | Estudio técnico. |

## Inversión inicial (equipo mínimo para 1 persona)

| Equipo | Cantidad | Precio unitario con IVA | Vida útil (años) | Costo total | Depreciación anual |
|:---|---:|---:|---:|---:|---:|
| Portátil de desarrollo (Core i7/Ryzen 7, 32 GB, SSD 1 TB) | 1 | \$4.998.000 | 5 | \$4.998.000 | \$999.600 |
| Monitor 24 pulgadas | 1 | \$666.400 | 5 | \$666.400 | \$133.280 |
| Kit teclado y mouse ergonómico | 1 | \$190.400 | 5 | \$190.400 | \$38.080 |
| Diadema con micrófono | 1 | \$226.100 | 5 | \$226.100 | \$45.220 |
| Silla ergonómica | 1 | \$821.100 | 10 | \$821.100 | \$82.110 |
| Escritorio 1,20 m | 1 | \$618.800 | 10 | \$618.800 | \$61.880 |
| **Total equipo (precios del estudio técnico)** |  |  |  | **\$7.520.800** | **\$1.360.170** |

### Inversión diferida, capital de trabajo e inversión total

| Concepto | Valor | Fuente / observación |
|:---|---:|---:|
| Constitución S.A.S. y matrícula mercantil | \$900.000 | Estudio técnico. |
| Registro de la marca RecyOps (SIC, clase 42) | \$1.300.000 | Estudio técnico. |
| Asesoría jurídica: contrato SaaS y política de datos | \$1.500.000 | Supuesto reducido. |
| SG-SST con estándares mínimos (hasta 10 trabajadores) | \$800.000 | Res. 0312 de 2019; supuesto. |
| Examen médico de ingreso | \$90.000 | Supuesto. |
| Inversión diferida | \$4.590.000 |  |
| Años de amortización de los diferidos | 5 | Supuesto. |
| Imprevistos (5 % de fija + diferida) | \$605.540 |  |
| Capital de trabajo (90 días de costos y gastos del año 1) | \$21.627.620 |  |
| **Inversión inicial total** | **\$34.343.960** |  |
| Crédito bancario | \$0 |  |
| Aporte inicial del fundador | \$34.343.960 |  |

## Demanda y costos por año

| Concepto | Apertura 2026 | 2027 | 2028 | 2029 |
|:---|---:|---:|---:|---:|
| Demanda proyectada del estudio (clientes al cierre) | 0 | 15 | 35 | 65 |
| Clientes atendidos al cierre (limitado por la capacidad) | 0 | 15 | 25 | 25 |
| Altas del año (clientes nuevos) |  | 15 | 10 | 0 |
| Clientes promedio del año |  | 7,5 | 20 | 25 |
| Fundador - parte operativa (costo del servicio) |  | \$43.928.892 | \$43.928.892 | \$43.928.892 |
| Mano de obra indirecta |  | \$0 | \$0 | \$0 |
| Fundador - parte administrativa y comercial |  | \$18.826.668 | \$18.826.668 | \$18.826.668 |
| Honorarios del contador |  | \$7.200.000 | \$7.200.000 | \$7.200.000 |
| Coworking por horas (no hay oficina) |  | \$1.200.000 | \$1.200.000 | \$1.200.000 |
| Sucursal |  | \$0 | \$0 | \$0 |
| Mantenimiento de equipos |  | \$300.832 | \$300.832 | \$300.832 |
| Otros servicios (Workspace, internet, celular, dominio...) |  | \$3.559.836 | \$3.559.836 | \$3.559.836 |
| Nube y CI/CD (Render, Supabase, Vercel, GitHub) |  | \$3.998.400 | \$3.998.400 | \$3.998.400 |
| Transporte a clientes |  | \$1.920.000 | \$2.240.000 | \$1.600.000 |
| Material de capacitación |  | \$675.000 | \$450.000 | \$0 |
| Dotación (no aplica: salario > 2 SMMLV) |  | \$0 | \$0 | \$0 |
| Exámenes médicos periódicos |  | \$70.000 | \$70.000 | \$70.000 |
| Cesantías e intereses por pagar al cierre |  | \$4.232.088 | \$4.232.088 | \$4.232.088 |
| Ampliaciones: propiedad, planta y equipo |  | \$0 | \$0 | \$0 |
| Ampliaciones: intangibles |  | \$0 | \$0 | \$0 |
| Otros gastos no recurrentes |  | \$0 | \$0 | \$0 |

*Fuentes:* estudio técnico SICOFAR-K (demanda, salarios, precios de equipos) y precios de lista de Render, Supabase, Vercel y GitHub consultados en octubre de 2026. Elaboración propia.

---

[Estudio financiero](Estudio-Financiero.md) · [Requerimientos](Estudio-Financiero-Requerimientos.md) · [Presupuestos](Estudio-Financiero-Presupuestos.md) · [Estados financieros](Estudio-Financiero-Estados.md)
