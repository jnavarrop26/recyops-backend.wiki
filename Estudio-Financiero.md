# Estudio financiero (proyecciones)

> Proyecciones a precios constantes de 2026, en pesos colombianos (COP), como indica el libro [recyops-consolidado.xlsx](archivos/recyops-consolidado.xlsx). Los valores son proyecciones, no valores reales. Cifras redondeadas al peso.

**RecyOps - Síntesis de requerimientos y estados financieros.** Operación con 1 persona. Cifras en pesos colombianos, precios constantes de 2026. Los valores son proyecciones, no valores reales.

Modelo financiero de RecyOps con **operación de 1 persona** y horizonte 2027-2029. Corresponde al libro de cálculo consolidado; sus páginas son:

| Página | Hojas del libro |
|:---|:---|
| [Estudio financiero](Estudio-Financiero.md) (esta página) | Resumen |
| [Requerimientos](Estudio-Financiero-Requerimientos.md) | Definición de requerimientos, Detalle de equipos, Nube, Servicios, Capacidad y personal |
| [Supuestos](Estudio-Financiero-Supuestos.md) | Supuestos |
| [Presupuestos](Estudio-Financiero-Presupuestos.md) | Presupuestos |
| [Estados financieros](Estudio-Financiero-Estados.md) | Estado de resultados, Flujo de caja, Balance general |

Leyenda del libro original: verde = vínculo a otra hoja; negro = fórmula. Los datos se editan en la hoja Supuestos (azul con fondo amarillo).

## Tamaño del proyecto e inversión

| Concepto | Valor |
|:---|---:|
| Personas equivalentes (FTE) | 1 |
| Capacidad máxima de clientes | 25 |
| Cantidad de equipos | 6 |
| Costo mensual del fundador | \$5.229.630 |
| Costo mensual operativo (depreciación, nube y servicios; sin nómina) | \$843.200 |
| Inversión en equipos | \$7.520.800 |
| Inversión diferida | \$4.590.000 |
| Imprevistos | \$605.540 |
| Capital de trabajo | \$21.627.620 |
| **Inversión inicial total** | **\$34.343.960** |
| Aporte inicial del fundador | \$34.343.960 |
| Crédito bancario | \$0 |

## Resultados proyectados

| Concepto | 2027 | 2028 | 2029 |
|:---|---:|---:|---:|
| Demanda proyectada (clientes) | 15 | 35 | 65 |
| Clientes atendidos al cierre | 15 | 25 | 25 |
| Demanda no atendida | 0 | 10 | 40 |
| Uso de la capacidad | 60 % | 100 % | 100 % |
| Ingresos operacionales | \$99.600.000 | \$224.350.000 | \$263.250.000 |
| Utilidad bruta | \$49.077.708 | \$173.732.708 | \$213.722.708 |
| EBITDA | \$11.887.986 | \$129.100.401 | \$166.769.627 |
| Margen EBITDA | 11,9 % | 57,5 % | 63,4 % |
| **Utilidad (pérdida) neta** | **\$6.679.927** | **\$83.058.575** | **\$109.817.186** |
| Margen neto | 6,7 % | 37,0 % | 41,7 % |
| Flujo de operación | \$9.773.242 | \$116.595.585 | \$123.333.422 |
| Aportes de capital de los socios | \$0 | \$0 | \$0 |
| **Caja al cierre** | **\$32.006.401** | **\$148.601.986** | **\$271.935.408** |
| Total activos | \$50.139.031 | \$174.852.279 | \$299.149.198 |
| Total pasivos | \$9.115.144 | \$50.769.817 | \$65.249.550 |
| Total patrimonio | \$41.023.887 | \$124.082.462 | \$233.899.648 |

## Controles de coherencia

| Control | Requerimientos | Modelo financiero | Estado |
|:---|---:|---:|---:|
| Inversión en equipos | \$7.520.800 | \$7.520.800 | OK |
| Nube y CI/CD mensual | \$333.200 | \$333.200 | OK |
| Servicios y coworking mensual | \$396.653 | \$396.653 | OK |
| Clientes atendidos 2027-2029 (suma) | 65 | 65 | OK |
| Costo anual del fundador | \$62.755.560 | \$62.755.560 | OK |
| Balance 2027: activos vs. pasivos + patrimonio | \$50.139.031 | \$50.139.031 | OK |
| Balance 2028: activos vs. pasivos + patrimonio | \$174.852.279 | \$174.852.279 | OK |
| Balance 2029: activos vs. pasivos + patrimonio | \$299.149.198 | \$299.149.198 | OK |

