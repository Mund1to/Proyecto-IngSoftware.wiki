# Arquitectura de SIPU

SIPU es un monorepo con dos aplicaciones que se despliegan por separado:

- **Frontend:** aplicación de una sola página (SPA) en React 18, Vite, TypeScript y Tailwind 4, publicada en **Vercel**. Está organizada por funcionalidades.
- **Backend:** API REST en Node.js 20 y Express 5, publicada en **Render**. Es un **monolito modular**: un solo servicio con el código dividido en módulos por funcionalidad.
- **Base de datos:** PostgreSQL en **Render**. Guarda los datos y también los archivos (hojas de vida, fotos y documentos de verificación) como `BYTEA`.
- **Correo:** Resend, para la recuperación de contraseña y los avisos del proceso de selección.

## 1. Diagrama de despliegue y componentes

```mermaid
flowchart LR
    U["Usuario<br/>(estudiante, externo, empresa,<br/>funcionario, administrador)"]

    subgraph GH["GitHub"]
        REPO["Repositorio<br/>Mund1to/Proyecto-IngSoftware"]
        CI["GitHub Actions<br/>pruebas, typecheck y build"]
    end

    subgraph VERCEL["Vercel"]
        SPA["Frontend SPA<br/>React 18 + Vite + TypeScript + Tailwind 4<br/>app/ → features/ → shared/"]
    end

    subgraph RENDER["Render"]
        subgraph API["Web Service: API REST (Node 20 + Express 5)"]
            MW["Middleware<br/>cabeceras de seguridad, CORS, JSON,<br/>JWT, roles, límite de peticiones"]
            MOD["Módulos<br/>auth · profile · offers · applications ·<br/>verifications · convocatorias · stats · admin"]
            CORE["core/<br/>config · database · http · mail · security"]
        end
        DB[("PostgreSQL<br/>datos + archivos (BYTEA)<br/>schema.sql + migraciones")]
    end

    MAIL["Resend<br/>correos transaccionales"]

    U -->|HTTPS| SPA
    SPA -->|"fetch JSON /api/*<br/>Authorization: Bearer JWT"| MW
    MW --> MOD
    MOD --> CORE
    CORE -->|"pg (SSL)"| DB
    CORE -->|"API HTTPS"| MAIL
    MAIL -.->|"recuperación de contraseña,<br/>avisos de postulación"| U

    REPO -->|"push / pull request"| CI
    REPO -->|"deploy automático de main"| SPA
    REPO -->|"deploy automático de main"| API
```

- El navegador descarga el frontend desde Vercel y habla con la API solo por HTTPS y JSON.
- La API es el único componente que accede a la base. Al arrancar crea el esquema si la base está vacía y aplica las migraciones pendientes.
- Cada push a `main` despliega Render y Vercel. GitHub Actions corre las pruebas en cada push a `main` o `develop` y en cada pull request.

## 2. Backend: capas de cada módulo

```mermaid
flowchart LR
    R["*.routes.js<br/>URL, autenticación y roles"] --> C["*.controller.js<br/>lee la petición y arma la respuesta"]
    C --> S["*.service.js<br/>reglas de negocio"]
    S --> P["*.repository.js<br/>único archivo con SQL"]
    P --> DB[(PostgreSQL)]
    S -.-> D["*.domain.js / *.rules.js<br/>reglas puras, sin base de datos"]
```

| Capa | Responsabilidad |
| --- | --- |
| `routes` | Declara las URL y los middlewares de autenticación (`authenticate`) y roles (`requireRole`). |
| `controller` | Lee la petición y arma la respuesta. No contiene lógica. |
| `service` | Reglas de negocio. No conoce Express ni SQL. Lanza errores HTTP (400, 403, 404, 409). |
| `repository` | Único lugar con SQL. Las operaciones de varios pasos van en una transacción (`withTransaction`). |
| `domain` / `rules` | Constantes y validaciones puras, probadas sin base de datos. |

Lo común a todos los módulos está en `src/core/`: variables de entorno, conexión y migraciones, utilidades HTTP, correo, middlewares y la regla de contraseñas.

| Módulo | Ruta | Funcionalidad |
| --- | --- | --- |
| `auth` | `/api/auth` | Registro, inicio de sesión con JWT y recuperación de contraseña |
| `profile` | `/api/profile` | Cuenta, perfiles, hoja de vida, foto y archivos |
| `offers` | `/api/offers` | Ofertas, recomendaciones y papelera de ofertas canceladas |
| `applications` | `/api/applications` | Postulaciones y proceso de selección |
| `verifications` | `/api/verifications` | Verificación documental de empresas |
| `convocatorias` | `/api/convocatorias` | Convocatorias públicas |
| `stats` | `/api/stats` | Estadísticas de empleo |
| `admin` | `/api/admin` | Gestión de usuarios y roles |

## 3. Frontend: capas

```mermaid
flowchart LR
    A["app/<br/>armazón: App, rutas con #,<br/>sesión, menú"] --> F["features/&lt;funcionalidad&gt;/<br/>pantallas, *.api.ts, *.model.ts"]
    F --> SH["shared/<br/>cliente HTTP, componentes UI,<br/>utilidades, imágenes"]
    A --> SH
```

- Las funcionalidades llevan el mismo nombre que los módulos del backend: `features/applications/` corresponde a `modules/applications/`.
- `shared/` no importa nada de `app/` ni de `features/`, y una funcionalidad no importa las pantallas de otra. Una prueba automática (`architecture.test.ts`) vigila estas reglas.
- Los valores que comparten frontend y backend (tipos de oferta, estados, etapas del proceso de selección, regla de contraseña) se comprueban con pruebas de contrato (`contracts.test.ts`).

## 4. Flujo de una petición

Ejemplo: una empresa cambia la etapa de una postulación.

```mermaid
sequenceDiagram
    autonumber
    participant N as Navegador (React)
    participant R as routes + middleware
    participant C as controller
    participant S as service
    participant P as repository
    participant DB as PostgreSQL

    N->>R: PATCH /api/applications/:id/status (Bearer JWT)
    R->>R: authenticate + requireRole
    R->>C: petición autenticada
    C->>S: datos validados de la petición
    S->>S: reglas de negocio (applications.domain.js)
    S->>P: withTransaction(...)
    P->>DB: UPDATE postulaciones + INSERT postulacion_eventos
    DB-->>P: filas
    P-->>S: resultado
    S-->>C: postulación actualizada
    C-->>N: 200 { ok: true, ... }
    Note over S,C: Un HttpError (400, 403, 404, 409) se convierte en { ok: false, message }
```

## 5. Seguridad

- Contraseñas con `bcrypt`; sesión con JWT firmado con `JWT_SECRET`.
- Permisos por rol en cada ruta (`USUARIO`, `FUNCIONARIO_PUBLICO`, `ADMINISTRADOR`) y comprobación de dueño en el servicio (una empresa solo ve sus ofertas y postulantes).
- Límite de peticiones en el inicio de sesión, cabeceras de seguridad, CORS configurable y rechazo de texto con codificación inválida.
- Todas las consultas SQL usan parámetros; no se concatena texto del usuario.

La guía completa, con qué archivos tocar para cambiar de tecnología, está en [`docs/arquitectura.md`](https://github.com/Mund1to/Proyecto-IngSoftware/blob/main/docs/arquitectura.md).
