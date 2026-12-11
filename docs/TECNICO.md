# Documentación técnica

**Diagnóstico Organizacional LinkTIC**: la encuesta interna y anónima de percepción organizacional (10 componentes), el panel de administración que la analiza y la API que sirve a los dos, en un solo proyecto de Next.js desplegado en Vercel, con la base en Supabase.

- Reglas de trabajo: `AGENTS.md`.
- Especificación funcional (instrumento, fórmulas, KPIs y supuestos): `docs/Contexto.md`. Si el código no cuadra con ese documento, el documento manda.
- Manual técnico con el detalle de cada pieza: `docs/PROYECTO.md`.
- Variables: `docs/VARIABLES-DE-ENTORNO.md`. Despliegue: `docs/DESPLIEGUE.md`. Línea gráfica: `docs/MARCA.md`.

## Arquitectura

- **Stack:** Next.js 16.3.8 (App Router, `src/proxy.ts`), React 19.2.8, TypeScript 6.0.3, Tailwind CSS 4 (configuración CSS-first en `globals.css`), Recharts 3, TanStack Query 5, react-hook-form con zod 4, Prisma 7.9.1 con `@prisma/adapter-pg`, `jose` (JWT), `exceljs` y `csv-stringify`, y Vitest 5. Node 24.x (`engines`). Paquetes con npm (`package-lock.json`).
- **Un solo proyecto** (desde el 2026-10-08, cuando se retiró la API de NestJS):
  - pantallas en `src/app`;
  - API en `src/app/api/v1`, un `route.ts` delgado por ruta que valida con zod y llama a `src/server`;
  - lógica de servidor en `src/server` (servicios, reglas, indicadores, KPIs, sesión). Nunca se importa desde un componente de cliente;
  - `src/lib` es lo que corre en el navegador y solo habla con `/api/v1`.
- **Datos:** PostgreSQL en Supabase, esquema `mod_encuestas` (fijo en `src/server/env.ts`, `DATABASE_SCHEMA`), por Prisma. El runtime usa el pooler en modo transacción (6543) y el CLI el modo sesión (5432). TLS exigido contra cualquier host remoto. Todas las tablas tienen RLS sin políticas y sin privilegios para `anon` y `authenticated` (migración `0004`); el test `prisma/migrations.spec.ts` exige RLS en toda tabla nueva. El navegador nunca habla con Supabase.
- **Encuesta:**
  - el wizard lo dirige el catálogo (`GET /survey/schema`): añadir una pregunta no toca React;
  - la validación del cliente se genera del catálogo (`zod-schema-builder.ts`) y es un espejo de las 9 reglas del servidor, que revalida siempre;
  - el borrador vive en el servidor; el navegador guarda solo su `draftToken`;
  - la identificación (documento, cargo, proceso y subproceso) se pide en `IdentityDialog` y se verifica contra la nómina (`colaboradores`): una respuesta por persona, y el documento se borra al enviar;
  - cuatro bloques de color con `data-phase` y los tokens `--phase-*`.
- **Panel:** cada vista es un cascarón estático que trae sus datos en el cliente con React Query, sin caché. Los indicadores son funciones puras. La cohorte mínima (`MIN_COHORT_SIZE`, 4) se aplica en el orquestador (`applyCohort`) a toda respuesta analítica, salvo `/admin/monitoring` y `/admin/quality`. Las conclusiones son determinísticas y viven en `src/lib/insights.ts`. Los filtros globales van en `sessionStorage`.
- **Sesión del panel:** el token único (`ADMIN_ACCESS_TOKEN`) se canjea en `/auth/login` por un JWT HS256 en una cookie `httpOnly`; comparación en tiempo constante y doble límite de intentos (ráfagas en memoria y contador en `admin_audit_log`). `proxy.ts` valida firma y vigencia sobre `/admin/*`, pero la autoridad son los route handlers.
- **Seguridad de la API:** cabeceras en `next.config.ts` sobre `/api/v1` (las que ponía `helmet`). IPs y user agents se guardan hasheados con `HASH_SALT`. `robots` en `noindex`.

Detalle y razones de cada decisión: `docs/PROYECTO.md`. Mapa de carpetas: `docs/PROYECTO.md` (Estructura).

## Pantallas

