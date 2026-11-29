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

---

## Reglas de Kobia Inteligencia Ancestral S.A.S

Esto lo leen Antigravity (agente nativo) y Codex CLI en este repositorio — equivalente a lo que `CLAUDE.md` ya es para Claude Code, si existe uno en esta carpeta.

### Por qué existe Kobia

Lee `D:\Documentos\KobiaSoluciones\FILOSOFIA.md` antes de decisiones de diseño o producto. Resumen: *"No es tecnología. Es dignidad."* — se sirve al emprendedor de la economía popular colombiana. Dos pruebas: **el principio de los 10 segundos** y **la pregunta de la dignidad** (¿esto dignifica o complica?).

### Reglas de Oro y políticas corporativas

Lee `D:\Documentos\KobiaSoluciones\POLITICAS_DESARROLLO_CORPORATIVAS.md` (11 Reglas de Oro) y, antes de cualquier cambio visual, `D:\Documentos\KobiaSoluciones\KOBIA_BRAND_GUIDE.md`.

### Este proyecto específico — riesgo real

"Buenaventura SE LEVANTA" es un portal de ayuda tras un sismo — maneja datos de personas afectadas por un desastre real, y **el repo (`Buenaventura-se-levanta`) es público**. Doble cuidado: nunca exponer un dato personal/sensible en el frontend público ni en un commit; verificar dos veces antes de tocar `supabase/` o cualquier ruta que mueva datos de personas reales.

### Trabajas junto a otros dos cerebros

Esquema de tres modelos, cada uno con una franja donde es claramente mejor (detalle completo en `~/.claude/CLAUDE.md`, cerebro global de Claude Code en esta máquina): **Claude Code** conduce; **Codex** revisa (nunca auto-revisión), hace revisión adversarial, rescata tras intentos fallidos, y genera imágenes/diseño alineadas con `KOBIA_BRAND_GUIDE.md`; **Antigravity** (si eres tú leyendo esto) cubre multimodal real — video, audio, PDFs grandes, escaneo de repos — no revisión de código, para no triplicar el trabajo de Codex. Delegar solo cuando el resultado sale mejor, más correcto o más rápido así.

### Mapa de proyectos Kobia

Tabla completa verificada 2026-09-27 en `D:\Documentos\KobiaSoluciones\CLAUDE.md`.

<!-- KOBIA:DESARROLLO-GLOBAL:INICIO -->
## Desarrollo con suscripciones — regla común

Leer `D:/Documentos/KobiaSoluciones/POLITICAS_DESARROLLO_CORPORATIVAS.md`, §15. Consultar `CATALOGO_KOBIA.md` antes de crear recursos; operación bajo demanda en `DESARROLLO_SUSCRIPCIONES.md` del mismo directorio. Mantener las instrucciones, pruebas obligatorias y zonas de riesgo propias de este proyecto.

Contexto breve y detalle por módulos; reutilizar mapas y evidencia válida. No repetir revisiones sin bloqueante concreto ni suites completas por rutina. Medir consumo observable, tiempo, reintentos y calidad antes de afirmar ahorro. El freno único es global en Claude Code; no bloquea herramientas de Codex o Antigravity. Estas reglas de desarrollo no cambian las API de la aplicación. No hacer commit, push ni despliegue sin instrucción.
<!-- KOBIA:DESARROLLO-GLOBAL:FIN -->
