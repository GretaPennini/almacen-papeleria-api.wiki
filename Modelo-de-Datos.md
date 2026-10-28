# Modelo de datos

La API del almacén de papelería trabaja con **una única tabla**, `articulo`, que contiene el catálogo de productos que los clientes pueden consultar.

## Tabla `articulo`

| Campo       | Tipo           | Obligatorio | Descripción                                                        |
|-------------|----------------|-------------|--------------------------------------------------------------------|
| `id`        | INTEGER (PK)   | Sí          | Identificador único del artículo. Se genera automáticamente.       |
| `nombre`    | VARCHAR        | Sí          | Nombre comercial del artículo.                                     |
| `precio`    | NUMERIC(10,2)  | Sí          | Precio unitario en euros.                                          |
| `stock`     | INTEGER        | Sí          | Unidades disponibles en almacén. Si vale `0`, el artículo está agotado. |
| `categoria` | VARCHAR        | Sí          | Familia del producto (por ejemplo `papeleria` u `oficina`).        |

> **Clave primaria:** `id`.

## Reglas de negocio

- Un artículo con `stock = 0` se considera **agotado**. El endpoint `GET /api/articulos/{id}/basico` lo indica con el campo `"mensaje": "Agotado"`.
- El campo `precio` se expresa en euros y con dos decimales.

## Datos de ejemplo

La aplicación arranca con estos cinco artículos (cargados desde `data.sql`):

| id | nombre                    | precio | stock | categoria |
|----|---------------------------|--------|-------|-----------|
| 1  | Boligrafo azul            | 0.45   | 500   | papeleria |
| 2  | Cuaderno A4 cuadriculado  | 2.10   | 120   | papeleria |
| 3  | Grapadora metalica        | 8.95   | 0     | oficina   |
| 4  | Paquete 500 folios A4     | 4.80   | 60    | oficina   |
| 5  | Rotulador fluorescente    | 0.95   | 0     | papeleria |

Los artículos **3** y **5** están agotados (`stock = 0`).

## Representación en JSON

Así se ve un artículo cuando la API lo devuelve completo:

```json
{
  "id": 1,
  "nombre": "Boligrafo azul",
  "precio": 0.45,
  "stock": 500,
  "categoria": "papeleria"
}
```

## Dónde está definido en el código

| Elemento              | Archivo                                                   |
|-----------------------|-----------------------------------------------------------|
| Entidad JPA           | `src/main/java/com/hellin/almacen/model/Articulo.java`    |
| Creación de la tabla  | `src/main/resources/schema.sql`                           |
| Datos de ejemplo      | `src/main/resources/data.sql`                             |

---

Volver a [[Home]] · Ver [[Endpoints]] · Ver [[Guía de uso]]