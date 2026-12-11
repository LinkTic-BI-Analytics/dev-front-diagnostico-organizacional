# Evolutivo

Trazabilidad de lo que se ha entregado en el proyecto, en orden cronológico. Cada entrega agrega una entrada al final; las anteriores no se reescriben ni se borran.

**Solo avance.** Aquí no van pendientes, bloqueos, stoppers ni riesgos: esos van en `docs/PENDIENTES.md`.

Formato de cada entrada (lenguaje entendible para negocio):

```markdown
## AAAA-MM-DD HH:mm -0500 · <pantalla o funcionalidad>

- **Responsable:** <nombre de quien hizo la entrega>.
- **Entregado:** <qué se puede hacer ahora, en una o dos frases>.
- **Detalle técnico:** <pantalla, ruta de la API, migración, catálogo o cambio de contrato, y lo que se verificó>.
- **Referencia:** <commit, PR o tag>.
```

- **Fecha y hora:** hora de Bogotá, Colombia (UTC-5), del momento en que se registra la entrega: `TZ=America/Bogota date '+%Y-%m-%d %H:%M %z'`.
- **Responsable:** la persona que trabaja en ese momento, según `git config user.name`. Si está vacío, se le pregunta; nunca se pone el nombre de un agente.

> **Reconstrucción del 2026-12-11.** Las entradas hasta el 2026-10-22 se reconstruyeron del antiguo `CHANGELOG.md` (retirado ese día) y del historial de git de `main`:
> - las que tienen commit llevan la fecha, la hora y el autor del commit, en hora de Bogotá;
> - las anteriores al primer commit (`01aba16`, 2026-10-09) llevan solo la fecha que registró el CHANGELOG, que no guardaba la hora; su responsable es el autor del repositorio, el único del historial;
> - un commit con varias entregas quedó como varias entradas con la misma referencia;
> - el commit `b204528` (2026-10-13) no tenía entrada en el CHANGELOG: la suya se escribió desde su diff.
>
> Lo que el CHANGELOG dejó abierto (decisiones por validar, pendientes de la API, pasos antes de abrir la recolección) pasó a `docs/PENDIENTES.md`.

## 2026-08-13 · Base del proyecto

- **Responsable:** wilmar.rincon.
- **Entregado:** el Instrumento de Diagnóstico Organizacional, que se diligenciaba en papel, quedó digital:
  - la encuesta pública y anónima de 10 componentes, con borrador guardado en el servidor;
  - el panel de administración, protegido por un token, con los índices, el IMC, el NPS interno, la matriz de relacionamiento entre áreas y la regla de anonimato (ningún corte con menos de 4 respuestas).
- **Detalle técnico:**
  - Dos proyectos: las pantallas en Next.js (`dev-front`) y una API de NestJS (`dev-back`), con la base en Supabase (PostgreSQL) por Prisma. Catálogo plano de 7 áreas más «Otra», deducido del PDF.
  - Verificado contra la base real el 13-ago: `prisma migrate deploy` y `prisma db seed`, 5 encuestas de punta a punta y los indicadores conciliados a mano (IMC 70,67; NPS 9,09; IAG 72,5 = 0,75 × 70 + 0,25 × 80); la cohorte suprimió las 11 celdas de la matriz y `/admin` sin sesión redirige al login.
  - Prueba de humo el 14-ago con 6 respuestas: catálogo con 10 componentes, 46 preguntas y 8 áreas; login con 401 y 200; `/admin/overview` con IMC 64,08.
- **Referencia:** sin commit propio: el historial de git empieza en `01aba16` (2026-10-09), que trae todo lo anterior. Plan de implementación en `docs/Contexto.md` §12.

## 2026-09-14 · Encuesta: los cuatro bloques de color

