# Puesta en marcha local

Cómo levantar RecyOps completo en una máquina de desarrollo: backend, frontend y, opcionalmente, el monitoreo.

## Requisitos

| Herramienta | Para qué |
|---|---|
| Java 21 | Backend (el repo trae Maven Wrapper, no hace falta instalar Maven) |
| Bun | Frontend |
| Docker | Pruebas de integración (Testcontainers) y monitoreo |
| Proyecto de Supabase | Base de datos PostgreSQL y autenticación |

## 1. Backend — [recyops-backend](https://github.com/jnavarrop26/recyops-backend)

```bash
cp .env.example .env.properties   # completar con las credenciales de Supabase
./mvnw spring-boot:run            # API en http://localhost:8080
```

- La app lee `.env.properties` en desarrollo; en producción todo sale de variables de entorno.
- Las migraciones de Flyway se aplican solas a cada esquema de empresa al arrancar (ver [ADR-001](ADR-001-Flyway-Migraciones-Multi-tenant.md)).
- En desarrollo, un JWT sin `empresa_schema` usa `empresa_demo`; en producción (`recyops.esquema-estricto=true`) se rechaza.

Pruebas:

```bash
./mvnw test     # unitarias, rápidas, sin Docker
./mvnw verify   # + integración con PostgreSQL real (necesita Docker)
```

## 2. Frontend — [recyops](https://github.com/jnavarrop26/recyops)

```bash
bun install
bun run dev        # http://localhost:5173, con proxy /api → localhost:8080
bun run typecheck  # chequeo de tipos
bun run build      # build de producción
```

`VITE_API_URL` cambia la URL base de la API (por defecto `/api`).

## 3. Monitoreo (opcional)

Con la API corriendo:

```bash
cd monitoreo && docker compose up -d
```

- Prometheus: http://localhost:9090 — el target `recyops-api` debe estar **UP**.
- Grafana: http://localhost:3000 (usuario `admin`, clave `recyops`).

Las métricas salen del puerto de gestión **9091** (`/actuator/prometheus`), no del 8080. Detalle en [Observabilidad](Observabilidad-Grafana-Prometheus.md).

## Problemas frecuentes

| Síntoma | Causa probable |
|---|---|
| El frontend muestra errores de red | La API no está corriendo en el puerto 8080. |
| Prometheus marca el target como DOWN | La API no está arriba, o el firewall bloquea el 9091 desde la red de Docker. |
| 401 en todas las peticiones | El token expiró y el refresco falló: cerrar sesión y volver a entrar. |
| `./mvnw verify` falla al iniciar | Docker no está corriendo (Testcontainers lo necesita). |
