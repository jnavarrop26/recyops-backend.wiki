# Integrar un servicio en Python (u otro lenguaje) con el backend Java

**Tema:** arquitectura / integraciones

> Este documento explica cómo comunicar una parte de la aplicación escrita en
> otro lenguaje (Python es el caso típico: procesamiento de datos, ML, scripts
> científicos) con el backend Spring Boot actual, de forma que el resultado
> termine visible en el frontend Angular. No es una decisión tomada ni un
> cambio implementado — es una guía de referencia con un flujo de ejemplo
> completo para cuando se necesite.

## 1. La idea central

Java y Python no se llaman entre sí en el mismo proceso. La única forma
razonable de comunicarlos es **tratar al servicio Python como un servicio más,
detrás de una red**, igual que RecyOps ya trata a Supabase Auth: el backend
Java no importa código Python, le hace peticiones HTTP.

```
Frontend (Angular)  →  Backend Java (orquestador)  →  Servicio Python  →  Backend Java  →  Frontend
```

El backend Java **sigue siendo el único punto de entrada para el frontend**.
El frontend nunca habla directo con Python — eso evitaría duplicar
autenticación (JWT de Supabase), CORS, multi-tenancy y manejo de errores en
dos sitios. El patrón ya existe en este proyecto: `ClienteSupabaseAdmin`
(`src/main/java/com/recyops/api/usuario/service/ClienteSupabaseAdmin.java`)
es exactamente esto — un `RestClient` inyectado que le habla a un servicio
externo (Supabase GoTrue) y traduce su respuesta a algo que el resto de la
app entiende. Un cliente para un servicio Python se escribe igual.

## 2. Dos patrones, según cuánto tarde el proceso

### 2.1 Síncrono — petición y respuesta en la misma llamada HTTP

El frontend pide algo, Java le pregunta a Python, Python responde en
milisegundos o pocos segundos, Java le contesta al frontend. Una sola
petición HTTP de punta a punta, sin estado intermedio que guardar.

**Úsalo cuando** el proceso Python tarda poco (clasificación de un dato,
un cálculo, una transformación) — algo que quepa cómodo dentro de un timeout
HTTP normal (unos segundos).

### 2.2 Asíncrono — trabajo en segundo plano con estado consultable

El frontend pide algo, Java crea un "trabajo" y responde de inmediato con un
id, Python lo procesa en background (puede tardar minutos), y el frontend
consulta el estado hasta que está listo (polling) o lo recibe empujado
(WebSocket/SSE).

**Úsalo cuando** el proceso tarda demasiado para que valga la pena tener una
petición HTTP abierta esperando (entrenar o correr un modelo pesado, procesar
un archivo grande, un reporte que tarda minutos).

## 3. Qué conviene en RecyOps hoy

Hoy no hay cola de mensajes (RabbitMQ/Redis) ni infraestructura de jobs en el
proyecto — es un monolito Spring con Postgres. Si el proceso en Python es
rápido, **empieza con el patrón síncrono** (sección 4): es el mismo patrón que
`ClienteSupabaseAdmin` ya usa, no agrega infraestructura nueva, y es mucho más
fácil de depurar. Si más adelante el proceso resulta lento, se evoluciona al
asíncrono (sección 5) sin tener que rediseñar el contrato con el frontend —
solo cambia qué hace el backend Java internamente.

## 4. Flujo de ejemplo (síncrono): clasificar un material por foto

Caso de uso ilustrativo, coherente con el dominio del proyecto: al registrar
un ingreso, el operario sube una foto del material y un modelo en Python
(por ejemplo, un clasificador de imágenes con scikit-learn/PyTorch — algo
para lo que el ecosistema Python tiene mucha más herramienta que Java) sugiere
de qué material se trata.

```
┌──────────┐   1. sube foto        ┌────────────────┐   2. POST /clasificar   ┌──────────────────┐
│ Frontend │ ─────────────────────▶│  Backend Java   │ ───────────────────────▶│ Servicio Python   │
│ Angular  │                       │ IngresoController│                        │ FastAPI + modelo  │
│          │◀───────────────────── │ + ClienteClasif- │◀───────────────────────│                   │
└──────────┘  4. { material,       │ icadorMaterial   │  3. { material,        └──────────────────┘
               confianza }         └────────────────┘      confianza }
```

### 4.1 El servicio Python (FastAPI)