- **Responsable:** wilmar.rincon.
- **Entregado:** la encuesta se recorre en cuatro bloques con su color (Relacionamiento en azul, Cómo funciona la empresa en teal, Cultura en verde y Qué debemos cambiar en ámbar), y el color tiñe toda la pantalla. El encuestado sabe en qué parte va sin leer un número, y la bienvenida muestra el recorrido completo antes de empezar.
- **Detalle técnico:** atributo `data-phase` en `SurveyWizard` y tokens `--phase-*` en `globals.css`; `PhaseRoadmap`, `PhaseProgress` (barra partida por el peso real de cada bloque), `PhaseMilestone` y `AreaProgress`. El orden del instrumento no cambia. Lienzo de diseño en `docs/diseno-encuesta/`; detalle en `docs/PROYECTO.md` (Los cuatro bloques de color).
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-09-14 · Panel: seis vistas que concluyen

- **Responsable:** wilmar.rincon.
- **Entregado:** el panel pasó de cinco vistas de gráficos a seis vistas que concluyen. La portada (`/admin`) es un resumen ejecutivo que cuenta el diagnóstico completo para quien tiene cinco minutos, y cada bloque abre con su conclusión escrita.
- **Detalle técnico:**
  - Lo que se llamaba «Resumen» pasó a «Índices» (`/admin/indices`). Las conclusiones se calculan del mismo dato que se pinta y viven en un solo archivo, `src/lib/insights.ts`.
  - Tres correcciones: la brecha de percepción estaba explicada al revés (es `recibido − otorgado`); la red de innovación ya no dibuja aristas de un área consigo misma; las vistas muestran el nombre del subproceso y no su código.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-09-14 · Catálogo: el árbol de procesos

- **Responsable:** wilmar.rincon.
- **Entregado:** la encuesta usa el organigrama que confirmó LinkTIC: las áreas son subprocesos agrupados por gestión (12 gestiones y 24 subprocesos). El área y el cargo se piden al empezar, el cargo es una lista cerrada de siete niveles y la encuesta ya no pide el nombre.
- **Detalle técnico:**
  - Migración `0002_arbol_de_procesos`: un `area` cuelga de un `proceso`. Se retiraron `respondent_name` y `SURVEY_REQUIRE_IDENTITY`. Las respuestas anteriores se borraron porque apuntaban a códigos que el árbol nuevo no conserva (respaldo en `respaldo-pre-recoleccion-2026-08-14.json`).
  - Pregunta nueva `c1_area_principal`: la relación principal, marcada con una estrella sobre la lista de la 1.1.
  - Las tres preguntas «(Lista)» del componente 10 leen el catálogo: áreas → subprocesos; procesos → gestiones.
  - Verificado contra la base real: `GET /survey/schema` con 10 componentes, 46 preguntas y 25 áreas; una encuesta completa conducida por navegador (identificación, los 10 componentes, revisión, envío y `/gracias`); la regla 8 rechazó el área propia en la 1.1.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Panel: la línea gráfica de las herramientas de análisis

- **Responsable:** wilmar.rincon.
- **Entregado:** el panel adoptó la línea gráfica aprobada por la organización para sus herramientas de análisis (la de *Prospectiva LinkTIC*), para hablar el mismo idioma visual que los sistemas con los que va a cruzar información. Suma el monitoreo en vivo de la recolección y tres vistas nuevas: Todas las áreas, Metodología y datos, y la ficha de cada área.
- **Detalle técnico:**
  - Menú lateral navy colapsable con las áreas por gestión, buscador ⌘K, cajón en el teléfono, migas de pan, portadas navy y tarjetas con la conclusión como título, vista de tabla y «¿Cómo leer?».
  - Monitoreo en vivo (`/admin/respuestas`), refrescado cada 15 s: curva acumulada, embudo de abandono, duración contra los 15 minutos, cobertura por área en burbujas empaquetadas, cargos que faltan y calendario día × hora. Endpoint nuevo `GET /admin/monitoring`.
  - Vistas nuevas `/admin/areas`, `/admin/metodologia` y la ficha de área con portada.
  - Geist y solo tema claro, como la referencia; el logotipo sigue el Manual de Marca. Diferencias con el manual en `docs/MARCA.md`.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Panel: once KPIs nuevos y filtros globales

