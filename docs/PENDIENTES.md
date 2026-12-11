# Pendientes

Pendientes, bloqueos, stoppers, recomendaciones, deuda técnica y supuestos por confirmar con LinkTIC que siguen abiertos. Lo entregado va en `docs/EVOLUTIVO.md`.

Cada ítem lleva fecha, contexto y tipo. Al resolverse, se mueve a **Resueltos** con la fecha de cierre (y, si fue una entrega, se registra en `docs/EVOLUTIVO.md`).

Tipos: `pendiente` · `bloqueo` · `recomendación` · `deuda técnica`.

Los ítems hasta el 2026-10-22 vienen del antiguo `CHANGELOG.md`, de la sección «Estado» del `README.md`, de `docs/Contexto.md` §11 y de `docs/DESPLIEGUE.md`. El 2026-12-11 se comprobó en el código que los que dependen de él siguen abiertos; los de la base de producción y de Vercel no se pueden comprobar desde el repositorio. Responsable «—»: sin asignar.

## Abiertos

| Fecha | Contexto | Tipo | Descripción | Responsable |
|---|---|---|---|---|
| 2026-12-11 | Documentación | pendiente | `docs/DESPLIEGUE.md` y `docs/Contexto.md` §2 dicen que el repositorio es `github.com/fily666/dev-front-multivariable`, pero el remoto de git es `github.com/LinkTic-BI-Analytics/dev-front-diagnostico-organizacional`. Confirmar en Vercel (**Settings → Git**) a cuál está conectado el proyecto y corregir los dos documentos y `docs/TECNICO.md`. | — |
| 2026-12-11 | Nómina | recomendación | `.gitignore` no excluye los CSV del ERP (`erp_empleados_*.csv`), que tienen nombres y documentos: hoy ninguno está versionado, pero un `git add .` con el archivo en la carpeta lo subiría. Añadir el patrón a `.gitignore`, como ya se hace con `respaldo-*.json`. | — |
| 2026-10-22 | Nómina | recomendación | La nómina cargada es el export del ERP del 2026-10-22 (1.164 colaboradores). Antes de abrir la recolección, recargarla con el export vigente (`npm run prisma:colaboradores -- <archivo.csv>`, primero sin `--aplicar`): quien ingresó después no puede empezar la encuesta. | — |
| 2026-10-13 | Base de datos | pendiente | Hasta el 2026-10-13 las tablas vivían en `public`; desde entonces, en `mod_encuestas`. Revisar si las de `public` siguen en la base de producción: tendrían las respuestas simuladas de entonces y, si la `0004` no llegó a aplicarse ahí, la API REST de Supabase podría leerlas con la clave pública. Si siguen, respaldarlas y retirarlas. | — |
| 2026-10-09 | Base de datos | pendiente | Confirmar que RLS está activo en producción. `0004_rls_sin_acceso_publico` figuraba sin aplicar el 2026-10-09; el 2026-10-22 se aplicó `0005_colaboradores` con `npm run prisma:deploy`, que aplica en orden todas las pendientes, así que debió entrar en esa corrida. Comprobarlo con `npx prisma migrate status` (solo lectura) y en Supabase, **Database → Tables**, esquema `mod_encuestas`: las 12 tablas con RLS. | — |
| 2026-10-09 | Seguridad | pendiente | Rotar `ADMIN_ACCESS_TOKEN` (valor inicial `Admin123!@`) por una cadena aleatoria larga antes de exponer datos reales; el log del arranque deja de mostrar el aviso de token inicial (`docs/Contexto.md` §11, supuesto 7). | — |
| 2026-10-09 | Despliegue | pendiente | Desplegar con `docs/DESPLIEGUE.md`, completar su lista de verificación antes de abrir la recolección y recorrer la encuesta completa en un teléfono real. Al 2026-10-09 no se había hecho ninguna de las dos cosas. | — |
| 2026-10-09 | Despliegue | pendiente | Retirar el proyecto de Vercel del backend anterior (`dev-back`, NestJS) y archivar su repositorio. | — |
| 2026-10-09 | Dependencias | deuda técnica | TypeScript se queda en 6.0.3: la 7.0 salió sin API programática y rompe las reglas type-aware de ESLint. Revisar cuando salga TS 7.1. | — |
| 2026-10-09 | Dependencias | deuda técnica | Avisos de auditoría aceptados: CLI de Prisma (`deepmerge-ts`, `mysql2`) y `exceljs` → `uuid`. Ninguno llega a las funciones desplegadas y `exceljs` no usa la parte vulnerable de `uuid`; el arreglo de Prisma solo existe en la 8. Revisar al pasar a Prisma 8. | — |
| 2026-10-08 | Configuración | pendiente | `NEXT_PUBLIC_APP_NAME` y `NEXT_PUBLIC_SUPPORT_EMAIL` están declaradas pero ningún código las lee: decidir si se cablean o se borran de `.env.example` y `.env.local` (`docs/VARIABLES-DE-ENTORNO.md` §4). Es una decisión de producto. | — |
| 2026-10-08 | Seguridad | recomendación | Pasar del token compartido del panel a cuentas por persona: el token no da trazabilidad por persona ni permite revocar a alguien sin afectar a los demás. No obliga a tocar las rutas, que validan un JWT: solo cambia quién lo emite (`docs/PROYECTO.md`, Decisiones de producto y privacidad). | — |
| 2026-10-05 | Panel · Monitoreo | pendiente | Validar con LinkTIC que `/admin/monitoring` no pase por la cohorte mínima: mide participación y no opinión, pero con menos de 4 encuestas completas muestra conteos por área y cargo que el listado todavía oculta. Si se decide lo contrario, el corte va en `getMonitoring` (`src/server/analytics/analytics.service.ts`). | — |
| 2026-10-05 | Panel · Influencias | pendiente | Validar que la motricidad y la dependencia (KPI 32) sumen también las relaciones ocultas por la cohorte, como el grado ponderado del KPI 10. El corte está en `getInfluence` (`analytics.service.ts`). | — |
| 2026-09-14 | Panel · Mapa | recomendación | La matriz del mapa de relacionamiento (`/admin/relationship-map`, `relationship.kpi.ts`) sigue por subproceso: con 53 hay 2.756 parejas y la cohorte de 4 oculta casi todas las celdas salvo con participación muy alta. Las influencias ya se leen por gestión (2026-10-05); falta ese corte en la matriz. | — |
| 2026-09-14 | API · NPS | deuda técnica | `/admin/nps` devuelve los motivos con el código como etiqueta (`COMUNICACION`), mientras `/admin/qualitative` los trae con su nombre; por eso los motivos solo se muestran en Cualitativo. En `getNps` falta pasar las etiquetas a `toCountedOptions`, como hace la vista cualitativa. Sigue así el 2026-12-11. | — |
| 2026-09-14 | Encuesta · Componente 8 | pendiente | Decidir si la pregunta 8.1 acepta el área propia: la 1.1 la rechaza (regla 8) y la 8.1 no. El panel no pinta esa arista y el KPI 30 no la cuenta (`network.kpi.ts`), pero la respuesta se guarda. | — |
| 2026-09-14 | Encuesta · Componente 10 | recomendación | El componente 10 es la pantalla más larga y la última: unos 5.600 px de alto con 24 subprocesos, contra unos 1.400 de una pantalla de escalas; con 53 crece y no se ha vuelto a medir. Salidas: partirlo en dos pasos (toca `lastStep`) o mostrar las preguntas de selección única con muchas opciones como `<select>` agrupado por gestión (`docs/PROYECTO.md`, Los cuatro bloques de color). | — |
| 2026-09-14 | Datos de prueba | pendiente | Borrar las respuestas simuladas antes de abrir la recolección con `prisma/limpiar-datos-de-prueba.sql`, en el editor SQL de Supabase, revisando antes qué se va a borrar. Quita también las marcas `ya_respondio`: si no, quien probó la encuesta no podría responder la de verdad. | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Alcance de los componentes 3, 4, 6 y 7: están implementados como percepción **global** de la organización; hacerlos por área multiplicaría la encuesta por cinco. Es el supuesto que más afecta a los datos (`docs/Contexto.md` §11, supuesto 3). | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Opciones de la pregunta 8.1, que el PDF no lista: se usa el catálogo de áreas más `NINGUNA` (§11, supuesto 1). | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Población por área (`areas.headcount`): sin ella la tasa de participación queda «sin definir» (§11, supuesto 4). | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Atribución de los motivos del NPS: se responden una vez y el encuestado se clasifica por el promedio de las áreas que calificó (§11, decisión 4; `nps.indicator.ts`). | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Pesos del IMC (§4.4) y umbrales de semaforización (§4.2): son propuestos; los pesos se ajustan desde el panel (§11, supuestos 5 y 6). | — |
| 2026-08-13 | Validación con LinkTIC | pendiente | Política de retención de datos: no está definida. Se propone conservar las respuestas por campaña y anonimizar por completo al cerrar cada una (§11, supuesto 8). | — |

## Resueltos

| Fecha | Cierre | Contexto | Tipo | Descripción |
|---|---|---|---|---|
| 2026-08-13 | 2026-09-14 | Encuesta · Componente 10 | pendiente | Contenido de las tres preguntas «(Lista)» del componente 10, que el PDF no definía: áreas → catálogo de subprocesos; procesos → gestiones (`docs/Contexto.md` §11, supuesto 2). |
| 2026-10-08 | 2026-10-09 | Documentación | deuda técnica | `docs/Contexto.md` seguía describiendo NestJS en §2, §6, §8 y §9; se actualizó al proyecto único de Next.js. |
| 2026-10-22 | 2026-10-22 | Nómina | pendiente | Aplicar `0005_colaboradores` y cargar la nómina antes de publicar la identificación por documento (con la tabla vacía nadie puede empezar la encuesta): hecho en la base real, con 1.164 colaboradores. |
