# GastronomIA · API para la gestión de restaurantes

Esta API conecta los pedidos de salón y cocina con la caja, el inventario y los costos por plato. Cada restaurante tiene su propio espacio de datos. La API también coordina el pronóstico de demanda y las consultas en lenguaje natural.

## Desarrollo local

Necesitas Docker con Compose y Bun. Para usar la configuración incluida, clona los tres componentes como carpetas hermanas. Si ya los tienes en `backend/`, `core-ai/` y `frontend/`, empieza en el segundo bloque.

```bash
git clone https://github.com/Eduvent/gastronomia-backend.git backend
git clone https://github.com/Eduvent/gastronomia-core-ai.git core-ai
git clone https://github.com/Eduvent/gastronomia-frontend.git frontend
```

Desde un clon nuevo, genera las claves de desarrollo. El generador crea el archivo local `.env`. Compose configura las conexiones entre los contenedores.

```bash
cd backend
bun install --frozen-lockfile
bun run keys:gen
docker compose up -d --build
```

Comprueba que la API y el servicio de IA responden en sus respectivos puertos.

```bash
curl -fsS http://localhost:3001/api/health
curl -fsS http://localhost:8000/health
```

El backend usa NestJS con Fastify, Prisma 6, PostgreSQL y Redis. El contenedor aplica las migraciones al arrancar. Para configurar la interfaz y abrir la aplicación, sigue la [guía del frontend](https://github.com/Eduvent/gastronomia-frontend#desarrollo-local).

## Desarrollo y pruebas

| Comando | Uso |
| --- | --- |
| `bun run build` | Compilar la API |
| `bun run test` | Ejecutar las pruebas unitarias y de contratos |
| `bun run test:e2e` | Ejecutar las pruebas de integración contra una base local dedicada a pruebas |
| `bun run start:dev` | Iniciar la API en el host con recarga automática |

Para ejecutar la API o las pruebas de integración en el host, configura en `.env` las conexiones a PostgreSQL y Redis y la URL de `core-ai`. Las variables están en [la plantilla de configuración](.env.example).

## Documentación del producto

- [Arquitectura y límites de los servicios](backend.md)
- [Historias de usuario y criterios de aceptación](Product%20Backlog.md)
- [Cobertura de funcionalidades y pruebas](specs/TRACEABILITY.md)
- [Configuración de despliegue](docs/deploy-safe-demo.md)
- [Servicio de pronóstico, chat y extracción](https://github.com/Eduvent/gastronomia-core-ai)

El framework [NestJS](https://github.com/nestjs/nest/blob/master/LICENSE) se distribuye con licencia MIT.
