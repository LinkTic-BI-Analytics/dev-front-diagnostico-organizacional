# Diagnóstico Organizacional LinkTIC

Digitaliza el **Instrumento de Diagnóstico Organizacional** de LinkTIC: una encuesta interna de
percepción organizacional de 10 componentes que hasta ahora se diligenciaba en papel
([`docs/fuentes/Diagnóstico Organizacional.pdf`](docs/fuentes/)).

- **La encuesta** (`/`), pública y anónima, seccionada por componentes para completarse en
  15 minutos o menos.
- **El panel de administración** (`/admin`), protegido por sesión: indicadores, KPIs, el mapa
  de relacionamiento entre áreas y el monitoreo en vivo de la recolección.
- **La API** (`/api/v1`) que sirve a las dos, en el mismo proyecto.

Es **un solo proyecto de Next.js**, conectado a su repositorio de GitHub y desplegado en
Vercel, con la base de datos en Supabase.

**La especificación funcional es [`docs/Contexto.md`](docs/Contexto.md)** —el instrumento, las
fórmulas, los KPIs y los supuestos—. Si algo del código no cuadra con ese documento, el
documento manda.

- Lo entregado, en orden cronológico: [`docs/EVOLUTIVO.md`](docs/EVOLUTIVO.md) · lo abierto: [`docs/PENDIENTES.md`](docs/PENDIENTES.md)
- Arquitectura, API, variables y despliegue: [`docs/TECNICO.md`](docs/TECNICO.md)

---

## Stack

| Pieza | Versión | Para qué |
|---|---|---|
| Next.js (App Router) | 16.3.8 | Pantallas y API (route handlers); `proxy.ts` sobre `/admin` |
| React | 19.2.8 | Interfaz |
| Prisma + `@prisma/adapter-pg` | 7.9.1 | Acceso a PostgreSQL, migraciones y siembra |
| PostgreSQL | Supabase | Base de datos, conectada al proyecto en Vercel |
| zod · jose | 4.4.3 · 6.2.12 | Validación (navegador y servidor) · sesión JWT |
| Tailwind CSS · Recharts | 4.3.3 · 3.10.1 | Estilos (CSS-first) · gráficas |
| Vitest | 5.0.3 | Tests de la lógica de servidor |
| TypeScript | 6.0.3 | No la 7: su 7.0 salió sin API programática y rompe ESLint type-aware |
| Node.js | 24.x | La versión que usa Vercel (`engines` en `package.json`) |

---

## Arranque local

Requiere Node 20.19 o superior (en Vercel corre 24.x).

```bash
npm install                        # genera también el cliente de Prisma
cp .env.example .env.local         # y complete las variables marcadas [REQUERIDA]
# o, con el proyecto enlazado a Vercel:  npx vercel env pull .env.local

npm run dev                        # http://localhost:3000 — la API en /api/v1
```

Con una base nueva, antes de `npm run dev`:

```bash
npm run prisma:deploy              # crea las tablas (migraciones)
npm run prisma:seed                # siembra el catálogo del instrumento (idempotente)
npm run prisma:simulacion          # opcional: 68 respuestas simuladas para ver el panel
```

El panel está en `http://localhost:3000/login`, con el valor de `ADMIN_ACCESS_TOKEN`.