- **Responsable:** wilmar.rincon.
- **Entregado:** el panel explota lo que el instrumento ya recogía y solo se usaba promediado: cada afirmación por separado, los índices por cargo y la brecha jerárquica, la red de interacción con las áreas críticas y la calidad del corte. Los filtros (área, cargo, frecuencia y tipo de interacción, fechas) acompañan al analista entre vistas.
- **Detalle técnico:** KPIs 21 a 31 (`docs/Contexto.md` §4.5). Vistas nuevas `/admin/preguntas` e `/admin/interaccion`. Endpoints nuevos `GET /admin/items`, `/admin/indices-by-role`, `/admin/network` y `/admin/quality`, con el filtro nuevo `respondentRole`. La cohorte mínima se aplica en el servidor a cada corte filtrado; `quality` no pasa por ella porque describe cómo se respondió, no qué.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Mapa de relacionamiento: influencias entre áreas

- **Responsable:** wilmar.rincon.
- **Entregado:** el mapa de relacionamiento muestra quién mueve a quién: si la gente de A evalúa a B, depende de lo que B le entrega. Se lee por área o por gestión, con las palancas (áreas motrices peor calificadas) y los síntomas (dependientes).
- **Detalle técnico:** KPI 32 en `/admin/mapa`, con tres pestañas: red de tres capas, matriz de influencias y plano de motricidad y dependencia. Endpoint nuevo `GET /admin/influence`, con cohorte por par. Se corrigió un desborde horizontal en el teléfono en las tablas desplazables.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Catálogo: 16 gestiones y 53 subprocesos

- **Responsable:** wilmar.rincon.
- **Entregado:** la encuesta y el panel usan la nueva distribución de procesos de LinkTIC: 16 gestiones y 53 subprocesos, con los nombres del documento de LinkTIC y las erratas corregidas.
- **Detalle técnico:**
  - El cambio vive en `prisma/catalog.ts`, que declara el organigrama como árbol. Un test vigila que gestión y subproceso compartan código solo cuando comparten nombre.
  - La base se reinició con 46 respuestas simuladas, generadas por `npm run prisma:simulacion` con las mismas reglas de la API (las 47 anteriores se respaldaron en `respaldo-respuestas-2026-10-05T21-15-55-708Z.json`). Se eliminaron de la base las 14 áreas y 7 gestiones del organigrama anterior.
  - Verificado con la API local: 16 gestiones y 53 áreas evaluables en el catálogo; IMC 63,93; la vista de calidad detecta las encuestas a la carrera y en línea recta que la simulación siembra a propósito.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Encuesta: el componente 5 pasa a tres preguntas

- **Responsable:** wilmar.rincon.
- **Entregado:** por decisión de LinkTIC, Agilidad organizacional queda con tres escalas (cumplimiento de tiempos, facilidad para resolver solicitudes y seguimiento); se retiraron la pregunta del ANS y la escala «Capacidad de respuesta». El instrumento queda en 44 preguntas.
- **Detalle técnico:** el IAG pasa a ser el promedio de las tres escalas × 10 y vive en `simple-indices.ts`. Se retiraron la tarjeta del KPI 13 (que conserva su número en `Contexto.md` §4.5, marcado como retirado), `RESPONSE_TIME_SCORES` y su conclusión. Las dos preguntas se desactivan, no se borran. Verificado con la API local: IAG 58,99 sobre 138 observaciones, igual al cálculo directo en la base.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-05 · Datos simulados: 68 respuestas, 15 de ellas incompletas

- **Responsable:** wilmar.rincon.
- **Entregado:** el panel se puede revisar con un corte realista: 53 encuestas completas y 15 abandonadas en distintos componentes, así que el monitoreo tiene embudo de abandono y la tasa de finalización deja de ser un 100 % artificial.
- **Detalle técnico:** base resembrada con el generador ajustado al componente 5 (respaldo de las 48 anteriores en `respaldo-respuestas-2026-10-05T21-36-46-425Z.json`). Verificado: finalización del 77,9 %, mediana de 11,5 minutos, IMC 62,89 («Aceptable»), ninguna respuesta a preguntas retiradas.
- **Referencia:** sin commit propio (incluido en `01aba16`).

