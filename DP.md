# Despliegue

| Componente | Servicio | URL |
| --- | --- | --- |
| Aplicación web | Vercel | https://frontend-theta-two-21.vercel.app |
| API REST | Render (Web Service) | https://proyecto-ingsoftware-m4f3.onrender.com/api |
| Base de datos | Render (PostgreSQL) | Privada, solo la usa la API |
| Código | GitHub | https://github.com/Mund1to/Proyecto-IngSoftware |

Cada push a `main` despliega automáticamente la API en Render y el frontend en Vercel. Los secretos se configuran en cada proveedor y nunca se suben al repositorio.

## 1. Base de datos en Render

1. **New** → **Postgres**. Elija la región y anótela.
2. Copie la **Internal Database URL**; la usa la API.

No hace falta crear tablas: la API crea el esquema y aplica las migraciones al arrancar.

## 2. API en Render

**New** → **Web Service**, conectado al repositorio `Mund1to/Proyecto-IngSoftware`, rama `main`:

| Campo | Valor |
| --- | --- |
| Root Directory | `backend` |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Región | La misma de la base de datos |

Variables de entorno:

| Variable | Valor |
| --- | --- |
| `NODE_ENV` | `production` |
| `DATABASE_URL` | Internal Database URL de la base |
| `JWT_SECRET` | Secreto aleatorio. **Obligatorio**: sin él la API no arranca. |
| `JWT_EXPIRES_IN` | `7d` |
| `CORS_ORIGIN` | Opcional. URL de Vercel; vacío permite cualquier origen. |
| `APP_URL` | URL de Vercel, usada en el enlace de recuperación de contraseña |
| `RESEND_API_KEY` | Clave de Resend. Sin ella no se envían correos. |
| `MAIL_FROM` | Remitente, por ejemplo `SIPU <onboarding@resend.dev>` |

Al terminar, compruebe:

- `/api/health` responde `{"service":"sipu-backend","status":"ok"}`.
- `/api/db-check` responde `{"ok":true,...}`.
- En los logs aparece `Schema created successfully` (base nueva) o `Applied N migration(s)`.

## 3. Frontend en Vercel

1. Importe el mismo repositorio.
2. Configure **Root Directory** `frontend`, **Build Command** `npm run build` y **Output Directory** `dist`.
3. Defina `VITE_API_URL` = `https://<api-render>/api`.
4. Despliegue. Si cambia `VITE_API_URL`, haga **Redeploy**: el valor se fija al compilar.

No ponga secretos en variables `VITE_*`: su contenido es público en el navegador.

## 4. Primer administrador

El registro público solo otorga el rol `USUARIO`. Registre la cuenta en la aplicación y, con la **External Database URL** de Render, ejecute desde `backend`:

```powershell
$env:DATABASE_URL = "<External Database URL>"
npm run grant-role -- correo@dominio.com ADMINISTRADOR
```

## 5. Cambiar de base de datos o de cuenta de Render

La base gratuita de Render vence a los 30 días. Para conservar los datos, respáldelos antes de que venza:

```bash
pg_dump --no-owner --no-acl -Fc "<External URL vieja>" -f sipu-respaldo.dump
pg_restore --no-owner --no-acl --clean --if-exists -d "<External URL nueva>" sipu-respaldo.dump
```

Después:

1. Ponga la Internal URL nueva en `DATABASE_URL` de la API y redespliegue.
2. Si la URL de la API cambió, actualice `VITE_API_URL` en Vercel y `PRODUCTION_API_URL` en `frontend/src/shared/api/client.ts`.
3. Si la base empezó vacía, vuelva a crear el primer administrador.

Una base vencida o suspendida corta las conexiones con `SSL connection has been closed unexpectedly`; en ese estado ya no se puede respaldar.

## 6. Problemas frecuentes

| Síntoma | Causa |
| --- | --- |
| `db-check` responde `ENOTFOUND` | `DATABASE_URL` no tiene una URL válida. |
| La primera petición tarda cerca de un minuto | El plan gratuito de Render apaga la API tras 15 minutos sin uso. |
| El frontend no llega a la API | `VITE_API_URL` incorrecta, falta de Redeploy en Vercel o `CORS_ORIGIN` sin la URL de Vercel. |
| La API no arranca en producción | Falta `JWT_SECRET`. |

La guía detallada está en [`docs/despliegue-render-vercel.md`](https://github.com/Mund1to/Proyecto-IngSoftware/blob/main/docs/despliegue-render-vercel.md).
