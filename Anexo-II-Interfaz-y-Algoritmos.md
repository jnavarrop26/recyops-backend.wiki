# Anexo II · Interfaz, estados, algoritmos y recursos

## 2.2.7. Interfaz

El backend expone una API REST en el puerto 8080 bajo el prefijo `/api`. Salvo `/api/auth/**`, todas las rutas exigen un JWT válido en el encabezado `Authorization: Bearer`. Los listados paginados reciben `page` (≥ 0) y `size` (entre 1 y 100, por defecto 20).

**Cuadro 10:** Recursos de la API REST

| **Ruta base** | **Operaciones** | **Rol** |
|---|---|---|
| `/api/auth` | `POST` login, refresh, recuperar, restablecer | Público |
| `/api/platform/empresas` | `POST` provisionar empresa | SUPERADMIN |
| `/api/admin/usuarios`, `/api/roles` | Listar, registrar, editar y activar o inactivar trabajadores; listar roles | ADMIN |
| `/api/admin/logs` | Consultar logs general, de transacciones o de errores | ADMIN |
| `/api/bodegas` | Listar (cualquier usuario); detalle, usuarios, crear, editar, cambiar estado | Autenticado / ADMIN |
| `/api/materiales` | Listar, categorías, resinas, colores (cualquier usuario); crear, editar, activar | Autenticado / ADMIN |
| `/api/proveedores` | Listar, crear, editar, cambiar estado, entregas del proveedor | ADMIN |
| `/api/convenios` | Listar con filtros, detalle, crear, editar, cambiar estado | ADMIN |
| `/api/entregas` | Listar con filtros, detalle, registrar, avanzar estado, eliminar, recibo PDF | ADMIN |
| `/api/ingresos` | Registrar y consultar por UUID (cualquier usuario); listar por fechas, detalle, pago, estado y paso (ADMIN) | Autenticado / ADMIN |
| `/api/inventario` | Listar por bodega, detalle, movimientos, crear línea, umbrales, ajuste, merma | ADMIN |
| `/api/tareas` | Listar, crear, editar, eliminar (ADMIN); mis tareas, cambiar estado, avances (reglas en el servicio) | Autenticado / ADMIN |
| `/api/dashboard` | Resumen y actividad diaria | Autenticado |

Los errores siguen una estructura única (`ErrorApi`) con `timestamp`, `status`, `error`, `mensaje` y `ruta`; las trazas de pila van al archivo `errores.log` y nunca a la respuesta. La Tabla 11 resume los códigos de estado.

**Cuadro 11:** Códigos de estado HTTP

| **Código** | **Situación** |
|---|---|
| 200 / 201 / 204 | Consulta, creación o eliminación exitosa |
| 400 | Validación de DTO o parámetros, regla de negocio violada, transición de estado inválida, stock insuficiente |
| 401 | JWT ausente, inválido o expirado; credenciales inválidas; usuario sin empresa asignada |
| 403 | Rol insuficiente o tarea ajena |
| 404 | Recurso no encontrado |
| 409 | Duplicados (usuario, empresa, línea de inventario) o conflicto de concurrencia optimista |
| 429 | Límite de peticiones excedido |
| 500 / 502 | Error interno o error de Supabase Auth |

## 2.2.8. Dinámica de Estados

Las entidades con ciclo de vida se modelan con enumeraciones. Dos de ellas tienen una máquina de estados estricta implementada con el método `siguiente()`; el resto admite cambios libres por parte del administrador.

**Entregas.** Pasan por `RECIBIDA`, `EN_PROCESO`, `PROCESADA` y `DESPACHADA`, solo hacia el estado siguiente. El registro suma stock y el despacho lo resta. Una entrega despachada no se puede eliminar.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> RECIBIDA : registrar / +stock
    RECIBIDA --> EN_PROCESO
    EN_PROCESO --> PROCESADA
    PROCESADA --> DESPACHADA : −stock
    RECIBIDA --> [*] : eliminar / reversión
    EN_PROCESO --> [*] : eliminar / reversión
    PROCESADA --> [*] : eliminar / reversión
    DESPACHADA --> [*]
```

*Figura 21: Estados de una entrega*

**Tareas.** Siguen `PENDIENTE` → `EN_PROGRESO` → `COMPLETADA` → `REVISION`, y pueden quedar en `CANCELADA`. El operario solo avanza un paso sobre sus propias tareas y no puede pasarlas a revisión; solo registra avances mientras la tarea está en progreso. Solo se eliminan tareas en revisión.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDIENTE
    PENDIENTE --> EN_PROGRESO
    EN_PROGRESO --> COMPLETADA
    COMPLETADA --> REVISION : solo ADMIN
    PENDIENTE --> CANCELADA : ADMIN
    EN_PROGRESO --> CANCELADA : ADMIN
    REVISION --> [*] : eliminar (ADMIN)
```

*Figura 22: Estados de una tarea*

**Cuadro 12:** Estados del resto de entidades

