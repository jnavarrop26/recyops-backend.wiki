# Grafana y observabilidad en RecyOps

**Tema:** observabilidad

> Este documento explica **para qué sirve** el stack de Prometheus + Grafana en
> `monitoreo/`, cómo se conecta al backend, y qué métricas conviene vigilar dado
> el diseño actual (multi-tenant por esquema, pool de conexiones compartido,
> rate limiting propio). No es un ADR: no hay una decisión en disputa, es una
> guía operativa.

## 1. Por qué existe este stack

RecyOps es un monolito multi-tenant: **todas las empresas comparten el mismo
proceso Java y el mismo pool de conexiones** (`hikari.maximum-pool-size: 10`,
ver `application.yaml`). Eso significa que un problema de una sola empresa —
una consulta lenta, un pico de tráfico, una fuga de conexiones — puede degradar
a todas las demás. Sin métricas, ese tipo de problema solo se nota cuando un
cliente se queja.

Grafana no reemplaza los logs (`logs/recyops-api.log`, `logs/transacciones.log`,
`logs/errores.log` — ver la sección "Logging" del `CLAUDE.md`). Los logs
responden **"¿qué pasó exactamente en esta petición?"**; Grafana responde
**"¿cómo está el sistema ahora mismo, y qué tan raro es lo que estoy viendo
comparado con hace una hora?"**. Son complementarios: cuando un panel muestra
algo anómalo, el siguiente paso es ir a los logs de esa ventana de tiempo.

## 2. Cómo está armado

```
Spring Boot Actuator + Micrometer  →  /actuator/prometheus  →  Prometheus (scrape cada 15s)  →  Grafana (consulta Prometheus)
```

- **La app** expone métricas en formato Prometheus vía `micrometer-registry-prometheus`
  (dependencia en `pom.xml`) en el endpoint `/actuator/prometheus`.
- **Prometheus** (`monitoreo/prometheus.yml`) hace scrape de ese endpoint cada 15
  segundos y lo guarda como series de tiempo.
- **Grafana** (`monitoreo/grafana/provisioning/datasources/prometheus.yml`) arranca
  con Prometheus ya conectado como datasource — no hay que configurarlo a mano.
- Los tres corren vía `monitoreo/docker-compose.yml`; la app corre aparte, en el
  host (`./mvnw spring-boot:run`), no dentro de Docker.

### El puerto de gestión (importante, cambió recientemente)

Desde el endurecimiento de seguridad de julio 2026 (ver
[ADR 002](ADR-002-Endurecimiento-Seguridad.md)), `/actuator/**`
**ya no vive en el puerto 8080** de la app. Vive en un puerto de gestión
separado, sin autenticación, pensado para no exponerse nunca públicamente:

```yaml
# application.yaml
management:
  server:
    port: ${MANAGEMENT_PORT:9091}
```

`monitoreo/prometheus.yml` ya apunta a `host.docker.internal:9091`. Si cambias
`MANAGEMENT_PORT`, actualiza también el `target` en `prometheus.yml` o el scrape
empezará a fallar en silencio (Prometheus solo lo marca como `target down`, no
rompe nada visiblemente hasta que alguien mira el dashboard).

## 3. Flujo de trabajo

### Levantar el stack

```bash
cd monitoreo && docker compose up -d
```

- Prometheus → http://localhost:9090 (útil para probar queries PromQL sueltas
  antes de meterlas en un panel de Grafana)
- Grafana → http://localhost:3000 (`admin` / `recyops`)

La app debe estar corriendo (`./mvnw spring-boot:run`) para que Prometheus tenga
algo que leer. Sin la app arriba, el datasource existe pero los paneles quedan
vacíos — no es un error de Grafana, es que no hay serie que consultar.

### Verificar que el scrape funciona

```bash
curl -s http://localhost:9091/actuator/prometheus | head -20
```

Si eso responde texto plano con líneas `# HELP` / `# TYPE`, la app está
exponiendo correctamente. Luego, en Prometheus (`localhost:9090` → **Status →
Targets**), confirma que `recyops-api` aparece como `UP`.

### Estado actual: sin dashboards ni alertas provisionados

A la fecha de este documento, `monitoreo/grafana/provisioning/` solo tiene el
**datasource** provisionado — no hay dashboards ni reglas de alerta versionadas
en el repo. Cualquier panel que armes en la UI de Grafana se pierde si el
contenedor se recrea sin volumen persistente, salvo que lo exportes como JSON y
lo agregues a `monitoreo/grafana/provisioning/dashboards/`. Si el equipo empieza
a depender de paneles concretos, vale la pena provisionarlos por archivo en vez
de dejarlos solo en la UI.

