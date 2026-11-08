# Pruebas

SIPU combina pruebas automatizadas, que corren en cada cambio, con verificaciones manuales sobre el producto desplegado.

## 1. Resumen

| Tipo | Herramienta | Cantidad | Qué cubre |
| --- | --- | --- | --- |
| Integración de la API | `node:test` + supertest + PostgreSQL real | 221 (backend) | Cada endpoint con su base de datos: permisos, validaciones y reglas de negocio |
| Unitarias del backend | `node:test` | incluidas en las 221 | Reglas puras: puntaje de recomendación, validación de archivos, paginación, contraseñas, etapas del proceso de selección |
| Componentes y pantallas | Vitest + Testing Library | 158 (frontend) | Pantallas por rol, formularios, filtros, navegación y manejo de errores |
| Arquitectura | Vitest | incluidas en las 158 | Que las capas del frontend no se importen al revés |
| Contrato frontend–backend | Vitest | incluidas en las 158 | Que las constantes compartidas (tipos de oferta, estados, etapas, regla de contraseña) coincidan en los dos lados |
| Tipos | TypeScript (`tsc --noEmit`) | todo el frontend | Errores de tipos y código sin uso |
| Integración continua | GitHub Actions | cada push y pull request | Corre todo lo anterior y el build de producción |
| Manuales | Navegador y API desplegada | ver sección 4 | Flujos completos entre roles en producción |

## 2. Pruebas automatizadas

### Backend (`backend/tests/`)

| Archivo | Qué prueba |
| --- | --- |
| `auth.test.js` | Registro, inicio de sesión, token y sesión, perfil |
| `offers.test.js` | Creación, consulta, edición y cancelación de ofertas; requisitos estructurados |
| `offerTrash.test.js` | Papelera de ofertas: cancelar con motivo, restaurar y borrado definitivo |
| `applications.test.js` | Postulaciones, hoja de vida enviada con cada postulación, gestión por la empresa y proceso de selección |
| `fase6.test.js` | Hoja de vida en base de datos, archivos, recuperación de contraseña y ofertas de formación |
| `verifications.test.js` | Verificación documental de empresas y bandeja de revisión |
| `admin.test.js` | Gestión de usuarios y roles, verificación de organizaciones, convocatorias y estadísticas |
| `app.test.js` | Infraestructura: salud, cabeceras, CORS y migraciones |
| `unit.test.js` | Reglas puras sin base de datos |

Las pruebas crean una base aparte cuyo nombre termina en `_test` y la vacían en cada ejecución; nunca tocan la base de desarrollo.

### Frontend (`frontend/src/test/`)

| Archivo | Qué prueba |
| --- | --- |
| `screens.test.tsx` | Pantallas de cada rol: inicio de sesión, tableros, formulario de ofertas por pasos, proceso de selección, papelera |
| `navigation.test.tsx` | Rutas con `#`, botón Atrás y permisos de cada pantalla por rol |
| `offerForm.test.ts` | Validación por pasos del formulario de oferta |
| `selection.test.ts` | Etapas permitidas del proceso de selección |
| `lib.test.ts` | Cliente HTTP, formato de fechas y tamaños, contraseñas |
| `architecture.test.ts` | Reglas de dependencias entre capas |
| `contracts.test.ts` | Constantes compartidas con el backend |

### Cómo ejecutarlas

```bash
cd backend
npm test

cd ../frontend
npm run typecheck
npm test
```

### Integración continua

`.github/workflows/ci.yml` corre en cada push a `main` o `develop` y en cada pull request:

- **Backend:** `npm test` contra un PostgreSQL 16 de servicio.
- **Frontend:** `npm run typecheck`, `npm test` y `npm run build`.

Un pull request con pruebas en rojo no se fusiona.

## 3. Resultado de la última ejecución

| Suite | Resultado |
| --- | --- |
| Backend | 221 de 221 pasan |
| Frontend | 158 de 158 pasan |
| Typecheck | Sin errores |

## 4. Pruebas extremas

Dos archivos prueban lo absurdo, lo obvio y lo que nadie haría. La regla es que la aplicación nunca responda 500, nunca filtre datos de otro usuario y nunca ejecute HTML recibido.

**API (`backend/tests/extremas.test.js`, 71 pruebas):**

