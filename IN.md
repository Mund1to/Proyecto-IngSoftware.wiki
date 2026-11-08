# Guía de instalación

Cómo dejar SIPU funcionando en un computador nuevo, con su propia base de datos local. La misma guía está en el [README del repositorio](https://github.com/Mund1to/Proyecto-IngSoftware#instalaci%C3%B3n-en-un-computador-nuevo).

## 1. Instalar las herramientas

| Herramienta | Versión | Para qué |
| --- | --- | --- |
| [Git](https://git-scm.com/downloads) | cualquiera reciente | Descargar el código |
| [Node.js](https://nodejs.org/) (incluye npm) | 20 o superior (npm 10 o superior) | Ejecutar la API y el frontend |
| [PostgreSQL](https://www.postgresql.org/download/) | 15 o superior | Base de datos. Anote la contraseña del usuario `postgres` que pide el instalador. |
| pgAdmin (opcional) | viene con el instalador de PostgreSQL en Windows | Ver las tablas con interfaz gráfica |

Compruebe las versiones en una terminal:

```bash
git --version
node --version
npm --version
psql --version
```

En Windows, si `psql` no se reconoce, agregue `C:\Program Files\PostgreSQL\<versión>\bin` a la variable `Path` o use pgAdmin en el paso 3.

## 2. Descargar el código

```bash
git clone https://github.com/Mund1to/Proyecto-IngSoftware.git
cd Proyecto-IngSoftware
```

## 3. Crear la base de datos

Cree una base vacía llamada `sipu`:

```bash
psql -U postgres -c "CREATE DATABASE sipu;"
```

Con pgAdmin: clic derecho en **Databases** → **Create** → **Database...** → nombre `sipu`.

No hace falta crear tablas: la API crea el esquema y aplica las migraciones la primera vez que arranca.

## 4. Configurar la API

Copie el archivo de variables de ejemplo:

```bash
cd backend
cp .env.example .env              # macOS, Linux o Git Bash
copy .env.example .env            # Windows (cmd)
Copy-Item .env.example .env       # Windows (PowerShell)
```

Abra `backend/.env` y ajuste al menos estas dos variables:

| Variable | Valor |
| --- | --- |
| `DATABASE_URL` | `postgresql://postgres:<su-contraseña>@localhost:5432/sipu` |
| `JWT_SECRET` | Cualquier texto largo y aleatorio. Para generarlo: `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"` |

Las demás pueden quedar como están. Sin `RESEND_API_KEY` no se envían correos: el enlace de recuperación de contraseña se muestra en la consola de la API. La tabla completa de variables está en [`backend/README.md`](https://github.com/Mund1to/Proyecto-IngSoftware/blob/main/backend/README.md).

## 5. Iniciar la API

En la misma terminal, dentro de `backend`:

```bash
npm install
npm run dev
```

La consola debe mostrar `Schema created successfully` la primera vez y luego `SIPU backend listening on port 3000`. Compruébelo en `http://localhost:3000/api/health` y `http://localhost:3000/api/db-check`.

## 6. Iniciar el frontend

Abra una segunda terminal desde la raíz del repositorio:

```bash
cd frontend
npm install
npm run dev
```

Abra la URL que muestra Vite, normalmente `http://localhost:5173`. En desarrollo el frontend usa `http://localhost:3000/api`; para apuntar a otra API, cree `frontend/.env.local` con `VITE_API_URL=<url-de-la-api>/api`.

## 7. Crear el primer administrador

El registro público solo otorga el rol `USUARIO`. Registre una cuenta desde la aplicación y, en la carpeta `backend`, ejecute:

```bash
npm run grant-role -- correo@dominio.com ADMINISTRADOR
```

Cierre sesión y vuelva a entrar. Desde la pantalla **Usuarios**, el administrador asigna los demás roles.

## 8. Ejecutar las pruebas

```bash
cd backend
npm test        # 221 pruebas de la API contra PostgreSQL, incluidas 71 extremas

cd ../frontend
npm run typecheck
npm test        # 158 pruebas con Vitest y Testing Library, incluidas 55 extremas y las de arquitectura y contrato
```

Las pruebas del backend crean solas una base aparte cuyo nombre termina en `_test` (por defecto `sipu_test`) y la vacían en cada ejecución; nunca tocan la base `sipu`. Para usar otra, defina `TEST_DATABASE_URL` en `backend/.env`. GitHub Actions (`.github/workflows/ci.yml`) ejecuta estas pruebas, el typecheck y el build en cada push a `main` o `develop` y en cada pull request.

## Problemas frecuentes

| Síntoma | Causa y solución |
| --- | --- |
| `password authentication failed for user "postgres"` | La contraseña de `DATABASE_URL` no coincide con la de PostgreSQL. |
| `database "sipu" does not exist` | Falta el paso 3. |
| `ECONNREFUSED 127.0.0.1:5432` | PostgreSQL no está encendido. En Windows, inicie el servicio `postgresql-x64-<versión>` desde **Servicios**. |
| `EADDRINUSE :::3000` | Otro proceso usa el puerto 3000. Ciérrelo o cambie `PORT` en `.env`. |
| El frontend muestra "No se pudo conectar con el servidor" | La API no está corriendo o `VITE_API_URL` apunta a otra dirección. |
| No llega el correo de recuperación | Sin `RESEND_API_KEY` el enlace aparece en la consola de la API. |

## Estructura de la base de datos

Consulte [`docs/database-schema.md`](https://github.com/Mund1to/Proyecto-IngSoftware/blob/main/docs/database-schema.md) para el modelo y las decisiones de diseño. Las tablas se crean desde `backend/database/schema.sql`, y los cambios posteriores van en migraciones idempotentes en `backend/database/migrations/`.