## 2026-10-08 · Un solo proyecto de Next.js, sin backend aparte

- **Responsable:** wilmar.rincon.
- **Entregado:** la API pasó a vivir dentro del proyecto de Next.js: un solo repositorio, un solo despliegue y una sola configuración, con la base de Supabase conectada al proyecto en Vercel. Ninguna pantalla cambió.
- **Detalle técnico:**
  - Route handlers en `src/app/api/v1` (un archivo por ruta) y la lógica en `src/server` (funciones en lugar de clases de Nest). Indicadores, KPIs, reglas y cohorte, sin cambios. Validación con zod, sesión con `jose`, errores con la misma forma de NestJS, cabeceras de `helmet` en `next.config.ts`. Jest pasó a Vitest (244 tests).
  - Mejoras: la conexión a Supabase viaja cifrada (antes iba en claro); funciona con las cadenas de la integración de Vercel; el proxy valida firma y vigencia del JWT; nueve variables menos (de 21 a 12); pesos y bandas cacheados 60 s por instancia; `PUT /admin/weights` valida su cuerpo.
  - Hacia afuera solo cambian los 400 de validación: mensaje en español y en un solo texto.
  - Verificado comparando las dos APIs lado a lado sobre una base local: 112 comparaciones del panel iguales, la encuesta completa y sus errores iguales (12 de 12), CSV idéntico byte a byte, mismos estados en 16 casos de error y JWT aceptados en los dos sentidos. Contra el Supabase real, solo lecturas.
- **Referencia:** sin commit propio (incluido en `01aba16`). El backend anterior (`dev-back`) quedó en GitHub.

## 2026-10-09 12:27 -0500 · Repositorio: el proyecto sube a la carpeta principal

- **Responsable:** wilmar.rincon.
- **Entregado:** la especificación y los documentos viven junto al código, en un solo repositorio.
- **Detalle técnico:** el contenido de `dev-front`, con su `.git`, pasó a la carpeta principal y `dev-back` se retiró. El README del proyecto pasó a `docs/PROYECTO.md`. `.gitignore` excluye `respaldo-*.json`, porque son respuestas de la encuesta. En Vercel no cambia nada: el Root Directory sigue siendo la raíz.
- **Referencia:** `01aba16`.

## 2026-10-09 12:27 -0500 · Validación para Vercel y organización del repositorio

- **Responsable:** wilmar.rincon.
- **Entregado:** el proyecto se validó tal como lo construye y despliega Vercel, se cerró el acceso de la API pública de Supabase a las tablas y se ordenó la documentación.
- **Detalle técnico:**
  - Migración `0004_rls_sin_acceso_publico`: RLS sin políticas en todas las tablas y privilegios retirados a `anon` y `authenticated`, probada sobre una réplica local con los roles de Supabase.
  - Next 16.3.0 → 16.3.8 (vulnerabilidades críticas), junto con `eslint-config-next` y `@next/env`.
  - `vercel.json` fija la región `yul1` (Montreal), la misma de la base; `engines.node = "24.x"`.
  - Organización: el README como entrada del proyecto; `Contexto.md` a `docs/`, con su arquitectura actualizada a Next; guía nueva `docs/DESPLIEGUE.md`; PDF fuente en `docs/fuentes/`; `prisma/limpiar-datos-de-prueba.sql`; `.env.example`.
  - Verificado: `npm ci`, tipos, lint, 247 tests en 17 suites, build con Node 26 y con Node 24, y una prueba de extremo a extremo sobre una base local (login, las 16 rutas de lectura del panel, las dos exportaciones y una encuesta completa con sus errores): 28 de 28. La función más grande pesa 8,3 MB.
- **Referencia:** `01aba16`.

## 2026-10-13 10:53 -0500 · Base de datos: esquema propio `mod_encuestas`