- JSON roto, cuerpos de más de 1 MB, Content-Type falso, rutas y métodos inexistentes, intento de contaminar prototipos (`__proto__`).
- Registro y login con tipos absurdos (`null`, arreglos, objetos, `{ $gt: '' }`), inyección SQL, correos inválidos, contraseñas débiles o de más de 72 bytes, 25 registros simultáneos con el mismo correo.
- Tokens falsos, vencidos, firmados con otro secreto, con `alg: none`, con el rol cambiado, de usuarios desactivados o borrados.
- Identificadores absurdos (`abc`, `-1`, `1.5`, `99999999999999999999`, `1;DROP TABLE`) en las 24 rutas con id.
- Permisos cruzados: un estudiante haciendo cosas de empresa o de administrador, una empresa tocando ofertas y postulantes de otra, un candidato tocando la postulación de otro.
- Ofertas, postulaciones, entrevistas, calificaciones, notas, archivos, perfil, administración, convocatorias y verificaciones con datos imposibles, y operaciones simultáneas sobre la misma oferta o postulación.

**Interfaz (`frontend/src/test/extremas.test.tsx`, 55 pruebas):**

- Cada pantalla de los 5 roles con la API respondiendo vacío, nulos, datos absurdos, 400 registros, error 500, HTML, sin red y 401.
- Enlaces `#` imposibles (`#%E0%A4%A`, `#__proto__`, `#oferta/-1`, 5000 caracteres) y cien cambios de `#` seguidos.
- `localStorage` dañado o bloqueado por el navegador.
- Diez clics seguidos en Ingresar, correos gigantes o con HTML, servidor caído durante el login.

**Bugs encontrados y corregidos:**

| Bug | Corrección |
| --- | --- |
| El carácter nulo (`\u0000`) en un texto daba error 500 en registro, cartas, perfil, búsqueda de usuarios y convocatorias | Se rechaza con 400 |
| Textos más largos que su columna o números fuera de rango daban 500 | Responden 400 con un mensaje claro |
| Se aceptaban correos como `<a>@b.co`, `a@b.c` o `a..b@c.co`, y uno de más de 254 caracteres daba 500 | Formato estricto y límite de 254 |
| bcrypt ignora lo que pasa de 72 bytes: otra contraseña larga con el mismo inicio servía para entrar | Máximo de 72 bytes en el registro, el login y el formulario |
| El login decía "usuario inactivo" antes de revisar la contraseña | Revisa la contraseña primero |
| Un encabezado `Authorization` con texto de más se aceptaba | Debe ser exactamente `Bearer <token>` |
| El administrador podía quitarse su propio rol | Responde 409, igual que al desactivarse |
| La calificación aceptaba `"5"`, `[3]` y `true`; una nota `{}` se guardaba como `[object Object]` | Solo números y texto |
| Cancelar y restaurar a la vez la misma oferta daba 500 | Responde 409 |
| Un `#` con `%` suelto rompía la aplicación y `#__proto__` se tomaba como pantalla | Se ignoran y se va al inicio del rol |
| Estadísticas, verificación, bandeja de solicitudes y convocatorias se rompían si la API mandaba un campo con otro tipo | Normalizan la respuesta |

## 5. Pruebas manuales en producción

Verificación de la API desplegada:

| Prueba | Esperado |
| --- | --- |
| `GET /api/health` | 200 `{"service":"sipu-backend","status":"ok"}` |
| `GET /api/db-check` | 200 `{"ok":true,...}` |
| `GET /api/offers` y `/api/convocatorias` | 200 con la lista pública |
| `POST /api/auth/login` con credenciales falsas | 401 "Credenciales inválidas." |
| `GET /api/admin/users` sin token | 401 |
| Petición desde el dominio de Vercel | Cabecera `access-control-allow-origin` presente |

Flujos de punta a punta en el navegador:

1. Registro e inicio de sesión de estudiante, candidato externo y empresa.
2. La empresa publica una oferta con el formulario por pasos.
3. El candidato se postula con su hoja de vida.
4. La empresa revisa al postulante, lo cita a entrevista y lo acepta o descarta; el candidato ve cada cambio en su historial.
5. La empresa cancela una oferta: pasa a **Canceladas**, el candidato ve el aviso y la empresa puede restaurarla.
6. La empresa envía su verificación documental y el administrador la aprueba o rechaza.
7. El administrador asigna roles desde **Usuarios**.
8. Recuperación de contraseña por correo.
