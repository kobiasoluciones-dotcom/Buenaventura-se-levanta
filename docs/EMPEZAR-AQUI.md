# Empezar aquí — guía de incorporación

Si acabas de sumarte al equipo (desarrollador humano), este documento es tu punto de
partida. Está escrito para que entiendas el proyecto completo sin tener que reconstruir
el contexto leyendo commits sueltos. Tómate 15-20 minutos en leerlo antes de tocar
código.

## Qué es este proyecto y por qué existe

**Buenaventura SE LEVANTA** es un portal ciudadano de información verificada para la
emergencia sísmica de Buenaventura (sismo M7.4, 10 de agosto de 2026). Es una
iniciativa de Kobia Inteligencia Ancestral S.A.S., pero en esta fase se presenta con
voz ciudadana, no como producto de marca Kobia.

Nace porque, durante la emergencia, la información estaba dispersa en más de 20
fuentes distintas — flyers de WhatsApp sin fuente, boletines oficiales sueltos,
plataformas ciudadanas ya existentes — y eso generaba riesgo real de fraude y
desinformación (cuentas bancarias falsas pidiendo donaciones, cifras sin verificar
circulando como oficiales, etc.).

El razonamiento completo — diagnóstico, actores, decisiones de alcance — está en
`Buenaventura SE LEVANTA - Documento de Concepto.md`, en la raíz del repo. Léelo si
vas a tomar decisiones de alcance o contenido, no solo de código.

## El principio rector — esto no es negociable

> Lo volátil se enlaza con fuente y fecha; lo estable se afirma con nombre propio;
> lo no verificado se marca explícitamente como tal.

Cualquier cifra, cuenta bancaria o afirmación sobre una organización que agregues al
proyecto debe seguir este patrón. No es una preferencia de estilo — es literalmente lo
que distingue este portal de los flyers sin fuente que el proyecto existe para
contrarrestar.

## Cómo está armado

Dos aplicaciones independientes, cada una con su propio despliegue, que solo se
comunican por HTTP a través de una API pública:

```
panel /admin  →  backend Express  →  Supabase  →  /api  →  frontend Next.js
```

- **Backend** (raíz del repo): Node.js + Express. Es el único componente que toca
  Supabase directamente (con la `service_role key`, que nunca se expone). Sirve la
  API pública (`/api/*`), el panel interno (`/admin`) y algunos recursos heredados.
- **Frontend** (`frontend/`): Next.js 16 / React 19 estándar. Es el diseño visual
  aprobado — **no se rediseña sin que te lo pidan explícitamente**, es trabajo de
  otro agente/diseñador. Consume exclusivamente `/api/*` vía
  `NEXT_PUBLIC_API_BASE_URL`; nunca ve secretos de Supabase.
- **Datos**: Supabase (Postgres + Storage), en un proyecto **compartido con otros
  productos de Kobia** — por eso todas las tablas de este proyecto específico llevan
  el prefijo `sismo_`. Las migraciones viven en `supabase/migrations/` pero se corren
  a mano en el Editor SQL de Supabase (no hay conexión directa configurada desde el
  código, solo la `service_role key`).
- **Despliegue**: Render, cada aplicación como su propio servicio, vía Blueprint
  (`render.yaml` en la raíz). Ver `docs/ENTORNOS.md` para las URL reales y el estado
  actual de disponibilidad.

Para el detalle técnico archivo por archivo, la referencia es
**`docs/MAPA-CODIGO.md`** — este documento no lo repite, solo te da el mapa mental
para entenderlo.

## Cómo levantarlo en tu máquina

1. Clona el repo (rama de trabajo activa: `diseno-visual`, no `master`).
2. Pide a alguien del equipo que te pase el `.env` (backend, en la raíz) y el
   `.env.local` (frontend, dentro de `frontend/`) — **nunca están en el repo**, ni
   deben subirse. Necesitas: `ADMIN_PASSWORD`, `SUPABASE_URL`,
   `SUPABASE_SERVICE_ROLE_KEY` para el backend; `NEXT_PUBLIC_API_BASE_URL` (puede
   apuntar a `http://localhost:3000` si vas a correr el backend en local) para el
   frontend.
