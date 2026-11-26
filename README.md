# GameStoreX — Backend API

API REST del proyecto GameStoreX, desarrollada con Django REST Framework y MongoDB. Este backend entrega el catálogo, registra pedidos y administra el stock de los videojuegos.

## Tecnologías

- Python 3.12 o superior
- Django 5.2
- Django MongoDB Backend
- Django REST Framework
- MongoDB
- django-cors-headers

## Configuración local

### 1. Clonar el repositorio

```bash
git clone https://github.com/pxstalhellsing/gamestorex-backend.git
cd gamestorex-backend
```

### 2. Crear y activar un entorno virtual

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la ejecución del activador, se puede activar desde CMD con `.venv\Scripts\activate.bat`.

### 3. Instalar dependencias

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configurar variables de entorno

Crear un archivo `.env` en la raíz del backend. No subir este archivo a GitHub.

```env
DJANGO_SECRET_KEY=coloca_una_clave_secreta_larga
DJANGO_DEBUG=True
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
MONGODB_URI=mongodb://localhost:27017/
```

Para MongoDB Atlas, reemplazar `MONGODB_URI` por la cadena de conexión entregada por Atlas. La aplicación usa la base de datos `gamestorex`.

Las operaciones de pedido utilizan `transaction.atomic()`; MongoDB debe ejecutarse en una configuración que admita transacciones (por ejemplo, Atlas o un replica set).

### 5. Cargar datos iniciales

```bash
python seed_data.py
```

Si no existe un archivo `games.json` en la raíz del backend, el script crea un catálogo inicial de tres videojuegos. Para importar un catálogo propio, copiar un archivo `games.json` a la raíz del repositorio backend con campos `title`, `genre`, `description`, `price`, `stock` y `platform`.

### 6. Iniciar Django

```bash
python manage.py runserver
```

La API queda disponible en `http://127.0.0.1:8000/api/`.

## Integración CORS

El backend permite solicitudes desde los orígenes locales de Vite:

- `http://localhost:5173`
- `http://127.0.0.1:5173`

Si se cambia el puerto o dominio del frontend, agregar ese origen en `CORS_ALLOWED_ORIGINS` dentro de `config/settings.py`.

## Endpoints

Todas las rutas están bajo el prefijo `/api/`.

### Categorías

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/categorias/` | Listar categorías |
| POST | `/api/categorias/` | Crear categoría |
| GET | `/api/categorias/{id}/` | Consultar categoría |
| PUT / PATCH | `/api/categorias/{id}/` | Modificar categoría |
| DELETE | `/api/categorias/{id}/` | Eliminar categoría si no tiene videojuegos asociados |

### Videojuegos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/videojuegos/` | Listar videojuegos |
| POST | `/api/videojuegos/` | Crear videojuego |
| GET | `/api/videojuegos/{id}/` | Consultar videojuego |
| PUT / PATCH | `/api/videojuegos/{id}/` | Modificar videojuego |
| DELETE | `/api/videojuegos/{id}/` | Eliminar videojuego si no tiene ventas |

Filtros GET:

- `buscar` o `search`: búsqueda parcial por título.
- `plataforma`: coincidencia de plataforma sin distinguir mayúsculas.
- `categoria`: ID de la categoría.
- `disponibles=true`: videojuegos con stock mayor que cero.
- `disponibles=false`: videojuegos sin stock.

Ejemplo:

```http
GET /api/videojuegos/?buscar=elden&plataforma=PS5&disponibles=true
```

### Pedidos

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/pedidos/` | Listar pedidos |
| POST | `/api/pedidos/` | Crear pedido con detalles y descontar stock |
| GET | `/api/pedidos/{id}/` | Consultar pedido |
| PATCH | `/api/pedidos/{id}/` | Modificar datos o estado |
| DELETE | `/api/pedidos/{id}/` | Eliminar pedido; si no estaba cancelado, restituye stock |

Ejemplo de solicitud para crear un pedido:

```json
{
  "cliente_nombre": "Nombre del cliente",
  "cliente_correo": "cliente@ejemplo.com",
  "detalles": [
    {
      "videojuego": "ID_OBJECTID_DEL_VIDEOJUEGO",
      "cantidad": 1
    }
  ]
}
```

El backend valida nombre, correo, existencia del videojuego y stock. El precio se obtiene desde MongoDB; calcula subtotales y total, registra el pedido y descuenta inventario. Una solicitud válida responde `201 Created`; una solicitud inválida responde `400 Bad Request`.

Un pedido pendiente puede pasar a `PAGADO` o `CANCELADO`. Al cancelarlo se devuelve el stock. Un pedido cancelado no se puede reactivar.

### Detalles de pedido

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/detalles-pedido/` | Listar detalles |
| POST | `/api/detalles-pedido/` | Agregar videojuego a un pedido pendiente y descontar stock |
| GET | `/api/detalles-pedido/{id}/` | Consultar detalle |
| DELETE | `/api/detalles-pedido/{id}/` | Eliminar detalle de un pedido pendiente y restituir stock |

Ejemplo:

```json
{
  "pedido": "ID_OBJECTID_DEL_PEDIDO",
  "videojuego": "ID_OBJECTID_DEL_VIDEOJUEGO",
  "cantidad": 2
}
```

Los detalles solo se pueden agregar o eliminar mientras el pedido está pendiente. Cada operación actualiza stock y total.

## Pruebas manuales recomendadas

1. Ejecutar `GET /api/videojuegos/` y comprobar que devuelve una lista JSON.
2. Crear un pedido con `POST /api/pedidos/` y comprobar que responde `201 Created`.
3. Consultar nuevamente el catálogo y verificar que el stock disminuyó.
4. Intentar comprar más unidades que las disponibles y comprobar que el backend rechaza la solicitud.
5. Cancelar un pedido pendiente con `PATCH /api/pedidos/{id}/` y cuerpo `{"estado":"CANCELADO"}`; comprobar que se repone el stock.

## Notas de alcance

- El serializador de videojuegos no entrega imagen ni calificación.
- No hay endpoint de importación IGDB en las rutas implementadas actualmente.
- Mantener credenciales y cadenas privadas en `.env`, nunca en GitHub.
