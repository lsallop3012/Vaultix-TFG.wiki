## 1. Vídeo

[Enlace al vídeo demostrativo](https://www.youtube.com/) — _pendiente de publicar_.

## 2. Prototipo y despliegue

- **Prototipo Figma (alta fidelidad):** [Abrir en Figma](https://www.figma.com/design/G1gFaER6fheSysg1feEXvu/TFG?node-id=2002-3&t=KsD8RBHNGuXWY7K3-1).
- **Aplicación desplegada (frontend, Vercel):** [moodly.vercel.app](https://moodly-tfg-qyqr.vercel.app/).
- **API (backend, Render):** [moodly-api.onrender.com](https://moodly-tfg.onrender.com/).

## 3. Documentación técnica

### 3.1. Librerías usadas

#### Tecnologías Backend

| Librería / Tecnología                  | Uso en el proyecto                                                                              |
| -------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Laravel 12**                         | Framework MVC: routing, controladores, middleware, validación, contenedor de servicios.        |
| **Laravel Sanctum 4**                  | Emisión y validación de **personal access tokens** (Bearer) para autenticar la SPA.            |
| **Eloquent ORM**                       | Modelos `User`, `Board`, `Image`, `Like`, `SavedImage`, `BoardsImages`, `Role` con relaciones.  |
| **`league/flysystem-aws-s3-v3`**       | Driver de filesystem para subir imágenes a un bucket S3 en producción.                          |
| **Laravel Tinker**                     | REPL para inspección de datos en desarrollo.                                                    |
| **MySQL 8** / **PostgreSQL (Supabase)** | Persistencia relacional. MySQL en dev (Docker); Postgres gestionado por Supabase en prod.      |
| **PHPUnit 11**                         | Suite de tests del backend.                                                                     |

#### Tecnologías Frontend

| Librería / Tecnología       | Uso en el proyecto                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **React 19**                | Componentes funcionales con hooks (`useState`, `useEffect`, `useCallback`, `useContext`).               |
| **react-dom 19**            | Render de React en el DOM del navegador.                                                                |
| **react-router-dom 6**      | Enrutado SPA, rutas anidadas, `Outlet`, `Navigate`, guards (`ProtectedRoute`, `AdminRoute`, `GuestRoute`). |
| **axios 1.16**              | Cliente HTTP único con interceptores: inyección de Bearer token y limpieza automática ante 401.         |
| **React Context API**       | `AuthContext` mantiene el usuario autenticado, expone `login` / `logout` / `updateUser` / `fetchMe`.   |
| **Vite 5**                  | Servidor de desarrollo con HMR y bundler de producción.                                                 |
| **ESLint 9**                | Linting con `eslint-plugin-react-hooks` y `eslint-plugin-react-refresh`.                                |
| **CSS Modules**             | Estilos por componente, sin framework de UI externo.                                                    |

### 3.2. Escalabilidad / reusabilidad

- **Centralización de endpoints (frontend):** todos los paths del backend viven en [`src/api/endpoints.js`](frontend/frontend-moodly/src/api/endpoints.js) como objeto `Object.freeze({...})`. Cambiar la API exige modificar un único fichero. Los recursos con `id` se exponen como funciones (`SHOW: (id) => /images/${id}`) para forzar la construcción correcta de la URL.
- **Centralización de rutas frontend:** [`src/routes/paths.js`](frontend/frontend-moodly/src/routes/paths.js) expone `ROUTES` para evitar strings mágicos en `Link`, `NavLink`, `Navigate` y `Route`.
- **Variable de entorno para la URL base:** [`src/api/axios.js`](frontend/frontend-moodly/src/api/axios.js) lee `VITE_API_URL`. Cambiar de Render local a producción es un cambio en un único fichero `.env`.
- **Servicios por dominio (frontend):** cada recurso tiene su propio service (`authService`, `imageService`, `boardService`, `userService`) bajo [`src/api/services/`](frontend/frontend-moodly/src/api/services). Añadir un nuevo recurso es crear un nuevo service.
- **Servicios por dominio (backend):** la lógica de negocio se extrae a [`app/Services`](backend/app/Services) (`BoardService`, `ImageService`, `UserService`, `RoleService`). Los controladores quedan finos.
- **Policies de Laravel:** [`BoardPolicy`](backend/app/Policies/BoardPolicy.php) y [`ImagePolicy`](backend/app/Policies/ImagePolicy.php) centralizan las reglas de autorización a nivel de modelo.
- **Layout reusable:** [`Layout`](frontend/frontend-moodly/src/components/layout/Layout.jsx) envuelve todas las rutas mediante `Outlet`, evitando repetir Header/Footer en cada página.
- **Guards de rutas:** una sola implementación de `ProtectedRoute`, `GuestRoute` y `AdminRoute` protege cualquier ruta — basta con anidarla bajo el guard correspondiente.
- **Hook `useAuth`:** acceso uniforme al estado de autenticación desde cualquier componente; lanza error si se usa fuera del provider para detectar mal uso temprano.
- **Componentes reutilizables:** `ImageCard`, secciones de Home (`HeroSection`, `ExploreSection`, `AuthSection`, `ScrollDownButton`) son completamente parametrizables.

### 3.3. Arquitectura de ficheros

#### Frontend ([`frontend/frontend-moodly/`](frontend/frontend-moodly/))

```
src/
├── api/
│   ├── axios.js                 # Instancia axios + interceptores JWT / FormData
│   ├── endpoints.js             # Mapa centralizado de endpoints
│   └── services/
│       ├── authService.js       # login / signup / logout / me / password reset
│       ├── imageService.js      # CRUD de imágenes + like
│       ├── boardService.js      # CRUD de boards + save/remove imágenes
│       └── userService.js       # CRUD de usuarios (admin)
├── components/
│   ├── home/                    # HeroSection, ExploreSection, AuthSection, ScrollDownButton
│   ├── explore/                 # ImageCard
│   └── layout/                  # Header, Footer, Layout
├── context/
│   └── AuthContext.jsx          # Provider global de autenticación + hook useAuth
├── pages/
│   ├── Home.jsx, Explore.jsx, Login.jsx, Signup.jsx, ...
│   ├── BoardDetail.jsx, ImageDetail.jsx, Create.jsx, Dashboard.jsx, Profile.jsx
│   └── admin/
│       ├── AdminSidebar.jsx
│       ├── AdminUsers.jsx, AdminImages.jsx, AdminBoards.jsx
│       └── Admin.css
├── routes/
│   ├── ProtectedRoute.jsx       # Guard de rutas privadas (Outlet o redirect a /login)
│   ├── GuestRoute.jsx           # Solo invitados (redirect a /explore si autenticado)
│   ├── AdminRoute.jsx           # Solo admins
│   └── paths.js                 # Constantes de rutas (ROUTES)
├── styles/
│   └── global.css               # Reset y estilos globales
├── App.jsx                      # Árbol de rutas con guards
└── main.jsx                     # Entry point + BrowserRouter + AuthProvider
```

#### Backend ([`backend/`](backend/))

```
backend/
├── app/
│   ├── Enums/
│   │   └── RoleSlug.php         # enum ADMIN / USER
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Api/             # AuthController, ImageController, BoardController, UserController
│   │   ├── Middleware/
│   │   │   ├── RolMiddleware.php
│   │   │   └── UserAdminMiddleware.php
│   │   └── Request/             # FormRequests por dominio (Board, Image, Like, User)
│   ├── Models/                  # User, Board, Image, Like, SavedImage, BoardsImages, Role
│   ├── Policies/                # BoardPolicy, ImagePolicy
│   ├── Providers/
│   └── Services/                # BoardService, ImageService, UserService, RoleService
├── database/
│   ├── migrations/              # 10 migraciones (roles, users, boards, images, pivote, likes, saved, sanctum)
│   ├── factories/
│   └── seeders/
├── routes/
│   ├── api.php                  # Rutas REST: públicas / auth:sanctum / auth:sanctum + admin
│   └── web.php
├── config/
├── storage/
├── tests/
├── composer.json
└── DEPLOY.md                    # Guía de despliegue en Render + Supabase + Vercel
```

#### Infraestructura ([`docker/`](docker/))

```
docker/
├── Dockerfile                   # PHP 8.2 + Apache + extensiones (pdo_mysql, pdo_pgsql, zip)
├── docker-compose.yml           # Servicios: web (PHP-Apache), db (MySQL 8), phpmyadmin
├── entrypoint.sh                # Cachea config y ejecuta migraciones antes de Apache
└── README.md
```

### 3.4. Funcionalidades a reseñar

#### Centralización de endpoints (frontend)

Todos los endpoints están en [`src/api/endpoints.js`](frontend/frontend-moodly/src/api/endpoints.js), agrupados por dominio (`AUTH`, `IMAGES`, `BOARDS`, `USERS`). Los que reciben parámetros se exponen como funciones (p. ej. `BOARDS.REMOVE_IMAGE: (boardId, imageId) => /boards/${boardId}/images/${imageId}`) para forzar la construcción correcta de la URL desde el service que los consume.

#### Niveles de persistencia (frontend)

- El **token de Sanctum** se almacena en `localStorage` bajo la clave `moodly_token` ([`axios.js`](frontend/frontend-moodly/src/api/axios.js)).
- El interceptor de Axios lee el token en cada petición y lo inyecta en `Authorization: Bearer <token>`.
- Si el backend responde **401**, el interceptor de respuesta limpia el token automáticamente para forzar un re-login limpio.
- El **estado de usuario** vive en memoria dentro de `AuthContext`. Al recargar, el provider llama a `/me` para rehidratarlo desde el token persistido.

#### Fetching data (frontend + backend)

- **Frontend:** se usa **Axios** con instancia única (`api`) configurada con `baseURL`, `Content-Type`, `Accept` y `timeout: 15000`. Las llamadas se encapsulan en services (`authService`, `imageService`, `boardService`, `userService`) que devuelven `Promise<data>` y se consumen con **`async/await`** desde las páginas. No se usa una librería de cache (React Query / SWR); el estado se gestiona con `useState` + `useEffect` por vista.
- **Tratamiento de `FormData`:** cuando el payload es un `FormData` (subida de imágenes), el interceptor de request elimina `Content-Type` para que el navegador añada automáticamente el `boundary` correcto del multipart.
- **Backend:** la API REST distingue claramente tres niveles de acceso:
  - **Públicos** — `POST /login`, `POST /register`, `POST /password/reset`, `GET /images`, `GET /images/{id}`, `GET /boards`, `GET /boards/{id}`, `GET /boards/{id}/images`.
  - **Protegidos con `auth:sanctum`** — `GET /me`, `POST /logout`, CRUD de imágenes propias, `POST /images/{id}/like`, CRUD de boards propios, `PUT /users/{id}` (propio).
  - **Protegidos con `auth:sanctum + admin`** — `apiResource` completo de `users`, gestión de cualquier `image` y `board` desde el panel admin.

#### Autenticación (frontend + backend)

- **Backend:** al hacer login/signup correctos, `AuthController` emite un **personal access token** de Laravel Sanctum y lo devuelve en el body como `{ user, token }`.
- **Frontend:** `AuthContext.login()` guarda el token en `localStorage` y el usuario en estado. A partir de ese momento, todas las peticiones lo incluyen automáticamente vía el interceptor de Axios.
- **Rehidratación:** al montar la app, `AuthProvider` invoca `fetchMe()`. Si hay token, llama a `GET /me`; si falla, el token se borra.
- **Logout:** el front llama a `POST /logout` (revoca el token en el servidor) y, **siempre**, borra la clave local y limpia el usuario en memoria.
- **Protección de rutas:** tres guards anidados en `App.jsx`:
  - `GuestRoute` — redirige a `/explore` si ya hay sesión (evita que un logueado vea `/login`).
  - `ProtectedRoute` — redirige a `/login` si no hay sesión, conservando `location.state.from`.
  - `AdminRoute` — exige sesión **y** rol admin; en caso contrario redirige.
- **Protección en backend:** el middleware `admin` (`UserAdminMiddleware`) comprueba `RoleSlug::ADMIN` antes de permitir el acceso a las rutas administrativas.

#### Gestión de imágenes (backend)

- Los uploads se reciben como `multipart/form-data` en `POST /images`.
- En **desarrollo** se almacenan en el filesystem local de Laravel (`storage/app/public`).
- En **producción** se suben a un bucket **AWS S3** vía `league/flysystem-aws-s3-v3`, y la base de datos guarda únicamente la `url` pública.
- Cada imagen guarda `name`, `url`, `description`, `uploaded_at` y `user_id`.
- El borrado en cascada (`onDelete('cascade')`) limpia automáticamente likes, saved_images y entradas en `boards_images` cuando se elimina una imagen o un usuario.

#### Sistema de likes y guardados

- **Likes:** tabla `likes` con `unique(user_id, image_id)`. El endpoint `POST /images/{id}/like` actúa como toggle.
- **Guardar en board:** tabla `boards_images` con `unique(board_id, image_id)`. Se usa `POST /boards/{id}/save` y `DELETE /boards/{id}/images/{image}`.
- **Saved images personales:** tabla `saved_images` con `unique(user_id, image_id)` para la colección "guardadas" del usuario, independiente de los boards.

#### Panel de administración

- Tres vistas dedicadas en [`src/pages/admin/`](frontend/frontend-moodly/src/pages/admin): `AdminUsers`, `AdminImages`, `AdminBoards`, con sidebar común (`AdminSidebar`).
- Acceso restringido por `AdminRoute` (frontend) + middleware `admin` (backend), defensa en doble capa.
- Todas las operaciones usan los endpoints de `apiResource` ya protegidos por `auth:sanctum + admin`.

## 4. Mejoras / propuestas futuras

- **Login social con Google** (OAuth) — pendiente de integrar.
- **Comentarios en pins** con moderación desde el panel admin.
- **Búsqueda y filtros avanzados** en `/explore` (por tag, color dominante, autor).
- **Sistema de seguidores** entre usuarios.
- **Compartir boards públicos** mediante enlace o invitación.
- **Drag & drop** para reordenar imágenes dentro de un board.
- **Modo oscuro** persistido en `localStorage`.
- **Notificaciones** in-app con WebSockets (Laravel Reverb) cuando alguien interactúa con tu contenido.
- **CDN** sobre el bucket S3 para servir imágenes optimizadas.
- **PWA**: instalable, offline-first, push notifications.
- **Tests E2E** con Playwright o Cypress.
- **Internacionalización (i18n)** — al menos ES/EN.

## 5. Bibliografía

### Frontend

- [React — Documentación oficial](https://react.dev/)
- [React Router — Documentación oficial](https://reactrouter.com/)
- [Vite — Guía oficial](https://vitejs.dev/guide/)
- [Axios — Documentación](https://axios-http.com/docs/intro)
- [ESLint — Guía oficial](https://eslint.org/docs/latest/)
- [MDN Web Docs — JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript)

### Backend

- [Laravel 12 — Documentación oficial](https://laravel.com/docs/12.x)
- [Laravel Sanctum](https://laravel.com/docs/12.x/sanctum)
- [Eloquent ORM](https://laravel.com/docs/12.x/eloquent)
- [PHP 8 — Manual oficial](https://www.php.net/docs.php)
- [MySQL 8 — Documentación](https://dev.mysql.com/doc/)
- [PostgreSQL — Documentación](https://www.postgresql.org/docs/)
- [Flysystem AWS S3 v3](https://flysystem.thephpleague.com/docs/adapter/aws-s3-v3/)

### Infraestructura y herramientas

- [Docker — Documentación oficial](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Vercel — Documentación](https://vercel.com/docs)
- [Render — Documentación](https://render.com/docs)
- [Supabase — Documentación](https://supabase.com/docs)
- [AWS S3 — Documentación](https://docs.aws.amazon.com/s3/)
- [Figma — Help Center](https://help.figma.com/)
- [Git — Documentación oficial](https://git-scm.com/doc)
- [GitHub Docs](https://docs.github.com/)

---

## Puesta en marcha local

### Opción A — Docker (recomendada)

```bash
# 1. Clonar el repositorio
git clone https://github.com/lsallop3012/Moodly-TFG.git
cd Moodly-TFG

# 2. Variables de entorno
cp backend/.env.example backend/.env
cp docker/.env.example docker/.env   # HTTP_PORT, MYSQL_PORT, PMA_PORT, DB_*

# 3. Levantar contenedores (web + db + phpmyadmin)
cd docker
docker compose up -d --build

# 4. Migraciones y seeders
docker compose exec web php artisan migrate --seed

# Backend disponible en http://localhost:<HTTP_PORT>
# phpMyAdmin   en http://localhost:<PMA_PORT>
```

### Opción B — Backend nativo + Frontend Vite

```bash
# Backend (Laravel)
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve            # http://localhost:8000

# Frontend (Vite)
cd ../frontend/frontend-moodly
npm install
# crea .env con: VITE_API_URL=http://localhost:8000/api
npm run dev                  # http://localhost:5173
```

---