3. Backend: `npm install` en la raíz, luego `npm run dev` (usa `node --watch`,
   recarga solo). Por defecto en `http://localhost:3000`.
4. Frontend: `npm install` dentro de `frontend/`, luego `npm run dev`. Por defecto en
   `http://localhost:3001` o el puerto que Next.js elija si el 3000 ya está ocupado
   por el backend.
5. Entra a `http://localhost:3000/admin` con la contraseña del equipo (`ADMIN_PASSWORD`)
   para ver el panel de edición de contenido.
6. Antes de cualquier `git push`: `npm test` en la raíz (backend) y `npm test` en
   `frontend/` (este último hace un build real y levanta `next start`, tarda más).

## El panel administrativo (`/admin`)

Lo usa el equipo de Kobia para mantener el contenido sin tocar código. Tres pestañas:

- **Archivos de contenido** — 7 tipos de contenido (cifras oficiales, contactos de
  emergencia, directorio de ayuda, plataformas, verificado/falso, cómo solicitar
  ayuda, cuentas y voces). Dos de ellos (**Directorio de ayuda** y **Cuentas y
  voces** — las que tienen nombres de organizaciones y datos de cuentas reales) ya
  se editan con formularios propios (tarjetas con campos, sin JSON). Las otras 5
  siguen editándose como JSON crudo con validación de sintaxis — conversión
  pendiente si el equipo lo pide.
- **Publicaciones** — sube flyers/video reales o crea una tarjeta con enlace a una
  publicación externa (nunca se embeben redes sociales directamente).
- **Boletines oficiales** — documentos/imágenes originales de la Alcaldía,
  Gobernación o entidades nacionales.

Autenticación: una sola contraseña compartida de equipo (no hay usuarios
individuales ni registro de quién cambió qué). La sesión vive en memoria del
servidor — se invalida si el proceso se reinicia.

## Reglas que no son negociables en este proyecto

- **Sin emojis, siempre SVG inline** — política corporativa, en código y en
  contenido.
- **Ningún dato se considera publicable hasta que su campo
  `ultima_revision_por_equipo` tenga una fecha real.** No es solo una convención de
  base de datos — es el mecanismo que obliga a que un humano haya revisado el dato
  antes de que se muestre como confiable.
- **Las tablas con datos financieros y nombres de organizaciones reales**
  (`sismo_directorio_ayuda`, `sismo_cuentas_y_voces`, `sismo_publicaciones`) exigen
  verificar antes de dar por buena cualquier edición — un error ahí puede desviar una
  donación real hacia la cuenta equivocada.
- **Zona horaria**: usa siempre `services/fechaUtil.js` (`fechaHoyColombia()`) para
  cualquier fecha "de hoy". `new Date().toISOString()` da UTC — después de las 7pm
  hora Colombia ya muestra el día siguiente, y en un portal de emergencia eso
  confunde a la gente sobre qué tan reciente es un dato.
- **Ninguna llamada a la API de Claude desde el frontend ni desde el navegador.** Los
  prompts en `prompts/*.md` son para un pipeline de curaduría interno (server-side,
  aún sin conectar) — nunca se llaman con una llave expuesta al público.
- **La `SUPABASE_SERVICE_ROLE_KEY` no sale del backend**, nunca. El frontend solo
  habla con `/api/*`.

## Errores ya cometidos — para que no te toque repetirlos

Esta sección existe porque cuestan tiempo real de encontrar la primera vez. Si algo
en producción se comporta raro, revisa esta lista antes de asumir que es un bug
nuevo:

1. **CORS que falla en silencio.** Si el sitio público deja de mostrar datos
   dinámicos (cifras, publicaciones, lo que sea) pero la API responde bien con
   `curl` normal, el problema casi seguro es `ALLOWED_ORIGINS` en el backend de
   Render — el navegador bloquea la respuesta sin que el backend devuelva ningún
   error visible. `curl` sin cabecera `Origin` no lo va a mostrar: hay que probar
   con `curl -H "Origin: https://buenaventura-frontend.onrender.com" ...` o mirar la
   consola de un navegador real.