Un microservicio HTTP simple, sin conocimiento de multi-tenancy ni de JWT de
Supabase — solo recibe una imagen y devuelve una predicción. La separación de
responsabilidades importa: Python no toca la base de datos de RecyOps ni
decide reglas de negocio, solo hace la parte para la que se lo trajo.

```python
# clasificador-material/app.py
from fastapi import FastAPI, UploadFile, Header, HTTPException
from modelo import clasificar_imagen  # tu modelo entrenado, cargado una vez al arrancar

app = FastAPI()

# Secreto compartido simple: el servicio no está expuesto públicamente
# (igual que /actuator/** en el backend Java — aislamiento de red, no
# autenticación de usuario final), pero un header evita que cualquier
# proceso en la misma red interna lo llame por error.
API_KEY_INTERNA = "valor-en-variable-de-entorno"

@app.post("/clasificar")
async def clasificar(imagen: UploadFile, x_api_key: str = Header(...)):
    if x_api_key != API_KEY_INTERNA:
        raise HTTPException(status_code=401, detail="api key invalida")

    contenido = await imagen.read()
    material, confianza = clasificar_imagen(contenido)
    return {"material": material, "confianza": confianza}
```

### 4.2 El cliente en Java (mismo patrón que `ClienteSupabaseAdmin`)

```java
// src/main/java/com/recyops/api/ingreso/service/ClienteClasificadorMaterial.java
package com.recyops.api.ingreso.service;

import com.recyops.api.ingreso.dtos.RespuestaClasificacionMaterial;
import com.recyops.api.ingreso.excepciones.ErrorClasificadorMaterialException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.RestClientResponseException;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;
import org.springframework.core.io.ByteArrayResource;

@Component
public class ClienteClasificadorMaterial {

    private final RestClient cliente;

    public ClienteClasificadorMaterial(RestClient.Builder restClientBuilder,
            @Value("${recyops.clasificador.url}") String url,
            @Value("${recyops.clasificador.api-key}") String apiKey) {
        this.cliente = restClientBuilder
                .baseUrl(url)
                .defaultHeader("x-api-key", apiKey)
                .build();
    }

    public RespuestaClasificacionMaterial clasificar(MultipartFile imagen) {
        try {
            MultiValueMap<String, Object> form = new LinkedMultiValueMap<>();
            form.add("imagen", new ByteArrayResource(imagen.getBytes()) {
                @Override
                public String getFilename() {
                    return imagen.getOriginalFilename();
                }
            });

            return cliente.post()
                    .uri("/clasificar")
                    .contentType(org.springframework.http.MediaType.MULTIPART_FORM_DATA)
                    .body(form)
                    .retrieve()
                    .body(RespuestaClasificacionMaterial.class);
        } catch (RestClientResponseException | java.io.IOException ex) {
            // Mismo criterio que ClienteSupabaseAdmin: un servicio externo caido
            // no debe tumbar el registro de ingreso, solo la sugerencia.
            throw new ErrorClasificadorMaterialException();
        }
    }
}
```

`recyops.clasificador.url` y `recyops.clasificador.api-key` van en
`application.yaml` con `${VAR}` y se resuelven vía `.env.properties` en local
y variables de entorno en producción — el mismo mecanismo que ya usa
`PropiedadesSupabase`.

### 4.3 El endpoint que expone el frontend

```java
// IngresoController.java — nuevo endpoint junto a los existentes
@PostMapping("/clasificar-material")
public ResponseEntity<RespuestaClasificacionMaterial> clasificarMaterial(
        @RequestParam("imagen") MultipartFile imagen) {
    return ResponseEntity.ok(clienteClasificadorMaterial.clasificar(imagen));
}
```

```java
// RespuestaClasificacionMaterial.java — dtos/
public record RespuestaClasificacionMaterial(String material, double confianza) {}
```

Este endpoint queda protegido por el mismo `SecurityConfig` que el resto de
`/api/**` (requiere JWT válido) — Python nunca ve el JWT del usuario, solo
recibe la imagen. La autorización de "¿puede este usuario clasificar
materiales?" la resuelve Java antes de llamar a Python, no Python.

### 4.4 El frontend (Angular)

```typescript
// src/app/modules/ingresos/ingresosApi.ts
async function clasificarMaterial(imagen: File): Promise<{ material: string; confianza: number }> {
  const formData = new FormData();
  formData.append('imagen', imagen);

  return clienteApi.post('/api/ingresos/clasificar-material', formData);
}
```

```typescript
// en el formulario de ingreso, al seleccionar la foto
const sugerencia = await clasificarMaterial(archivoSeleccionado);
// mostrar sugerencia.material / sugerencia.confianza como valor
// pre-rellenado, editable por el operario antes de guardar
```

