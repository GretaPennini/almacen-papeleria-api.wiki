# Almacén de papelería

API REST del almacén de una papelería, hecha con Spring Boot (Java 21), Spring Data JPA y PostgreSQL.
Permite consultar el catálogo de artículos y los datos básicos de cada uno, indicando si está agotado.

## Contenido de la Wiki

| Página | Qué encontrarás |
|---|---|
| [[Endpoints]] | Rutas de la API, parámetros, respuestas y códigos de estado |
| [[Modelo de datos]] | Tabla `articulo`, entidad JPA y datos de ejemplo |
| [[Guía de uso]] | Cómo arrancar el proyecto y probar la API paso a paso |

Para la instalación resumida, las convenciones del equipo y el uso de IA, consulta también el `README.md` del repositorio.

## Qué hace el sistema

- Lista todos los artículos del almacén.
- Devuelve el id, el nombre y el stock de un artículo concreto.
- Si el stock es 0, añade `"Agotado"` a la respuesa.
- Responde `404 Not Found` cuando el artículo no existe.

## Arquitectura

Arquitectura en capas bajo el paquete `com.hellin.almacen`

| Capa | Clase | Responsabilidad |
|---|---|---|
| Controlador | `ArticuloController` | Recibe las peticiones HTTP en `/api/articulos` y construye la respuesta |
| Servicio | `ArticuloService` | Lógica de negocio: resumen básico y mensaje "Agotado" |
| Repositorio | `ArticuloRepository` | Acceso a la base de datos con Spring Data JPA |
| Modelo | `Articulo` | Entidad que representa la tabla `articulo` |

Flujo de una petición: `Cliente -> Controlador -> Servicio -> Repositorio -> Base de datos`.

# Equipo

| Integrante | Rol |
|---|---|
| _Greta Pennini_ | Planificación, Documentación, Integración del código |
| _Mari Piñero_ | Documentación, Integración del código |
| _Andrés Rabal_ | Documentación, Integración del código |

# Uso de IA

Se ha recurrido al uso de la IA en los siguientes casos:
- Consultas para el código (no creado directamente con IA).
- Creación de plantillas para la documentación.