## Origen de la información

| Origen | Tratamiento |
|:---|---:|
| Supuestos, Presupuestos, Estado de resultados, Flujo de caja, Balance general (Estados_financieros_RecyOps_1persona.xlsx) | Copiadas sin cambios en datos ni fórmulas. |
| Definición de requerimientos, Detalle de equipos, Nube, Servicios, Capacidad y personal (Definicion_requerimientos_RecyOps_5anios_backup.xlsx) | Base: es la versión con más años. Los datos que repetía de Supuestos (precios, cantidades, vidas útiles, TRM, tarifas, salario, capacidad y demanda 2026-2029) ahora son vínculos a esa hoja. |
| Definicion_requerimientos_RecyOps.xlsx | No se copió aparte: es idéntico al backup, salvo que no incluye los años 2030 y 2031 en Capacidad y personal. |


## Diferencias entre el estudio técnico y este libro

> Nota: el [estudio técnico](Estudio-Tecnico.md) dimensiona una empresa de 5 a 14 empleados con oficina de 70 m²; este libro modela la operación de 1 persona desde casa. Los dos documentos no coinciden en las cifras de abajo. Se conservan ambas, sin elegir una.

| Concepto | Estudio técnico | Libro financiero |
|:---|---:|---:|
| Personal (año 1) | 5 empleados + contador | 1 fundador + contador |
| Horizonte | 2027-2031 | 2027-2029 |
| Capacidad | 40 clientes por FTE; 40 a 160 instalada | 25 clientes (máximo) |
| Clientes 2028 / 2029 | 35 / 65 atendidos | 25 / 25 atendidos (demanda 35 / 65) |
| Inversión inicial total | \$191.996.891 | \$34.343.960 |
| Inversión en equipos | \$58.804.500 (\$57.774.500 sin instalación) | \$7.520.800 |
| Inversión fija | \$61.344.500 | \$7.520.800 |
| Inversión diferida | \$17.710.000 | \$4.590.000 |
| Imprevistos | \$3.952.725 | \$605.540 |
| Capital de trabajo | \$108.989.666 | \$21.627.620 |
| Ampliaciones 2028-2031 | \$97.490.274 | \$0 (2027-2029) |
| Costo anual de operación, año 1 | \$442.013.645 | \$87.712.014 (costo del servicio + gastos) |
| Nube (COP/mes con IVA) | \$716.856 (US\$150,60 + IVA; DigitalOcean, Supabase, Cloudflare) | \$333.200 (US\$70 + IVA; Render, Supabase, Vercel) |
| Base de datos Supabase | Plan Pro con cómputo Small | Plan Pro con cómputo Micro |
| Repositorios y CI | GitHub Team, 3 usuarios, 3.000 min | GitHub Free, 2.000 min |
| IDE | IntelliJ Ultimate (\$476.000/mes) | Community / VS Code (\$0) |
| Facturación propia | Alegra o Siigo (\$160.000/mes) | Facturador gratuito DIAN (\$0) |
| Honorarios del contador | \$1.200.000/mes | \$600.000/mes |
| Asesoría jurídica | \$2.500.000 | \$1.500.000 |
| SG-SST (diseño) | \$1.500.000 | \$800.000 |
| Oficina | \$2.998.800 + \$350.000/mes | Coworking por horas \$100.000/mes (en Presupuestos: fila «Arriendo y administración de la oficina») |
| Costo mensual del desarrollador full-stack / fundador | \$5.229.706 | \$5.229.630 (factor 38,35 % redondeado) |
| Viajes por cliente nuevo | Al menos 2 visitas; 67,5 viajes en 2027 | 3 por cliente nuevo; 60 viajes en 2027 |
| Capacitación | Presencial (la remota «no basta») | Remota o en coworking |


---

[Requerimientos](Estudio-Financiero-Requerimientos.md) · [Supuestos](Estudio-Financiero-Supuestos.md) · [Presupuestos](Estudio-Financiero-Presupuestos.md) · [Estados financieros](Estudio-Financiero-Estados.md) · [Estudio técnico](Estudio-Tecnico.md)
