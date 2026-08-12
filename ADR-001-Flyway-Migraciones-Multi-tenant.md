# ADR 001 — Flyway para las migraciones multi-tenant

- **Estado:** aceptado
- **Fecha:** 2026-07-28
- **Afecta a:** `db/migration/**`, `MigradorEsquemas`, `PlataformaServiceImpl`, `application.yaml`, `pom.xml`

## Contexto

RecyOps aísla a cada empresa en su propio esquema de Postgres (ver
[Multi-tenant y esquema Supabase](Multi-tenant-Esquema-Supabase.md)). Hasta ahora los cambios de
esquema se manejaban con **dos artefactos paralelos que había que mantener
sincronizados a mano**:

| Artefacto | Quién lo ejecutaba | Sobre qué |
|---|---|---|
| `esquema_empresa.psql` (plantilla DDL) | `PlataformaServiceImpl` por JDBC, y `psql` a mano | Empresas **nuevas** |
| `migracion_00N_*.psql` | Solo `psql` a mano, uno por esquema | Empresas **existentes** |

No había herramienta de migraciones; `ddl-auto` estaba (y sigue) en `none`.

### El problema no era la comodidad, era la corrección

El provisionamiento por API (`POST /api/platform/empresas`) ejecutaba
**únicamente la plantilla**, nunca las migraciones. Cada cambio de esquema exigía
copiarlo a mano a la plantilla; si alguien lo olvidaba, toda empresa creada a
partir de ese momento nacía con el esquema incompleto y nada lo detectaba.

Al auditar el estado real se confirmó que el mecanismo **ya había fallado**:

```
empresa_demo.avances_tarea.revisado  →  existe en la base viva
                                        NO está en ninguna migración
                                        NO está en ninguna plantilla
                                        NO lo usa el código Java
```

Una columna agregada a mano por el SQL Editor de Supabase, abandonada, invisible
para el repositorio. Ese es el modo de fallo que justifica el cambio.

Problemas secundarios del mecanismo anterior:

- `PlataformaServiceImpl.ejecutarDdlEsquema` troceaba el DDL con
  `sql.split(";")`. Funcionaba solo porque la plantilla no tenía funciones ni
  literales con `;`; se habría roto con el primer `$$ ... $$`.
- La plantilla tenía que permanecer libre de metacomandos psql porque Java la
  leía por JDBC, mientras que las migraciones sí los usaban. Dos dialectos.
- Nada registraba qué esquema estaba en qué versión.

## Decisión

Adoptar **Flyway Community**, con la autoconfiguración de Spring Boot
**desactivada** (`spring.flyway.enabled=false`) y un componente propio,
`MigradorEsquemas`, que la ejecuta una vez por esquema.

### Criterios que guiaron la decisión

| Criterio | Peso | Resultado |
|---|---|---|
| **Eliminar la sincronización manual plantilla ↔ migraciones** | Decisivo | Flyway lo elimina por construcción: provisionar = correr todas las migraciones |
| **Trazabilidad de versión por empresa** | Alto | `flyway_schema_history` dentro de cada esquema |
| **No reejecutar DDL sobre datos vivos** | Alto | `baselineOnMigrate` marca los esquemas preexistentes en V1 |
| **Un solo dialecto SQL** | Medio | SQL plano; se van los `\if`, `\set` y `:"esquema"` |
| **Costo de conversión** | Medio | Mínimo *ahora*: 1 solo esquema tenant y 9 migraciones. Crece con cada cliente |
| **Piezas móviles añadidas** | En contra | Dos juegos de migraciones y un componente propio |

El criterio de **momento** fue determinante: con un único esquema tenant, la
conversión es una baseline. Con veinte clientes, es un proyecto.

### Por qué no la autoconfiguración de Spring Boot

Migra **un** esquema, el de la conexión. Aquí hacen falta N+1 corridas (una por
empresa más `public`), cada una con su propio historial. Es incompatible de raíz,
no una cuestión de afinar propiedades.

### Por qué Flyway usa un DataSource propio y no el pool de la aplicación

