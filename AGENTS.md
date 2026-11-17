# Guía canónica para agentes

## Producto aprobado

- El frontend oficial es el código de [`frontend/`](./frontend/) — el diseño visual
  y el contenido (`app/page.tsx`, `app/globals.css`, `public/media/`) son los
  aprobados originalmente en <https://buenaventura-se-levanta.millerocoro.chatgpt.site>.
- **Migrado de Vinext/Cloudflare a Next.js estándar** (14 de agosto de 2026) para
  poder desplegarse en Render junto al backend. El diseño no cambió — solo se quitó
  el andamiaje de Cloudflare Workers/Wrangler/D1/Drizzle que no se usaba
  (confirmado sin referencias desde `app/`) y las herramientas de build pasaron a
  ser el CLI estándar de Next.js (`next dev` / `next build` / `next start`).
  Efecto secundario positivo: ya no depende del inicio de sesión con ChatGPT que
  imponía la plataforma "Sites" — el portal es público sin cuenta.
- No reconstruir ni sustituir este diseño por los antiguos `public/index*.html`
  (ya fueron eliminados).
- La carpeta `public/` de la raíz contiene únicamente recursos heredados del backend;
  no es la interfaz pública canónica.

## Arquitectura obligatoria

- `frontend/`: portal público Next.js (React 19, App Router), desplegable como
  cualquier app Next.js estándar — sin dependencias de Cloudflare. Solo usa
  `NEXT_PUBLIC_API_BASE_URL`; nunca debe recibir secretos de Supabase.
- raíz del repositorio: backend Express, API pública y panel administrativo.
- `/admin`: edición autenticada del contenido.
- `/api/*`: contrato de lectura que consume el frontend.
- Supabase: fuente única de datos y Storage mediante el backend.

Mantener una sola cadena de actualización:

`panel /admin -> backend Express -> Supabase -> /api -> frontend aprobado`

No crear copias paralelas de datos en el frontend. El contenido de respaldo del
frontend solo evita una pantalla vacía si el API está temporalmente fuera de línea.

## Antes de modificar

1. Leer [`docs/HANDOFF-AGENTES.md`](./docs/HANDOFF-AGENTES.md).
2. Leer [`docs/INTEGRACION-DISENO-SUPABASE.md`](./docs/INTEGRACION-DISENO-SUPABASE.md).
3. Consultar [`docs/ENTORNOS.md`](./docs/ENTORNOS.md) para las URL públicas.
4. No añadir `.env`, contraseñas, claves `service_role` ni tokens al repositorio.

## Verificación mínima

- Backend: `npm test` desde la raíz.
- Frontend: `npm test` desde `frontend/`.
- Cualquier cambio de contrato debe conservar o actualizar simultáneamente:
  rutas del API, panel, migraciones de Supabase, tipos/normalizadores del frontend
  y documentación.

<!-- KOBIA:DESARROLLO-GLOBAL:INICIO -->
## Desarrollo con suscripciones — regla común

Leer `D:/Documentos/KobiaSoluciones/POLITICAS_DESARROLLO_CORPORATIVAS.md`, §15. Consultar `CATALOGO_KOBIA.md` antes de crear recursos; operación bajo demanda en `DESARROLLO_SUSCRIPCIONES.md` del mismo directorio. Mantener las instrucciones, pruebas obligatorias y zonas de riesgo propias de este proyecto.

Contexto breve y detalle por módulos; reutilizar mapas y evidencia válida. No repetir revisiones sin bloqueante concreto ni suites completas por rutina. Medir consumo observable, tiempo, reintentos y calidad antes de afirmar ahorro. El freno único es global en Claude Code; no bloquea herramientas de Codex o Antigravity. Estas reglas de desarrollo no cambian las API de la aplicación. No hacer commit, push ni despliegue sin instrucción.
<!-- KOBIA:DESARROLLO-GLOBAL:FIN -->