El operario ve el material sugerido en el formulario, lo confirma o lo
corrige, y lo que finalmente se guarda en `IngresoMaterial` es la decisión
humana — Python solo sugiere, nunca escribe directo en la base de datos de
RecyOps.

### 4.5 Multi-tenancy: un detalle que no se puede olvidar

`ContextoEmpresa` es un `ThreadLocal` del proceso Java — Python no tiene
acceso a eso ni le importa a qué empresa pertenece la imagen, porque no toca
la base de datos. Si en algún momento un servicio Python **sí** necesitara
saber la empresa (por ejemplo, para aplicar un modelo distinto por cliente),
hay que pasarle `empresa_schema` explícitamente en el payload — nunca asumir
que Python puede inferirlo del JWT o de algún estado compartido, porque no
hay estado compartido entre los dos procesos.

### 4.6 Despliegue local

```yaml
# docker-compose adicional, o agregado a monitoreo/docker-compose.yml
services:
  clasificador-material:
    build: ./clasificador-material
    ports:
      - "8500:8000"
    environment:
      - API_KEY_INTERNA=${CLASIFICADOR_API_KEY}
```

Y en `.env.properties` del backend:

```properties
RECYOPS_CLASIFICADOR_URL=http://localhost:8500
RECYOPS_CLASIFICADOR_API_KEY=mismo-valor-que-arriba
```

En producción, igual que con Supabase: el servicio Python no se expone
públicamente, solo el backend Java le habla por red interna.

## 5. Si el proceso es lento: evolucionar a asíncrono

Mismo ejemplo, pero asumiendo que clasificar tarda 2 minutos en vez de 200ms.

```
1. Frontend → POST /api/ingresos/clasificar-material
2. Java crea una fila en `trabajo_clasificacion` (estado=PENDIENTE) y responde
   de inmediato: { "trabajoId": "..." }
3. Un worker Python hace polling de una cola/tabla, toma el trabajo, lo
   procesa, y al terminar le hace PUT al backend Java:
   PUT /api/ingresos/clasificaciones/{trabajoId}  { material, confianza }
   (autenticado con el mismo header de api key interna — nunca con el JWT
   del usuario, ese request no lo origina un usuario)
4. Java actualiza la fila a estado=COMPLETADO
5. El frontend, mientras tanto, hace polling cada 2-3s a
   GET /api/ingresos/clasificaciones/{trabajoId}
   (o el backend empuja el resultado por WebSocket/SSE si ya hay uno)
```

La diferencia clave frente al síncrono: el contrato con el frontend cambia de
"una respuesta" a "un id + una consulta de estado", así que conviene decidir
esto **antes** de construir el formulario del frontend, no después.

## 6. Checklist al agregar un nuevo servicio en otro lenguaje

- [ ] ¿El proceso tarda lo suficiente para justificar asíncrono, o alcanza con síncrono?
- [ ] El servicio nuevo nunca lo llama el frontend directo — siempre pasa por el backend Java.
- [ ] El backend Java sigue siendo dueño de la autorización (JWT/rol) y de la escritura en la base de datos multi-tenant.
- [ ] Si el servicio necesita contexto de empresa, se le pasa explícito en el payload — no hay `ThreadLocal` compartido entre procesos.
- [ ] Autenticación servicio-a-servicio con un secreto propio (header api-key, o mTLS si el caso lo amerita) — no reutilizar el JWT de usuario.
- [ ] El cliente Java sigue el patrón de `ClienteSupabaseAdmin`: `RestClient` inyectado, timeouts heredados de `spring.http.client.*`, y una excepción propia (`extends ExcepcionRecyOps`) si el servicio externo falla o no responde.
- [ ] El servicio nuevo no se expone públicamente — aislamiento de red, igual que `/actuator/**` (ver `docs/doc-003_grafana-observabilidad.md`).

## 7. Referencias

- `src/main/java/com/recyops/api/usuario/service/ClienteSupabaseAdmin.java` — el
  patrón de cliente HTTP que ya existe en el proyecto y en el que se basa este documento.
- `CLAUDE.md`, sección "Módulo structure" y "Exception handling" — convenciones
  a seguir si esto se llega a implementar de verdad.
- [ADR 002](ADR-002-Endurecimiento-Seguridad.md) — timeouts
  de `RestClient` y el criterio de aislamiento de red usado para `/actuator/**`,
  aplicable igual a un servicio interno como este.