- **Responsable:** wilmar.rincon.
- **Entregado:** las tablas del sistema quedaron en su propio esquema de la base (`mod_encuestas`), separadas de las demás de Supabase, y ningún ambiente puede escribir en otro esquema por olvidar una variable.
- **Detalle técnico:** `DATABASE_SCHEMA` fijo en `src/server/env.ts`; el runtime se lo pasa al adapter de Prisma (`db.ts`) y el CLI lo recibe como `?schema=` (`migrationsDatabaseUrl`). La `0004` retira privilegios solo en el esquema de la migración (`current_schema()`), ya no en todo `public`. `limpiar-datos-de-prueba.sql` fija el `search_path`. `docs/VARIABLES-DE-ENTORNO.md`, `.env.example` y `db.spec.ts` actualizados.
- **Referencia:** `b204528`.

## 2026-10-22 15:22 -0500 · Encuesta: una sola respuesta por colaborador

- **Responsable:** wilmar.rincon.
- **Entregado:** la identificación pide el número de documento, que se verifica contra la nómina de colaboradores, y cada colaborador responde la encuesta una sola vez. La encuesta sigue siendo anónima: el documento no queda unido a las respuestas enviadas.
- **Detalle técnico:**
  - Tabla nueva `colaboradores` (migración `0005_colaboradores`, con RLS): documento, nombre, cargo, proceso, subproceso y `ya_respondio`.
  - `POST /responses` busca el documento: 404 si no está en la nómina y 409 si ya respondió. El documento se compara sin puntos, espacios ni guiones y en mayúsculas (`normalizeNumeroDocumento`).
  - Al enviar, en una sola transacción, se marca `ya_respondio` (solo si estaba en `false`) y se cierra la encuesta: un segundo borrador de la misma persona no se puede enviar, ni siquiera a la vez. El documento vive en `survey_responses` solo mientras es borrador; cerrar una campaña lo borra de los que quedaron.
  - `limpiar-datos-de-prueba.sql` quita también las marcas `ya_respondio`.
  - Verificado: tipos, lint, los tests y el flujo contra una base local de `prisma dev` (documento fuera de la nómina, documento normalizado, segundo borrador, envío, reintento, dos envíos simultáneos, borrador anterior al cambio, cierre de campaña y campaña nueva): 16 de 16.
- **Referencia:** `368dc0c`.

## 2026-10-22 15:22 -0500 · Encuesta: proceso y subproceso en dos selectores

- **Responsable:** wilmar.rincon.
- **Entregado:** el área se elige en dos pasos, primero el proceso y después su subproceso, en lugar de un solo selector con los 53. Si el proceso tiene un solo subproceso, se marca solo. La revisión final muestra los dos.
- **Detalle técnico:** `WelcomeStep`, `ReviewStep` y `useSurveyWizard`. El proceso es solo el camino y no se guarda. De paso se corrigió que, en el teléfono, los campos se salieran de la tarjeta (la grilla tomaba el ancho de la opción más larga).
- **Referencia:** `310a4e2`.

## 2026-10-22 15:22 -0500 · Encuesta: leyenda de la estrella del componente 1

- **Responsable:** wilmar.rincon.
- **Entregado:** sobre la lista de áreas de la 1.1 se explica que la estrella marca el área con la que se tiene mayor relacionamiento. Antes aparecía sin decir para qué servía.
- **Detalle técnico:** texto de la pantalla en `MultiChoiceField`; el catálogo no cambia y no hay que volver a sembrar.
- **Referencia:** `d7eea89`.

## 2026-10-22 15:22 -0500 · Nómina: carga desde el CSV del ERP

- **Responsable:** wilmar.rincon.
- **Entregado:** la nómina se carga y se actualiza desde el export del ERP con un solo comando, y quedó cargada en la base real: 1.164 colaboradores, sin inválidos ni duplicados.
- **Detalle técnico:** `npm run prisma:colaboradores -- <archivo.csv> [--aplicar]` (`prisma/cargar-colaboradores.ts` y `prisma/nomina.ts`): sin `--aplicar` solo muestra qué haría; se puede repetir con una nómina nueva porque actualiza a quien cambió, no borra a nadie y no toca `ya_respondio`. La `categoria` del ERP va a `subproceso`. La normalización del documento quita también caracteres invisibles (el export traía uno pegado a una cédula). En la base real: migración `0005_colaboradores` aplicada y carga de `erp_empleados_202610221514.csv`.
- **Referencia:** `5c2b76b`.