**`.env.local` apunta a la base real.** Los scripts de Prisma lo leen igual que Next, así que
`prisma:seed`, `prisma:simulacion` y `prisma:deploy` escriben en la base que diga ese archivo.
Para probar sin tocarla, pase la cadena de una base local en la misma línea del comando
(`DATABASE_URL=… DIRECT_URL=… npm run prisma:seed`); el detalle está en
[`docs/PROYECTO.md`](docs/PROYECTO.md#arranque).

---

## Scripts

| Script | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | `prisma generate` + `next build` — es lo que corre Vercel |
| `npm start` | Sirve el build |
| `npm run typecheck` | `tsc --noEmit` sobre todo el proyecto |
| `npm run lint` | ESLint (`eslint-config-next`) |
| `npm test` | Vitest: 260 tests, sin base de datos |
| `npm run prisma:deploy` | Aplica las migraciones pendientes |
| `npm run prisma:seed` | Siembra el catálogo del instrumento |
| `npm run prisma:simulacion` | Siembra las respuestas simuladas |

La tabla completa está en [`docs/PROYECTO.md`](docs/PROYECTO.md#scripts).

---

## Estructura

```
├── src/
│   ├── app/                 pantallas (encuesta, login, panel) y la API en app/api/v1
│   ├── server/              lógica de servidor: servicios, reglas, indicadores, KPIs, sesión
│   ├── components/          interfaz: wizard, gráficas, shell del panel
│   ├── lib/                 lo que corre en el navegador: cliente de la API, lecturas, filtros
│   ├── proxy.ts             sesión sobre /admin/*
│   └── instrumentation.ts   avisos al arrancar
├── prisma/                  schema, migraciones, catálogo, siembra, simulación y limpieza
├── public/                  logotipos
├── docs/                    documentación (ver abajo): EVOLUTIVO, PENDIENTES, TECNICO y el detalle
├── .env.example             plantilla de variables; .env.local no se versiona
├── next.config.ts           cabeceras de seguridad de la API
├── vercel.json              región de las funciones (yul1, junto a la base)
└── AGENTS.md · CLAUDE.md    instrucciones para agentes de código (bloque de Next y reglas del proyecto)
```

---

## Despliegue

**Un proyecto de Vercel conectado al repositorio de GitHub:** cada push a `main` despliega a
producción y cada rama o pull request genera un preview. La base de Supabase se conecta al
proyecto desde Vercel, que inyecta las cadenas de conexión.

Lo mínimo para el primer despliegue: conectar la base, declarar `ADMIN_ACCESS_TOKEN`,
`JWT_SECRET` y `HASH_SALT`, y aplicar las migraciones pendientes con `npm run prisma:deploy`.
El paso a paso —región, Node, variables por ambiente, dominio propio y lista de verificación
antes de abrir la recolección— está en [`docs/DESPLIEGUE.md`](docs/DESPLIEGUE.md).

---

## Verificación

```bash
npm run typecheck && npm run lint && npm test && npm run build && npx prisma validate
```

Si `tsc` se queja de `PageProps`, `LayoutProps` o `RouteContext` tras añadir una ruta,
`npx next typegen` regenera los tipos de ruta.

---

## Estado

- **Lo entregado**, con lo verificado en cada entrega: [`docs/EVOLUTIVO.md`](docs/EVOLUTIVO.md).
- **Lo que falta antes de abrir la recolección real** (RLS en producción, rotar el token del
  panel, borrar las respuestas simuladas, desplegar y probar en un teléfono) y **los supuestos
  que LinkTIC debe confirmar**: [`docs/PENDIENTES.md`](docs/PENDIENTES.md).

---

## Documentación

| Documento | Qué contiene |
|---|---|
| [`docs/EVOLUTIVO.md`](docs/EVOLUTIVO.md) | **Lo entregado**, en orden cronológico, con responsable, detalle técnico y referencia |
| [`docs/PENDIENTES.md`](docs/PENDIENTES.md) | **Lo abierto**: pendientes, recomendaciones, deuda técnica y supuestos por confirmar con LinkTIC |
| [`docs/TECNICO.md`](docs/TECNICO.md) | **El resumen técnico**: arquitectura, pantallas, API, modelo de datos, variables, despliegue y decisiones |
| [`docs/Contexto.md`](docs/Contexto.md) | **La especificación funcional**: instrumento, catálogo, fórmulas, KPIs, arquitectura y supuestos |
| [`docs/PROYECTO.md`](docs/PROYECTO.md) | **El manual técnico**: rutas, estructura, decisiones, la API (30 endpoints), modelo de datos y tests |
| [`docs/DESPLIEGUE.md`](docs/DESPLIEGUE.md) | Vercel paso a paso: proyecto, base, región, variables, migraciones, dominio propio y lista de verificación |
| [`docs/VARIABLES-DE-ENTORNO.md`](docs/VARIABLES-DE-ENTORNO.md) | Las 12 variables, la integración de Supabase en Vercel y el diagnóstico de fallos |
| [`docs/MARCA.md`](docs/MARCA.md) | La línea gráfica aprobada y su relación con el Manual de Marca |
| [`docs/fuentes/`](docs/fuentes/) | El instrumento en papel y el Manual de Marca (PDF) |
| [`docs/diseno-encuesta/`](docs/diseno-encuesta/) | Lienzo de diseño de los cuatro bloques de color de la encuesta |