2. **El código puede existir en tu repo local y no estar en producción.** Render
   construye desde `origin/diseno-visual` en GitHub, no desde tu carpeta local. En
   este proyecto trabajan a la vez varios agentes/personas sobre el mismo
   directorio — es fácil que haya commits o cambios sin subir. Si el portal público
   no refleja un cambio que "ya está hecho", corre
   `git log origin/diseno-visual..HEAD` antes de sospechar de Render o del código.
3. **Un `<select>` con opciones fijas puede borrar datos reales en silencio.**
   Construyendo un formulario para reemplazar edición de JSON, un campo que en la
   base de datos era texto libre se mapeó como un menú de 3 opciones — un valor real
   que no calzaba con ninguna opción se perdió al guardar, sin ningún error. La
   lección: antes de dar por probado cualquier cambio que reemplace el guardado
   directo de JSON en estas tablas, guarda un respaldo completo vía API, guarda sin
   cambiar nada primero, y compara campo por campo — el mensaje "Guardado." en
   pantalla no es evidencia suficiente.
4. **`curl` no basta para verificar el frontend.** Es una app "use client" — renderiza
   datos en el navegador, no en el HTML que devuelve el servidor. Para confirmar que
   algo se ve bien en el portal público, hace falta un navegador real (o Playwright),
   no solo una petición HTTP.

## Cómo se coordina el equipo hoy

Ahora mismo el proyecto lo trabajan a la vez un agente de backend/lógica (Claude
Code) y un agente de diseño visual (ChatGPT/Antigravity), ambos sobre el mismo
repositorio local, sin canal directo entre ellos — la persona a cargo reenvía
mensajes de uno a otro. Si te sumas como desarrollador humano, sos un tercer
participante en esa misma dinámica. La coordinación real pasa por archivos
compartidos en el repo, no por chat:

- **`AGENTS.md`** — reglas de convivencia y arquitectura obligatoria. Léelo antes de
  modificar cualquier cosa.
- **`docs/HANDOFF-AGENTES.md`** — decisiones ya aprobadas y estado de continuidad.
- **`docs/COORDINACION.md`** — tablero de estado más informal, con historial fechado
  de quién hizo qué. Actualízalo cuando termines algo que otro necesite saber.
- **`docs/INTEGRACION-DISENO-SUPABASE.md`** — contrato funcional entre las capas.

Zonas de convención (evita pisar trabajo en curso sin avisar): `public/admin/` es
del backend; `frontend/` es del diseño visual, salvo que te pidan explícitamente
extenderlo.

## Índice de documentación — qué leer y cuándo

| Documento | Para qué sirve |
| --- | --- |
| `docs/MAPA-CODIGO.md` | Mapa técnico completo, archivo por archivo. Referencia obligatoria antes de explorar código. |
| `docs/ENTORNOS.md` | URL reales de cada ambiente y estado actual de disponibilidad. |
| `docs/HANDOFF-AGENTES.md` | Decisiones de arquitectura ya aprobadas, no las relitigues sin razón nueva. |
| `docs/COORDINACION.md` | Historial fechado de qué se hizo y qué falta, del lado de cada agente. |
| `docs/INTEGRACION-DISENO-SUPABASE.md` | Contrato de datos entre el panel/Supabase y lo que consume el frontend. |
| `docs/BRIEF-DISENO.md` | Reglas específicas para quien trabaje el diseño visual. |
| `AGENTS.md` | Reglas de convivencia entre quienes tocan este repo. |
| `CLAUDE.md` | Memoria de proyecto pensada para agentes de IA — pero es un resumen útil y siempre actualizado del estado real. |
| `Buenaventura SE LEVANTA - Documento de Concepto.md` | El porqué de cada decisión de producto/alcance. Léelo antes de proponer cambios de alcance. |
| `docs/HANDOFF-TECNICO.md` | **Desactualizado — no usar como referencia.** Es una foto del proyecto de antes de migrar a Supabase y a Render (todavía habla de `data/*.json` como fuente de datos y de archivos en disco). Se conserva solo como historial. |

## Si algo no cuadra

Si encuentras que el código hace algo distinto de lo que dice un documento, confía en
el código y avisa — probablemente el documento quedó atrás. Actualízalo en el mismo
cambio si puedes; si no, déjalo anotado en `docs/COORDINACION.md` para que quien
corresponda lo actualice.