| Ruta | Propósito |
|---|---|
| `/` | La encuesta: bienvenida, identificación y wizard de 10 componentes en cuatro bloques |
| `/gracias` | Confirmación de envío |
| `/login` | Canje del token por la cookie de sesión |
| `/admin` | Resumen ejecutivo: el diagnóstico en una lectura |
| `/admin/indices` | Los índices, sus pesos, lo que cada uno le resta al IMC y el NPS por área |
| `/admin/componentes` | Cada componente por área de origen y por nivel de cargo |
| `/admin/preguntas` | Las 33 afirmaciones 0-10 una por una: distribución, neto y consenso |
| `/admin/mapa` | Mapa de relacionamiento: plano da/recibe, brecha, aspectos, influencias y matriz |
| `/admin/interaccion` | Red de interacción: demanda, áreas críticas, frecuencia, valor contra fortalecer |
| `/admin/cualitativo` | Nube de ideas, obstáculos y motivos |
| `/admin/areas` y `/admin/areas/[area]` | Todas las áreas por gestión y la ficha de cada una |
| `/admin/metodologia` | Fuentes, fórmulas, pesos, semáforo, anonimato y calidad del corte |
| `/admin/respuestas` | Monitoreo en vivo de la recolección y el listado |

## API (`/api/v1`)

28 archivos de ruta y 30 endpoints. El contrato es el que tenía la API de NestJS: mismas rutas, cuerpos, estados y forma de error.

| Grupo | Rutas | Sesión |
|---|---|---|
| Encuesta | `GET /survey/schema`, `POST /responses`, `GET /responses/:draftToken`, `PATCH /responses/:draftToken/step/:componentId`, `POST /responses/:draftToken/submit` | Públicas; `POST /responses` limitado a 10/min por IP |
| Autenticación | `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` | `login` público con límite de intentos |
| Panel | `GET /admin/{overview, indicators, components, items, relationship-map, influence, network, nps, indices-by-area, indices-by-role, qualitative, quality, monitoring, responses}` y `GET /admin/areas/:code` | Sesión de admin |
| Configuración y campañas | `GET/PUT /admin/weights`, `GET/POST /admin/campaigns`, `PATCH /admin/campaigns/:id/close`, `PATCH /admin/qualitative/answers/:id/theme` | Sesión de admin; las escrituras quedan auditadas |
| Exportación | `GET /admin/export?format=csv\|xlsx` | Sesión de admin; auditada; por streaming, `maxDuration = 60` |

- Toda respuesta analítica va envuelta en `{ data, meta: { n, insufficient, minCohortSize, generatedAt } }`, con `data: null` si el corte no alcanza la cohorte.
- `POST /responses` rechaza el documento con 404 (`reason: NO_REGISTRADO`) o 409 (`reason: YA_PARTICIPO`).
- La forma de los errores es contrato: `{ statusCode, message, error }` o el objeto con detalle (`violations`, `missing`, `retryAfterSeconds`). Un error no controlado responde 500 genérico.

Parámetros, filtros comunes y respuestas: `docs/PROYECTO.md` (La API).

## Modelo de datos

12 tablas en `prisma/schema.prisma`, esquema `mod_encuestas`. Migraciones `0001_init` a `0005_colaboradores`.

| Grupo | Tablas |
|---|---|
| Catálogo | `procesos` (gestiones), `areas` (subprocesos), `components`, `questions`, `question_options` |
| Nómina | `colaboradores` |
| Campañas y respuestas | `campaigns`, `survey_responses`, `answers` |
| Configuración | `indicator_weights`, `indicator_thresholds` |
| Auditoría | `admin_audit_log` |

El catálogo del instrumento (16 gestiones, 53 subprocesos, 10 componentes y 44 preguntas) vive en `prisma/catalog.ts` y se siembra con `npm run prisma:seed`, que es idempotente.

## Dependencias externas

Solo nombres lógicos y origen; **nunca** credenciales.

| Servicio | Uso | Configuración |
|---|---|---|
| Supabase (PostgreSQL, `ca-central-1`) | Base de datos del sistema, esquema `mod_encuestas` | Integración de Vercel o `DATABASE_URL` / `DIRECT_URL` |
| Vercel | Hosting de pantallas y API; funciones en `yul1` (Montreal), junto a la base | `vercel.json`, proyecto conectado al repositorio |
| GitHub | Repositorio (`origin`: `LinkTic-BI-Analytics/dev-front-diagnostico-organizacional`) | Ver en `docs/PENDIENTES.md` la confirmación del repositorio conectado a Vercel |
| ERP de LinkTIC | Nómina de colaboradores, por export CSV cargado a mano | `npm run prisma:colaboradores -- <archivo.csv> [--aplicar]`; no hay integración en línea |

