# GastronomIA · Aplicación para restaurantes

GastronomIA reúne el salón, la cocina y la caja en una aplicación web. El equipo registra pedidos y cobros. Los responsables del restaurante pueden consultar el costo de los platos, el inventario, los márgenes y el pronóstico de demanda.

La interfaz usa Nuxt 4 y Vue 3. El navegador llama a `/api/**`. Los handlers de Nitro en `server/api/**` mantienen la sesión y consultan la API NestJS. Algunas pantallas conservan datos de demostración en memoria.

## Desarrollo local

1. Arranca la API y sus servicios con la [guía del backend](https://github.com/Eduvent/gastronomia-backend#desarrollo-local).
2. Desde este repositorio instala las dependencias y crea tu configuración local.

   ```bash
   npm ci
   cp .env.example .env
   ```

3. En `.env`, configura `NUXT_API_BASE` con la dirección de NestJS. Docker Compose publica la API en `http://localhost:3001`. Usa un valor aleatorio de al menos 32 caracteres para `NUXT_SESSION_PASSWORD`. Configura `NUXT_DEMO_PASSWORD` si utilizas las herramientas de demostración.
4. Ejecuta `npm run dev` y abre <http://localhost:3000>.

## Comandos

| Comando | Uso |
| --- | --- |
| `npm run build` | Compilar la aplicación para producción |
| `npm run preview` | Servir la compilación local |
| `npx nuxt typecheck` | Revisar los tipos de TypeScript |
| `npm run test:e2e` | Ejecutar las pruebas de Playwright |
| `npm run test:visual` | Capturar las pantallas con la aplicación en marcha |

El [catálogo de vistas](CATALOGO-VISTAS.md) describe las pantallas. La [guía del frontend](frontend_context.md) recoge los contratos de integración y las decisiones de diseño. El [servicio de IA](https://github.com/Eduvent/gastronomia-core-ai) atiende las peticiones de pronóstico y chat que le envía el backend.

## Deploy

The production demo frontend targets **Vercel** from the `frontend/` directory. Keep browser and Nuxt client code on `/api/**`; Nitro server handlers stay as the BFF layer and proxy to the Render NestJS backend through `NUXT_API_BASE`.

### Required Vercel environment names

Configure names only in code/docs. Add real values through the Vercel dashboard or interactive CLI prompts; do not commit or print secret values.

| Variable | Purpose | Example value policy |
|---|---|---|
| `NUXT_SESSION_PASSWORD` | Sealed session-cookie secret for `nuxt-auth-utils` | 32+ random characters, secret value never committed |
| `NUXT_DEMO_PASSWORD` | Demo account password | Secret value managed in Vercel |
| `NUXT_API_BASE` | Render backend base URL consumed by Nitro BFF handlers | Provider URL only, for example the Render backend origin |

### Vercel quick path

Run these from the composite workspace root after reviewing the Vercel project target. The commands name variables but never include their values inline.

```bash
vercel deploy --dry --cwd frontend
vercel env add NUXT_SESSION_PASSWORD production --cwd frontend
vercel env add NUXT_DEMO_PASSWORD production --cwd frontend
vercel env add NUXT_API_BASE production --cwd frontend
vercel deploy --prod --cwd frontend
```

`NUXT_API_BASE` must point to the Render backend that exposes `/api/health` and the NestJS API. The frontend should continue calling local `/api/**` routes so the client does not need to know provider internals.

### Local container option

The older mock-only demo can still run as a single long-lived Node container for local walkthroughs. In the linked provider demo, prefer Vercel + Render + Supabase so the BFF is stateless and deployment checks can verify all services.

```bash
docker build -t gastronomia-frontend .
docker run -p 3000:3000 \
  -e NUXT_SESSION_PASSWORD="<redacted>" \
  -e NUXT_DEMO_PASSWORD="<redacted>" \
  -e NUXT_API_BASE="<render-backend-origin>" \
  gastronomia-frontend
```
