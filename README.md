# OKIDOKEI — API (Backend)

API REST de OKIDOKEI con Node.js, Express 5 y MongoDB/Mongoose. Gestiona usuarios (registro, login con JWT y roles), productos (catálogo de relojes) y tickets (incidencias de mantenimiento). La consume el frontend ([RoberghDev-DAW-proyecto1ev](https://github.com/RoberghDev/RoberghDev-DAW-proyecto1ev)).

- API en producción (Render): https://daw-proyecto1ev-backend.onrender.com/api
- Documentación interactiva (Swagger): `/api-docs`

## Contenido

- [Despliegue en local paso a paso](#despliegue-en-local-paso-a-paso)
- [Variables de entorno](#variables-de-entorno)
- [Comandos disponibles](#comandos-disponibles)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Modelos](#modelos)
- [Endpoints](#endpoints)
- [Roles y permisos](#roles-y-permisos)
- [CORS](#cors)
- [Novedades](#novedades)

## Despliegue en local paso a paso

### Requisitos

- **Node.js 20.19 o superior** (lo exige Mongoose 9) y npm.
- **MongoDB**: una instancia local (`mongod` o Docker) o una URI de MongoDB Atlas.

Si no tienes MongoDB instalado, la forma más rápida es Docker:

```bash
docker run -d --name okidokei-mongo -p 27017:27017 mongo:7
```

### 1. Clonar e instalar

```bash
git clone https://github.com/RoberghDev/DAW-proyecto1ev_backend.git Backend
cd Backend
npm install
```

### 2. Configurar las variables de entorno

```bash
cp .env.example .env
```

Edita `.env`:

- `MONGODB_URL`: `mongodb://127.0.0.1:27017/proyectoFinal` para MongoDB local, o la URI de Atlas.
- `JWT_SECRET`: una clave aleatoria larga. Puedes generarla con:

  ```bash
  node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
  ```

No subas nunca `.env` al repositorio (ya está en `.gitignore`).

### 3. Arrancar el servidor

```bash
npm run dev     # con reinicio automático (nodemon)
# o
npm start       # modo normal
```

El servidor espera a conectar con MongoDB antes de abrir el puerto. Si todo va bien, verás en la consola:

```text
Conexión con MongoDB establecida
App escuchando en puerto => 3000
URL -> http://localhost:3000/api
```

Si falta `MONGODB_URL`, el proceso se detiene con un error.

### 4. Comprobar que responde

- Abre http://localhost:3000/api-docs para ver y probar todos los endpoints desde Swagger.
- O pide el catálogo (devuelve `[]` si la base de datos está vacía):

  ```bash
  curl http://localhost:3000/api/productos/verTodos
  ```

### 5. Crear datos de prueba

Una base de datos local nueva está vacía. Para tener un administrador y algún producto:

```bash
# 1) Registrar un administrador (el registro acepta el campo "rol"; si no se envía, es USER)
curl -X POST http://localhost:3000/api/usuarios/registro \
  -H "Content-Type: application/json" \
  -d '{"nombreUsuario":"admin","password":"Admin123!","email":"admin@okidokei.local","numTlf":"600000000","rol":"ADMIN"}'

# 2) Iniciar sesión y copiar el "token" de la respuesta
curl -X POST http://localhost:3000/api/usuarios/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@okidokei.local","password":"Admin123!"}'

# 3) Crear un producto con ese token
curl -X POST http://localhost:3000/api/productos/crearProducto \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"nombreProducto":"Heritage Cobre","precio":1980,"cantidad":5,"descripcion":"Reloj de vestir","tipoMovimiento":"Automático","materiales":"Cobre","coleccion":"Heritage","tamañoEsfera":"40mm"}'
```

También se puede hacer todo desde Swagger (botón **Authorize** para pegar el token).

### 6. Conectar el frontend

En el frontend, pon en su `.env`:

```dotenv
VITE_API_URL=http://localhost:3000/api
```

Arráncalo con `npm run dev` en **http://localhost:5173**, que es uno de los orígenes permitidos por [CORS](#cors).

## Variables de entorno

| Variable | Obligatoria | Descripción |
| --- | :---: | --- |
| `MONGODB_URL` | Sí | URI de conexión a MongoDB (local o Atlas). |
| `JWT_SECRET` | Sí | Clave para firmar y verificar los JWT. Sin ella, login y rutas protegidas responden 500. |
| `PORT` | No | Puerto de escucha. Por defecto `3000`. |
| `NODE_ENV` | No | Con `test`, el logger no escribe en consola. |

La plantilla completa está en `.env.example`.

## Comandos disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Arranca con nodemon (reinicia al guardar). |
| `npm start` | Arranca con Node. |
| `npm test` | Ejecuta las pruebas con Vitest y Supertest (la carpeta `tests/` es local y no se sube al repositorio). |
| `npm run test:watch` | Vitest en modo observador. |

## Estructura del proyecto

```text
Backend/
├── index.js                 # Express, CORS, rutas, Swagger y conexión a MongoDB
├── .env.example             # Plantilla de variables de entorno
├── package.json
├── config/
│   ├── logger.js            # Logger de consola (silencioso con NODE_ENV=test)
│   └── swagger.js           # Especificación OpenAPI generada desde los comentarios de las rutas
├── controller/
│   ├── productos.controller.js
│   ├── tickets.controller.js
│   └── usuarios.controller.js
├── middleware/
│   ├── autenticacion.middleware.js  # verificarToken: valida el JWT de Authorization: Bearer
│   ├── rol.middleware.js            # verificarRol(...roles): comprueba el rol del token
│   └── verificaciones.middleware.js # Comprueba que existen el usuario, producto o ticket indicados
├── model/
│   ├── productos.model.js
│   ├── tickets.model.js
│   └── usuarios.model.js
└── routes/
    ├── productos.routes.js
    ├── tickets.routes.js
    └── usuarios.routes.js
```

## Modelos

- **Usuario**: `nombreUsuario`, `password` (cifrada con bcrypt, no se devuelve en las consultas), `email`, `numTlf`, `rol` (`USER` | `MOD` | `ADMIN`, por defecto `USER`).
- **Producto**: `nombreProducto`, `precio`, `cantidad`, `descripcion`, `tipoMovimiento`, `materiales`, `coleccion` (`Esqueleto` | `Heritage` | `Marine` | `Noir` | `Luna` | `Origine`), `tamañoEsfera` e `imagenUrl` (URL de Firebase Storage).
- **Ticket**: `idUsuario`, `idProducto`, `idModAsignado` (por defecto `null`), `incidencia` y `estado` (`abierto` | `en curso` | `resuelto` | `cerrado`, por defecto `abierto`).

Todos incluyen `createdAt` y `updatedAt`.

## Endpoints

Todos cuelgan de `/api`. Las rutas protegidas necesitan la cabecera `Authorization: Bearer <token>`.

| Método | Ruta | Rol | Descripción |
| --- | --- | --- | --- |
| `POST` | `/usuarios/registro` | Público | Crea un usuario. |
| `POST` | `/usuarios/login` | Público | Recibe `{ email, password }` y devuelve `{ mensaje, token, username }`. |
| `GET` | `/usuarios/verTodos` | ADMIN | Lista todos los usuarios. |
| `PATCH` | `/usuarios/cambiarRol/:idUsuario` | ADMIN | Recibe `{ rol }` y devuelve `{ mensaje, usuario }`. |
| `GET` | `/productos/verTodos` | Público | Lista los productos. |
| `GET` | `/productos/:idProducto` | Público | Devuelve un producto. |
| `POST` | `/productos/crearProducto` | MOD, ADMIN | Crea un producto. |
| `DELETE` | `/productos/eliminarProducto/:idProducto` | MOD, ADMIN | Elimina un producto. |
| `GET` | `/tickets/misTickets` | USER | Tickets del usuario del token. |
| `POST` | `/tickets/crearTicket` | USER | Crea un ticket `{ idUsuario, idProducto, incidencia }`. |
| `GET` | `/tickets/verTodos` | MOD, ADMIN | Lista todos los tickets. |
| `PATCH` | `/tickets/editarUno/:idTicket` | MOD, ADMIN | Cambia `estado` y/o se asigna el ticket con `asignarme: true`. |
| `DELETE` | `/tickets/eliminaUno/:idTicket` | MOD, ADMIN | Elimina un ticket. |

El detalle de cuerpos y respuestas de cada ruta está en Swagger (`/api-docs`).

## Roles y permisos

| Controlador | Acción | USER | MOD | ADMIN |
| :--- | :--- | :---: | :---: | :---: |
| **PRODUCTOS** | Listar y ver productos | SÍ | SÍ | SÍ |
| | Crear productos | NO | SÍ | SÍ |
| | Eliminar productos | NO | SÍ | SÍ |
| **TICKETS** | Crear ticket y ver los suyos | SÍ | NO | NO |
| | Ver todos los tickets | NO | SÍ | SÍ |
| | Editar estado / asignarse un ticket | NO | SÍ | SÍ |
| | Eliminar un ticket | NO | SÍ | SÍ |
| **USUARIOS** | Registro y login | SÍ | SÍ | SÍ |
| | Ver todos los usuarios | NO | NO | SÍ |
| | Cambiar el rol de un usuario | NO | NO | SÍ |

El rol se guarda dentro del JWT al hacer login: si se cambia el rol de un usuario, debe cerrar sesión y volver a entrar.

## CORS

`index.js` solo admite peticiones desde estos orígenes:

- `http://localhost:5173`: frontend en desarrollo (`npm run dev`).
- `http://127.0.0.1:4173`: pruebas de Playwright del frontend.
- `https://robergh-dev-daw-proyecto1ev.vercel.app`: frontend en producción.

Para usar otro origen (otro puerto, `npm run preview` en `localhost:4173`…), añádelo a esa lista.

## Novedades

Cambios desde la versión anterior del README:

- CRUD implementado para usuarios, productos y tickets (el README anterior los describía como pendientes).
- **Login por email** en lugar de nombre de usuario.
- **Productos**: búsqueda por id y nuevo campo `imagenUrl` para las imágenes de Firebase Storage.
- **Tickets**: estados (`abierto`, `en curso`, `resuelto`, `cerrado`), moderador asignado (`idModAsignado`), ruta `misTickets` para el USER y edición por MOD/ADMIN.
- **Usuarios**: listado completo y cambio de rol (solo ADMIN).
- CORS configurado para el frontend local, las pruebas y Vercel.
- Despliegue en Render.
- `.env.example` actualizado: solo `PORT`, `MONGODB_URL` y `JWT_SECRET`, que son las variables que lee el código.