| **Entidad** | **Estados** | **Regla** |
|---|---|---|
| Ingreso | `POR_CLASIFICAR`, `EN_BODEGA`, `DESPACHADO`, `RECHAZADO` | Cambio libre (ADMIN) |
| Pago de ingreso | `POR_PAGAR`, `PAGADO`; método `EFECTIVO` o `TRANSFERENCIA` | Rechaza repetir el pago con el mismo método |
| Convenio | `ACTIVO`, `INACTIVO`, `VENCIDO`, `SUSPENDIDO` | Cambio libre; fecha fin no anterior a la de inicio |
| Bodega | `ACTIVA`, `INACTIVA`, `MANTENIMIENTO` | Cambio libre |
| Proveedor | `ACTIVO`, `INACTIVO`, `BLOQUEADO` | Cambio libre |
| Usuario | `ACTIVO`, `INACTIVO` | Inactivar bloquea al usuario en Supabase; reactivar lo desbloquea |
| Material | `activo` (booleano) | Alternar |

## 2.2.9. Algoritmos

**Cálculo de un ingreso.** Para cada línea, el peso neto es $\max(0,\ \text{bruto} - \text{tara})$ y el subtotal es $\text{neto} \times \text{precio}$, donde el precio es el enviado por el usuario o, en su defecto, el precio base del material; si no hay ninguno, se rechaza la operación. El servidor recalcula el peso neto total y el total como la suma de las líneas y descarta los valores del cliente:

$$
\text{total} = \sum_{i=1}^{n} \max(0,\ b_i - t_i)\cdot p_i
$$

Después de guardar, cada línea genera una entrada de inventario en la bodega destino dentro de la misma transacción.

**Movimientos de inventario.** La entrada busca la línea (bodega, material) y la crea con umbrales en cero si no existe; luego suma la cantidad. La salida y la merma exigen que la cantidad no supere el stock. El ajuste fija el stock en un valor no negativo con motivo obligatorio. Cada operación guarda un movimiento con la cantidad anterior y la nueva. Al hacer *flush*, Hibernate agrega `version = ?` a la actualización; si otra transacción cambió la línea, se lanza un conflicto que la API traduce a 409.

**Entregas.** El total en kilogramos es la suma de las líneas. Cada línea suma stock al registrar, resta stock al pasar a `DESPACHADA` y, si se elimina una entrega no despachada, resta stock como reversión.

**Limitación de tasa.** Una ventana fija de un minuto por IP, con contadores atómicos en un mapa concurrente: 120 peticiones por minuto a `/api/**` y 10 por minuto a los endpoints de autenticación. Al superar el límite responde 429. Las ventanas vencidas se limpian cuando el mapa supera 20 000 claves. `X-Forwarded-For` solo se considera si se configura que hay un proxy de confianza.

**Resolución de empresa.** Tras autenticar, el filtro lee `app_metadata.empresa_schema`, lo valida contra `^[a-z][a-z0-9_]{0,62}$` para impedir inyección SQL a través del claim y lo guarda en el `ThreadLocal` y en el MDC. En modo estricto, un usuario sin empresa recibe 401. Al tomar una conexión se ejecuta `SET search_path` con ese esquema, y al liberarla se restablece a `public`. El `ThreadLocal` se limpia en `finally`.

**Migración por esquema.** Al arrancar, `MigradorEsquemas` migra primero `public` y luego cada esquema registrado en `public.empresas` (más el esquema por defecto si existe), con un `DataSource` propio y `baselineOnMigrate` en la versión 1.

**Registro de trabajador.** Verifica que username y email sean únicos; crea el usuario en Supabase con el rol y el esquema de la empresa del administrador en `app_metadata`; genera una contraseña temporal de 12 caracteres con `SecureRandom` si no se indica una; y guarda el perfil local. Si el guardado local falla, elimina el usuario de Supabase.

**Tablero.** El resumen cuenta bodegas (totales y activas), proveedores, entregas del día y líneas de inventario por debajo del mínimo. La actividad agrupa por día, en los últimos $n$ días, el número, los kilogramos y el valor de los ingresos y el número y los kilogramos de las entregas.

## 2.2.10. Recursos

**Cuadro 13:** Recursos técnicos

| **Recurso** | **Configuración** |
|---|---|
| Base de datos | PostgreSQL en Supabase a través del pooler en modo sesión; HikariCP con máximo 10 conexiones y mínimo 2 inactivas. `ddl-auto=none` y `open-in-view=false` |
| Credenciales | Por variables de entorno o `.env.properties` (fuera del control de versiones); nunca en el código |
| Identidad | Supabase Auth: JWKS para validar ES256, llave anónima para login y llave *service role* solo para la API de administración |
| Clientes HTTP | `RestClient` con timeout de conexión de 3 s y de lectura de 10 s |
| Puertos | 8080 para la API; 9091 para Actuator (salud, métricas, Prometheus), aislado por red |
| Logs | Log4j2 asíncrono con tres archivos rotativos en `logs/` (`recyops-api.log`, `transacciones.log`, `errores.log`), rotados por tiempo y a los 20 MB; cada línea incluye usuario y empresa |
| Observabilidad | Prometheus y Grafana en Docker Compose (`monitoreo/`); métricas etiquetadas con `application=recyops-api` |
| Pruebas | 27 clases unitarias (controladores con `@WebMvcTest` y servicios con Mockito) y pruebas de integración con Testcontainers (`postgres:17-alpine`); JaCoCo para cobertura |
| Propiedades propias | `recyops.cors.origenes-permitidos`, `recyops.rate-limit.*`, `recyops.auth.max-intentos-por-minuto`, `recyops.migraciones.al-arrancar`, `recyops.esquema-estricto` |

---

[← Anterior](Anexo-II-Dependencias-e-Informacion.md) · [Índice del anexo](Anexo-II-Diseno-del-Sistema.md) · [Siguiente →](Anexo-II-Arquitectura.md)
