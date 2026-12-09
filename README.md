# GastronomIA

GastronomIA conecta el salón, la cocina y la caja de un restaurante con su inventario, sus costos y el pronóstico de demanda.

| Componente | Función | Desarrollo |
| --- | --- | --- |
| [Frontend](frontend/README.md) | Interfaz para operar el restaurante y consultar resultados | Nuxt 4 · npm |
| [Backend](backend/README.md) | API de negocio, aislamiento por restaurante y acceso a PostgreSQL | NestJS · Prisma · Bun |
| [Core AI](core-ai/README.md) | Pronóstico, consultas en lenguaje natural y extracción de documentos | FastAPI · Python 3.12 · uv |

## Decisiones de producto

Las [decisiones de diseño](docs/decisiones.md) explican por qué el costo por receta, el pronóstico y el chat trabajan juntos, qué implementa hoy cada componente y qué propuestas siguen pendientes.

## Desarrollo local

Clona el repositorio y entra en su raíz.

```bash
git clone https://github.com/Eduvent/gastronomia.git
cd gastronomia
```

Con Docker Compose y Bun, levanta la API, PostgreSQL, Redis y el servicio de IA. En un clon nuevo, el generador de claves crea `backend/.env`.

```bash
(cd backend && bun install --frozen-lockfile && bun run keys:gen)
docker compose -f backend/docker-compose.yml up -d --build
curl -fsS http://localhost:3001/api/health
curl -fsS http://localhost:8000/health
```

Para abrir la aplicación en <http://localhost:3000>, instala sus dependencias, configura la clave de sesión y ejecuta Nuxt siguiendo la [guía del frontend](frontend/README.md#desarrollo-local).

## Pruebas y despliegue

Cada componente conserva sus dependencias, pruebas y Dockerfile. Ejecuta las [pruebas de la API](backend/README.md#desarrollo-y-pruebas) desde `backend/`, las [pruebas de interfaz](frontend/README.md#comandos) desde `frontend/` y las [pruebas de IA](core-ai/README.md#running-tests) desde `core-ai/`. Cuando cambie un contrato entre servicios, prueba ambos extremos antes de publicarlo.

La [guía de despliegue](backend/docs/deploy-safe-demo.md) indica el directorio y las variables de cada servicio. Las [historias de usuario](backend/Product%20Backlog.md) y su [cobertura](backend/specs/TRACEABILITY.md) documentan el alcance del producto.