## 2026-10-22 16:56 -0500 · Encuesta: identificación en una ventana

- **Responsable:** wilmar.rincon.
- **Entregado:** la bienvenida queda con el propósito, los cuatro bloques y cómo se responde. «Empezar la encuesta» abre una ventana que pide documento, cargo, proceso y subproceso, y si algo falla dice qué pasó con un título por caso: datos incorrectos, persona no registrada, ya participó (en tono informativo), encuesta cerrada, demasiados intentos o sin conexión.
- **Detalle técnico:**
  - `IdentityDialog` (`<dialog>` nativo): atrapa el foco, Escape la cierra salvo mientras verifica y en el teléfono sale desde abajo. Con la encuesta empezada, la bienvenida muestra «Continuar» y «Revisar mis datos de identificación».
  - Los rechazos del documento traen un `reason` (`NO_REGISTRADO`, `YA_PARTICIPO`) además del mensaje: la ventana titula con él y no depende del texto.
  - Verificado: tipos, lint, los 260 tests y el recorrido en el navegador en PC y en móvil. «Persona no registrada» se probó contra el servidor real; los demás casos se simularon en el navegador para no escribir en la base.
- **Referencia:** `5455680`.

## 2026-12-11 12:05 -0500 · Documentación: modelo evolutivo, pendientes y técnico

- **Responsable:** wilmar.rincon.
- **Entregado:** la documentación del proyecto sigue el mismo modelo que los demás proyectos de Linktic: lo entregado en `docs/EVOLUTIVO.md`, lo abierto en `docs/PENDIENTES.md` y el resumen técnico en `docs/TECNICO.md`.
- **Detalle técnico:**
  - `docs/EVOLUTIVO.md` reconstruido del historial de git y del `CHANGELOG.md`, que se retiró; `docs/PENDIENTES.md` reúne lo que estaba repartido en el CHANGELOG, la sección «Estado» del `README.md`, `docs/Contexto.md` §11 y `docs/DESPLIEGUE.md`. Los pendientes que dependen del código se comprobaron en el código el 2026-12-11.
  - Reglas de documentación y lista de cierre en `AGENTS.md`, fuera del bloque que reescribe `next dev`.
  - `README.md`, `docs/PROYECTO.md`, `docs/Contexto.md` y `docs/DESPLIEGUE.md` enlazan a los documentos nuevos en lugar del CHANGELOG. El conteo de tests se corrigió a 260 en 19 archivos (`npm test`, 2026-12-11).
  - Documentación cotejada con el código: versiones de `package.json`, 28 archivos de ruta y 30 endpoints, 14 pantallas, 12 tablas, 5 migraciones, 12 variables y sus valores por defecto, el catálogo (16 gestiones, 53 subprocesos, 10 componentes, 44 preguntas, 33 afirmaciones 0-10), los tests por archivo y los 112 enlaces internos. Se corrigió lo que había quedado atrás:
    - `docs/Contexto.md`: §5.1 suma la tabla `colaboradores` y la columna `survey_responses.numero_documento` de la `0005`; §6.4 suma la verificación del documento; §2, la carpeta raíz y la carga de la nómina en `prisma/`.
    - Son 9 reglas de validación por paso, no 8: faltaba contar la del área principal (`primaryAreaRule`). Corregido en `Contexto.md`, `PROYECTO.md` y `TECNICO.md`.
    - `docs/PROYECTO.md`: el árbol de `prisma/` suma `seed-simulacion.ts` y `cargar-colaboradores.ts`.
    - `docs/DESPLIEGUE.md`: sección nueva sobre la nómina, y la lista de verificación pide todas las migraciones aplicadas y la nómina vigente cargada.
- **Referencia:** commit «Documentación: modelo evolutivo, pendientes y técnico» en `main`.
