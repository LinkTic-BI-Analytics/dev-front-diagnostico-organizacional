<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Reglas del proyecto (fuera del bloque de Next.js)

Las escribe el equipo; `next dev` solo reescribe el bloque `nextjs-agent-rules` de arriba.

Lea primero `README.md` y `docs/TECNICO.md`. La especificación funcional es `docs/Contexto.md`: si el código no cuadra con ella, ella manda.

## Documentación del proyecto (`docs/`)

Misma metodología que los demás proyectos de Linktic (harness de los backends, `AGENTS.md` §12; plantillas en `harness/skills/nest-base/templates/docs/`):

- **`docs/EVOLUTIVO.md`:** toda entrega agrega **en el mismo cambio** una entrada al final. Cuenta como entrega una pantalla nueva o un cambio visible en la encuesta o el panel, una ruta de `/api/v1` o un cambio de su contrato, una migración, un cambio del catálogo del instrumento, una carga o limpieza de datos en la base real, o un cambio de despliegue. La entrada lleva:
  - fecha y hora de Bogotá (`TZ=America/Bogota date '+%Y-%m-%d %H:%M %z'`) y la pantalla o funcionalidad;
  - **responsable**: el `git config user.name` de quien trabaja en ese momento. Si está vacío, pregúntelo, y nunca ponga el nombre del agente;
  - qué se entregó, en lenguaje de negocio; el detalle técnico, con lo que se verificó, y la referencia (commit, PR o rama).

  **Solo avance:** nunca pendientes, bloqueos, stoppers ni riesgos. Las entradas anteriores no se reescriben.
- **`docs/PENDIENTES.md`:** lo que quedó abierto (pendientes, bloqueos, recomendaciones, deuda técnica y supuestos por confirmar con LinkTIC), con fecha, contexto, tipo y responsable. Al resolverse pasa a *Resueltos* con la fecha de cierre. Los pendientes no se repiten en el `README.md` ni en los demás documentos: se enlazan.
- **`docs/TECNICO.md`:** arquitectura, pantallas, rutas de la API, modelo de datos, dependencias externas (sin credenciales), variables, despliegue y decisiones. Se actualiza cuando cambian. Resume y enlaza; el detalle sigue en `docs/PROYECTO.md`, `docs/VARIABLES-DE-ENTORNO.md` y `docs/DESPLIEGUE.md`.
- **`docs/Contexto.md`:** se actualiza en el mismo cambio si cambia el instrumento, una fórmula, un KPI o un supuesto.
- **`README.md`:** qué es el proyecto, cómo correrlo y el mapa de la documentación.
- No hay `CHANGELOG.md`: la historia del proyecto está en `docs/EVOLUTIVO.md`.

## Antes de cerrar un cambio

- [ ] `npm run typecheck`, `npm run lint`, `npm test` y `npm run build` sin errores, y `npx prisma validate` si cambió el schema.
- [ ] Entrada en `docs/EVOLUTIVO.md` (solo avance) y lo abierto en `docs/PENDIENTES.md`.
- [ ] `docs/TECNICO.md`, `README.md` y el documento de detalle al día si cambió una pantalla, una ruta, una variable, el modelo de datos o el despliegue.
- [ ] Ningún script de Prisma corrió contra la base real sin quererlo: `.env.local` apunta a ella (`docs/PROYECTO.md`, Probar contra una base local).