## Configuración

12 variables, todas de servidor salvo las dos `NEXT_PUBLIC_`. Se leen solo en `src/server/env.ts`, al usarse y no al importarse, así que el build pasa sin variables. `.env.local` no se versiona y **apunta a la base real**: los scripts de Prisma lo leen igual que Next. Detalle y diagnóstico en `docs/VARIABLES-DE-ENTORNO.md`.

| Variable | Para qué | Obligatoria |
|---|---|---|
| `DATABASE_URL` | Cadena del runtime (pooler 6543) | Sí, salvo con la integración de Vercel (`POSTGRES_PRISMA_URL`) |
| `DIRECT_URL` | Cadena del CLI de Prisma (5432) | Para migrar y sembrar, salvo con la integración (`POSTGRES_URL_NON_POOLING`) |
| `ADMIN_ACCESS_TOKEN` | Token del panel | Sí |
| `JWT_SECRET` | Firma de la sesión | Sí |
| `HASH_SALT` | Sal de los hashes de IP y user agent | Sí |
| `JWT_EXPIRES_IN` / `COOKIE_NAME` | Vigencia (`8h`) y nombre de la cookie (`linktic_admin_session`) | No |
| `MIN_COHORT_SIZE` | Mínimo de respuestas para publicar un corte (4) | No |
| `LOGIN_RATE_LIMIT` / `LOGIN_RATE_WINDOW_MINUTES` | Intentos fallidos por IP (5) en la ventana (15 min) | No |
| `NEXT_PUBLIC_APP_NAME` / `NEXT_PUBLIC_SUPPORT_EMAIL` | Declaradas, sin consumir | No |

## Despliegue

- **Un proyecto de Vercel conectado a GitHub:** un push a `main` despliega a producción y cada rama o pull request genera un preview. El build es `npm run build` (`prisma generate && next build`) y no necesita base de datos.
- **Base:** Supabase conectada al proyecto desde Vercel, que inyecta las cadenas. Las migraciones se aplican a mano con `npm run prisma:deploy` (usa `DIRECT_URL`). Cada migración debe ser compatible con el código anterior: volver a un despliegue anterior en Vercel no la revierte.
- **Entornos:** local en `http://localhost:3000` (la API en `/api/v1`) y producción en Vercel, en la URL `*.vercel.app` del proyecto o en un subdominio de LinkTIC (`docs/DESPLIEGUE.md`, Dominio propio).
- Paso a paso, lista de verificación antes de abrir la recolección y comprobaciones después de desplegar: `docs/DESPLIEGUE.md`. Lo que falta para abrir la recolección: `docs/PENDIENTES.md`.

## Verificación

```bash
npm run typecheck && npm run lint && npm test && npm run build && npx prisma validate
```

- `npm test`: 260 tests en 19 archivos con Vitest, sin base de datos ni navegador (2026-12-11). Los de indicadores llevan el cálculo a mano junto a cada valor esperado.
- Para probar migraciones o la siembra sin tocar la base real, una base local de `prisma dev` con su cadena en la misma línea del comando: `docs/PROYECTO.md` (Probar contra una base local).

## Decisiones

No hay carpeta de decisiones. Las vigentes están en `docs/PROYECTO.md` (Decisiones de producto y privacidad, Decisiones que explican la interfaz y Tres decisiones que explican la forma del código) y en `docs/Contexto.md` §11, con los supuestos que LinkTIC debe confirmar. Las principales:

| Tema | Decisión |
|---|---|
| Arquitectura | Un solo proyecto de Next.js con la API dentro (2026-10-08); sin backend aparte |
| Anonimato | No se pide el nombre; área y cargo obligatorios; ningún corte con menos de 4 respuestas; el documento solo verifica la nómina y no queda unido a las respuestas |
| Acceso al panel | Token compartido, como lo pidió LinkTIC, canjeado por un JWT en cookie `httpOnly` |
| Base de datos | Solo el servidor la lee, por Prisma; RLS en todas las tablas; esquema propio `mod_encuestas` |
| Línea gráfica | La de *Prospectiva LinkTIC*, con Geist y solo tema claro; el logotipo sigue el Manual de Marca (`docs/MARCA.md`) |
| TypeScript | 6.0.3, no la 7 (sin API programática) |
