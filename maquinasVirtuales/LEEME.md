# Configuración de Docker y de la máquina virtual

Copia de los archivos de Docker del producto, tomada del commit `0442c94` de [terreno-conectado](https://github.com/danielandresavilaj-cell/terreno-conectado). No contiene claves: los secretos viven solo en la máquina virtual.

| Archivo | Para qué sirve | Ubicación en el código |
| :--- | :--- | :--- |
| `docker-compose.yml` | PostgreSQL 16 local para desarrollo | `src/infra/` |
| `docker-compose.prod.yml` | Producción: Caddy, frontend, API y base de datos | `src/infra/` |
| `backend.Dockerfile` | Imagen de la API NestJS | `src/backend/Dockerfile` |
| `frontend.Dockerfile` | Imagen del frontend (nginx con la PWA y la página pública) | `src/infra/` |
| `Caddyfile` | HTTPS automático y enrutamiento | `src/infra/` |
| `nginx.conf` | Rutas de la página pública y de la PWA | `src/infra/` |
| `postgres/init/` | Creación del rol de la aplicación, sujeto a RLS | `src/infra/postgres/init/` |
| `docker-data.conf` | Evita que Docker arranque sin el disco de datos | `src/infra/` |
| `.env.prod.example` | Plantilla de variables, sin valores reales | `src/infra/` |
| `.dockerignore` | Archivos que no entran a las imágenes | `src/` |

## Base de datos local

Desde esta carpeta:

```sh
docker compose up -d
```

## Imágenes

Se construyen desde `src/`, porque el contexto es la raíz del monorepo:

```sh
docker build -f backend/Dockerfile -t terreno-backend .
docker build -f infra/frontend.Dockerfile -t terreno-frontend .
```

## Producción

Una VM ARM en Oracle Cloud con Docker Compose. Solo Caddy publica puertos (80 y 443); la API y PostgreSQL quedan en la red interna. La preparación de la VM está en [`ORACLE-FREE.md`](../src/infra/ORACLE-FREE.md) y la operación y los respaldos en [`OPERACION.md`](../src/infra/OPERACION.md).
