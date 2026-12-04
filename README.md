# Simple CMS API

Documentación de la API REST para administrar publicaciones de blog y secciones
de una landing page. La API utiliza FastAPI, Pydantic y SQLAlchemy, con SQLite
como base de datos local.

> Esta documentación describe los endpoints de Simple CMS. Las rutas de abajo
> están disponibles en la implementación FastAPI cuando se ejecuta en
> `http://127.0.0.1:8000`.

## Requisitos

- Python 3.10 o posterior.
- FastAPI 0.110 o posterior.
- Uvicorn 0.27 o posterior.
- SQLAlchemy 2.0 o posterior.
- Pydantic 2 o posterior.

Instala las dependencias desde el directorio que contiene `requirements.txt`:

```bash
python -m pip install -r requirements.txt
```

Inicia la aplicación desde el directorio que contiene el paquete `app`:

```bash
uvicorn app.main:app --reload
```

La API estará disponible en `http://127.0.0.1:8000`. FastAPI también publica la
interfaz interactiva en `/docs` y el esquema OpenAPI en `/openapi.json`.

La base de datos SQLite local se crea automáticamente al iniciar la aplicación.

## Convenciones

- Las rutas de la API están prefijadas con `/api/v1`.
- Los cuerpos y las respuestas utilizan JSON.
- Las fechas se representan como cadenas en formato ISO 8601.
- Los campos opcionales omitidos en una solicitud de actualización conservan
  su valor actual.
- No se requiere autenticación en la implementación documentada.

## Endpoints

### Publicaciones

| Método | Ruta | Descripción | Respuesta correcta |
|---|---|---|---|
| `POST` | `/api/v1/posts` | Crea una publicación. | `201 Created` |
| `GET` | `/api/v1/posts` | Lista las publicaciones, de la más reciente a la más antigua. | `200 OK` |
| `GET` | `/api/v1/posts/{post_id}` | Obtiene una publicación por ID. | `200 OK` |
| `PATCH` | `/api/v1/posts/{post_id}` | Actualiza parcialmente una publicación. | `200 OK` |
| `DELETE` | `/api/v1/posts/{post_id}` | Elimina una publicación. | `204 No Content` |

`POST /api/v1/posts` requiere `title`, `slug`, `content` y `author`.
`is_published` es opcional y su valor predeterminado es `false`. El campo `slug`
debe ser único.

Ejemplo de creación:

```json
{
  "title": "Novedades del sitio",
  "slug": "novedades-del-sitio",
  "content": "Contenido de la publicación.",
  "author": "Equipo editorial",
  "is_published": true
}
```

`PATCH /api/v1/posts/{post_id}` acepta uno o más de los campos `title`, `slug`,
`content`, `author` e `is_published`.

### Secciones de landing

| Método | Ruta | Descripción | Respuesta correcta |
|---|---|---|---|
| `POST` | `/api/v1/sections` | Crea una sección. | `201 Created` |
| `GET` | `/api/v1/sections` | Lista las secciones por orden ascendente y luego por ID. | `200 OK` |
| `GET` | `/api/v1/sections/{section_id}` | Obtiene una sección por ID. | `200 OK` |
| `PATCH` | `/api/v1/sections/{section_id}` | Actualiza parcialmente una sección. | `200 OK` |
| `DELETE` | `/api/v1/sections/{section_id}` | Elimina una sección. | `204 No Content` |

`POST /api/v1/sections` requiere `key_name` y `title`. `subtitle` y `content`
son opcionales; `order` tiene como valor predeterminado `0` e `is_active`,
`true`.

Ejemplo de creación:

```json
{
  "key_name": "hero",
  "title": "Bienvenido",
  "subtitle": "Una introducción al sitio",
  "content": "Presentación principal de la landing.",
  "order": 1,
  "is_active": true
}
```

`PATCH /api/v1/sections/{section_id}` acepta uno o más de los campos
`key_name`, `title`, `subtitle`, `content`, `order` e `is_active`.

> **Nota sobre actualización:** la implementación expone `PATCH` para ambas
> entidades; no expone `PUT`.

## Respuestas JSON

### `200 OK`

Una lectura de publicación (`GET /api/v1/posts/{post_id}`) devuelve un objeto:

```json
{
  "id": 1,
  "title": "Novedades del sitio",
  "slug": "novedades-del-sitio",
  "content": "Contenido de la publicación.",
  "author": "Equipo editorial",
  "is_published": true,
  "created_at": "2026-12-04T12:00:00Z"
}
```

La lista (`GET /api/v1/posts`) devuelve un arreglo de objetos con esa misma
estructura. Las respuestas de secciones contienen `id`, `key_name`, `title`,
`subtitle`, `content`, `order` e `is_active`. Por ejemplo:

```json
{
  "id": 1,
  "key_name": "hero",
  "title": "Bienvenido",
  "subtitle": "Una introducción al sitio",
  "content": "Presentación principal de la landing.",
  "order": 1,
  "is_active": true
}
```

### `201 Created`

Las rutas `POST` devuelven el recurso creado, incluyendo su `id` y, para
publicaciones, `created_at`. La estructura es la misma que la respuesta
individual descrita arriba.

### `204 No Content`

Las rutas `DELETE` devuelven `204 No Content` y un cuerpo vacío cuando la
eliminación se completa correctamente.

### Errores

Si no existe el recurso solicitado, la respuesta es `404 Not Found`:

```json
{
  "detail": "Post not found."
}
```

Para una sección inexistente, `detail` es `"Section not found."`. Un conflicto
con una restricción de base de datos, como un `slug` duplicado, devuelve
`409 Conflict`:

```json
{
  "detail": "The requested change conflicts with a database constraint."
}
```

Los errores de validación del cuerpo de la solicitud devuelven `422
Unprocessable Entity` con los detalles de validación generados por FastAPI.

## Descargar `openapi.json`

FastAPI genera el esquema OpenAPI en la ruta `/openapi.json` de la instancia
que está ejecutándose. Con la API local activa, descarga el archivo desde la
raíz del repositorio `cms-api`:

```bash
curl --fail --show-error http://127.0.0.1:8000/openapi.json --output openapi.json
```

El archivo resultante queda guardado como `cms-api/openapi.json`. Para descargar
el esquema de otro entorno, sustituye `http://127.0.0.1:8000` por el origen de
la API, por ejemplo `https://api.example.com`. Si recibiste un enlace directo
al archivo OpenAPI, puedes usarlo en lugar de la URL local:

```bash
curl --fail --show-error "<URL_DEL_OPENAPI>" --output openapi.json
```

También se puede abrir `/openapi.json` en el navegador y guardar la respuesta
como `openapi.json` dentro de este directorio.
