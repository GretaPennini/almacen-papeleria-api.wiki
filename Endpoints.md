En esta página se explican los dos endpoints de la API REST del almacén de papelería, indicando para qué sirve cada uno, cómo realizar las peticiones y qué respuestas devuelve.

Ambos endpoints utilizan el método HTTP GET, ya que su función es consultar información de los artículos sin modificar los datos almacenados.

# **1. Consultar todos los artículos**

### Método HTTP: GET

### **Ruta: /api/articulos**

Este endpoint sirve para consultar todos los artículos que hay registrados en el almacén. Devuelve una lista con el identificador, nombre, precio, stock y categoría de cada producto.

### Ejemplo de petición

`curl http://localhost:8080/api/articulos`

### Ejemplos de respuesta JSON

```json
[
   {"id":1,"nombre":"Boligrafo azul","precio":0.45,"stock":500,"categoria":"papeleria"},
   {"id":2,"nombre":"Cuaderno A4 cuadriculado","precio":2.10,"stock":120,"categoria":"papeleria"},
   {"id":3,"nombre":"Grapadora metalica","precio":8.95,"stock":0,"categoria":"oficina"},
   {"id":4,"nombre":"Paquete 500 folios A4","precio":4.80,"stock":60,"categoria":"oficina"},
   {"id":5,"nombre":"Rotulador fluorescente","precio":0.95,"stock":0,"categoria":"papeleria"}
]
```

### Código de estado

**200 OK**: la petición se ha realizado correctamente y devuelve la lista de artículos en formato JSON.


# 2. Consultar los datos básicos de un artículo

### Método HTTP: GET

### Ruta: /api/articulos/{id}/basico

Este endpoint permite consultar los datos básicos de un artículo a partir de su identificador (id).
Devuelve su identificador, nombre y stock disponible.

Si el artículo está agotado, añade el mensaje "Agotado" a la respuesta. Si el artículo no existe, delvuelve un error 404 Not Found.

### Ejemplo de petición

Para consultar el artículo con identificador 1:

`curl http://localhost:8080/api/articulos/1/basico`

### Ejemplo de respuesta JSON

```json
{
   "id": 1,
   "nombre": "Boligrafo azul",
   "stock": 500
}
```

### Código de estado

**200 OK**: El artículo existe y se devuelven sus datos básicos en formato JSON.


### Ejemplo de artículo agotado

Cuando un artículo tiene el stock a 0, la API devuelve sus datos básicos y añade el campo "mensaje" con el valor "Agotado".

### Ejemplo de petición:

`curl http://localhost:8080/api/articulos/3/basico`

### Ejemplo de respuesta en JSON:

```json
{
   "id": 3,
   "nombre": "Grapadora metalica",
   "stock": 0,
   "mensaje": "Agotado"
}
```

### Código de estado:

**200 OK:** el artículo existe, aunque no queden unidades disponibles.

### Ejemplo de artículo no encontrado

Cuando se consulta un artículo cuyo identificador no existe en la base de datos, la API devuelve el código de estado 404 Not Found.

### Ejemplo de petición

`curl -i http://localhost:8080/api/articulos/99/basico`

### Respuesta

En este caso no se devuelve ningún JSON con los datos del artículo, ya que el identificador solicitado no existe. 

### Código de estado

**404 Not Found:** el artículo solicitado no se ha encontrado.