Flyway cambia el `search_path` de su conexión. Si esa conexión volviera al pool
de Hikari, otra petición podría heredar el `search_path` de una empresa ajena.
Como este diseño no usa RLS, el `search_path` **es** el mecanismo de aislamiento:
una fuga ahí es una fuga de datos entre clientes. El costo (conexiones extra,
breves, en arranque y provisionamiento) es despreciable frente a ese riesgo.

### Por qué `V1` es la plantilla completa y no las 9 migraciones reconstruidas

Se verificó empíricamente que la plantilla reproducía el estado vivo: se aplicó a
un esquema desechable y se comparó contra `empresa_demo` vía catálogo
(`information_schema.columns`, `pg_indexes`, `pg_constraint`).

Resultado: **131 de 132 columnas, los 20 índices y las 59 constraints idénticos**.
La única diferencia fue la columna huérfana `revisado`. Con eso, `V1` = plantilla
consolidada es correcto y evita nueve migraciones incrementales inútiles.

## Consecuencias

### A favor

- Provisionar una empresa aplica **base + todas las migraciones**. La clase de bug
  que produjo `revisado` deja de ser posible por esta vía.
- Cada esquema declara su versión; el drift se vuelve detectable.
- Las migraciones nuevas son un archivo `V2__*.sql`. Sin tocar plantillas, sin
  aplicar nada a mano, sin metacomandos.
- `PlataformaServiceImpl` pierde el parser de SQL casero.

### En contra / a vigilar

- **Dos juegos de migraciones**: `plataforma` (sobre `public`) y `tenant`.
- **Arranque más lento** conforme crezcan los clientes: las migraciones corren en
  serie en `@PostConstruct`. Si molesta, apagar con
  `RECYOPS_MIGRAR_AL_ARRANCAR=false` y moverlas a un job de despliegue.
- **`CREATE INDEX CONCURRENTLY`** necesita `-- flyway:executeInTransaction=false`
  en su archivo; a volúmenes reales es obligatorio para no bloquear escrituras.
- **Las migraciones aplicadas son inmutables**: editar un `V*.sql` ya aplicado
  rompe la validación de checksum. Los cambios van siempre en un archivo nuevo.
- **`public.empresas` no es autoritativo**: `empresa_demo` existe sin estar
  registrado. `MigradorEsquemas` compensa incluyendo el esquema por defecto, pero
  conviene registrar las empresas de verdad.

## Alternativas descartadas

| Alternativa | Por qué no |
|---|---|
| **Liquibase** | Más capaz (rollback, changelogs XML/YAML), pero el proyecto ya escribe SQL plano y no necesita abstracción de motor. Flyway es menos ceremonia para el mismo resultado. |
| **Automatizar los `.psql` actuales** con un script que aplique lo pendiente a todos los esquemas | Reimplementa Flyway peor: habría que inventar el registro de versión, el orden y la idempotencia. No arregla que el provisionamiento use la plantilla. |
| **`ddl-auto: update`** | Hibernate no versiona, no borra, no maneja datos y decide por su cuenta. Incompatible con multi-tenancy por esquema y con cualquier auditoría. |
| **Solo migraciones per-tenant, `public` a mano** | Dejaba un rincón manual justo en la tabla que enumera a los clientes. |

## Verificación realizada

1. Arranque del contexto → `public` y `empresa_demo` baselineados en V1.
2. Test temporal que provisiona un esquema desechable vía
   `MigradorEsquemas.migrarEsquemaEmpresa()` y compara columnas e índices contra
   `empresa_demo`: **verde**. Esquema de prueba eliminado.
3. Confirmado que no quedan esquemas `zz_*` residuales.

## Pendiente

La columna huérfana `avances_tarea.revisado` sigue en `empresa_demo`. Es
inofensiva (0 filas, sin uso en el código), pero mantiene a ese esquema
divergente de V1. Resolverla requiere un `V2__eliminar_columna_revisado.sql` con
`drop column if exists` — decisión pendiente del equipo, porque es DDL
destructivo sobre una base viva.
