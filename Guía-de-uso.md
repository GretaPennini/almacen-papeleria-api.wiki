Esta guía explica cómo consumir la API del almacén de papelería desde el navegador, con `curl` y con Postman, y qué hacer si algo falla.

> **Antes de empezar:** la API debe estar en marcha. Por defecto escucha en `http://localhost:8080`. Las instrucciones de arranque están en el [README](../blob/main/README.md).

## Resumen de endpoints

| Método | Ruta                        | Qué hace                                        |
|--------|-----------------------------|-------------------------------------------------|
| GET    | `/api/articulos`            | Devuelve el catálogo completo.                  |
| GET    | `/api/articulos/{id}/basico`| Devuelve id, nombre y stock de un artículo.     |

El detalle de cada uno está en la página [[Endpoints]].

---

## 1. Desde el navegador

Como las dos peticiones son `GET`, basta con escribir la URL en la barra de direcciones:

- Catálogo completo: <http://localhost:8080/api/articulos>
- Datos básicos del artículo 1: <http://localhost:8080/api/articulos/1/basico>
- Artículo agotado (el 3): <http://localhost:8080/api/articulos/3/basico>

El navegador mostrará el JSON. En Firefox se ve formateado; en Chrome o Edge aparece como texto plano.

## 2. Con curl

Abre una terminal y ejecuta:

```bash
# Catálogo completo
curl http://localhost:8080/api/articulos

# Artículo que existe
curl http://localhost:8080/api/articulos/1/basico

# Artículo agotado
curl http://localhost:8080/api/articulos/3/basico

# Artículo que no existe (para ver el código de estado)
curl -i http://localhost:8080/api/articulos/99/basico
```

Para ver también el **código de estado HTTP** y las cabeceras, añade `-i`. Para mostrar solo el código:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/api/articulos/99/basico
```

### Respuestas esperadas

**`GET /api/articulos/1/basico`** → `200 OK`

```json
{"id":1,"nombre":"Boligrafo azul","stock":500}
```

**`GET /api/articulos/3/basico`** → `200 OK` (artículo agotado)

```json
{"id":3,"nombre":"Grapadora metalica","stock":0,"mensaje":"Agotado"}
```

**`GET /api/articulos/99/basico`** → `404 Not Found` (el artículo no existe)

## 3. Con Postman

1. Abre Postman y pulsa **New → HTTP Request**.
2. Selecciona el método **GET**.
3. Escribe la URL, por ejemplo `http://localhost:8080/api/articulos`.
4. Pulsa **Send**.
5. En la parte inferior verás:
   - **Body**: el JSON devuelto (pestaña *Pretty* para verlo formateado).
   - **Status**: el código de estado (`200 OK`, `404 Not Found`...).

**Consejo:** crea una *Collection* llamada «Almacén papelería» y guarda en ella las cuatro peticiones de ejemplo (catálogo, artículo existente, artículo agotado y artículo inexistente). Así puedes repetir las pruebas con un clic.

---

## Códigos de estado

| Código            | Significado                                   | Cuándo ocurre                                   |
|-------------------|-----------------------------------------------|-------------------------------------------------|
| `200 OK`          | Petición correcta.                            | El catálogo o el artículo existen.              |
| `404 Not Found`   | El recurso no existe.                         | Se pide un `id` que no está en la base de datos.|
| `400 Bad Request` | La petición no es válida.                     | El `id` no es un número (`/api/articulos/abc/basico`). |
| `500 Internal Server Error` | Error interno del servidor.         | Fallo en la aplicación o en la base de datos.   |

## Errores frecuentes

### `curl: (7) Failed to connect to localhost port 8080`
La API **no está arrancada**, o está escuchando en otro puerto.
- Arráncala con `./mvnw spring-boot:run`.
- Comprueba en la consola que aparece el mensaje `Started AlmacenApplication`.

### `Port 8080 was already in use` al arrancar
Hay otro programa usando el puerto 8080.
- Cierra el otro programa, o
- arranca la API en otro puerto: `./mvnw spring-boot:run -Dspring-boot.run.arguments=--server.port=8081`, y usa entonces `http://localhost:8081` en las peticiones.

### La aplicación no arranca: `password authentication failed for user ...`
La variable de entorno `DB_PASSWORD` no está definida o tiene un valor incorrecto.
- Linux/macOS: `export DB_PASSWORD=tu_contraseña`
- Windows (PowerShell): `$env:DB_PASSWORD="tu_contraseña"`
- Después vuelve a arrancar la API.

> La contraseña **nunca** se escribe en `application.properties` ni se sube al repositorio.

### No tengo PostgreSQL instalado
Puedes probar la API con la base de datos en memoria H2:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=h2
```

Los datos de ejemplo se cargan solos al arrancar y desaparecen al parar la aplicación.

### Me devuelve `404` en `/api/articulos/1/basico`
- Revisa que la ruta esté bien escrita (`/api/articulos/1/basico`, en minúsculas y sin barra final).
- Comprueba que el artículo con ese `id` existe haciendo antes `GET /api/articulos`.

### Me devuelve `400` en lugar de `404`
El `id` debe ser un **número entero**. `/api/articulos/uno/basico` da `400`; `/api/articulos/99/basico` da `404`.

### Los acentos o la «ñ» se ven mal en la terminal
Es un problema de codificación de la terminal, no de la API. En Windows, ejecuta `chcp 65001` antes de lanzar `curl`.

---

Volver a [[Home]] · Ver [[Modelo de datos]] · Ver [[Endpoints]]