### Bajar el stack

```bash
cd monitoreo && docker compose down
```

Los datos de Prometheus y Grafana persisten en volúmenes Docker
(`datos-prometheus`, `datos-grafana`) entre reinicios de `up`/`down`; solo se
pierden con `docker compose down -v`.

## 4. Qué métricas vigilar

Ninguna de estas requiere instrumentación adicional: todas las expone
automáticamente `spring-boot-starter-actuator` + `micrometer-registry-prometheus`
en cuanto la dependencia está en el classpath (no hay `@Timed`/`@Counted` ni
`MeterRegistry` custom en el código todavía — son las métricas de fábrica de
Spring Boot).

### Pool de conexiones (la más específica de este proyecto)

Con **10 conexiones compartidas entre todas las empresas**, este es el recurso
más fácil de agotar bajo carga:

| Métrica | Qué mirar |
|---|---|
| `hikaricp_connections_active` | Si se acerca sostenidamente a `hikaricp_connections_max` (10), el pool está saturado |
| `hikaricp_connections_pending` | Peticiones esperando una conexión libre — mayor que 0 de forma sostenida es señal de saturación real, no un pico |
| `hikaricp_connections_timeout_total` | Cada incremento es una petición que falló por no conseguir conexión a tiempo |

Si esto se vuelve un problema recurrente, la config está en
`application.yaml:17` (`hikari.maximum-pool-size`) — pero antes de subir el
número vale la pena confirmar con estas métricas que el cuello de botella es
realmente ahí y no una query lenta reteniendo conexiones.

### Latencia y errores HTTP

| Métrica | Qué mirar |
|---|---|
| `http_server_requests_seconds` (histograma, con tags `uri`, `method`, `status`) | p95/p99 por endpoint; un solo endpoint lento arrastra a todos los tenants |
| `http_server_requests_seconds_count{status="5xx"}` | Cualquier 500 es, por diseño de `ManejadorGlobalExcepciones`, un error no controlado — vale la pena alertar sobre esto, no solo mirarlo |
| `http_server_requests_seconds_count{status="401"}` con picos anómalos | Puede ser un cliente con JWT expirado en loop, o un intento de acceso indebido |

### JVM y proceso

| Métrica | Qué mirar |
|---|---|
| `jvm_memory_used_bytes` / `jvm_memory_max_bytes` (área `G1 Old Gen` en particular) | Presión de memoria sostenida antes de que aparezca un `OutOfMemoryError` |
| `jvm_gc_pause_seconds` | Pausas de GC largas o frecuentes correlacionan con latencia percibida por el cliente |
| `process_cpu_usage` | Uso de CPU sostenido cerca de 1.0 en un solo proceso (esto es un monolito, no hay a dónde escalar horizontalmente sin cambiar arquitectura) |

### Tomcat

| Métrica | Qué mirar |
|---|---|
| `tomcat_threads_busy` vs `tomcat_threads_config_max` | Hilos agotados = peticiones nuevas empiezan a colas o timeouts. Relevante después del fix de timeouts en `RestClient` ([ADR 002](ADR-002-Endurecimiento-Seguridad.md), C4): antes de ese fix, un Supabase Auth colgado podía agotar este pool sin límite |

### Lo que NO está instrumentado todavía (gap conocido)

- **El rate limiter** (`FiltroRateLimit`) solo registra rechazos en el log
  (`log.warn` cuando supera el límite), no expone un contador Prometheus. Para
  saber "cuántas veces se activó el rate limit en la última hora" hoy hay que
  grepear logs, no consultar Grafana.
- **El log transaccional** (`AspectoLogTransaccional`, operaciones de negocio
  como `ENTREGA_REGISTRADA` o `INGRESO_PAGADO`) tampoco emite métricas — vive
  solo en `logs/transacciones.log`. Si en algún momento importa ver "tasa de
  entregas registradas por hora" como gráfico y no como grep, ahí hay que
  agregar un `Counter` de Micrometer explícito en `AspectoLogTransaccional`.

## 5. Referencias

- [ADR 002](ADR-002-Endurecimiento-Seguridad.md) — por qué
  `/actuator/**` vive en un puerto separado sin autenticación de aplicación.
- [ADR 001](ADR-001-Flyway-Migraciones-Multi-tenant.md) — contexto del modelo
  multi-tenant por esquema, relevante para entender por qué el pool de
  conexiones es un recurso compartido crítico.
- `CLAUDE.md`, sección "Observability stack (local)" y "Logging" — comandos y
  convención de logs complementaria a este documento.
