# Código fuente de Terreno Conectado

Copia del código del producto, tomada del repositorio de desarrollo:

- **Repositorio:** https://github.com/danielandresavilaj-cell/terreno-conectado
- **Commit:** [`0442c94`](https://github.com/danielandresavilaj-cell/terreno-conectado/tree/0442c94c8663c70c04a5c9b00277cea9c58505e5) (18-11-2026, v1.4)
- **En producción:** https://terrenoconectado.cl, desplegada desde `4444a80`. Los commits posteriores hasta `0442c94` cambian documentación, la medición de rendimiento y el script de datos de demostración; no cambian la aplicación.

El historial de commits, los pull requests y los aportes de cada integrante están en el repositorio de desarrollo. Esta carpeta es solo una copia fechada.

No se copiaron `Fase 1/` ni `docs-evidencia/`, porque son documentos de la asignatura que ya están en este repositorio. Por eso algunos enlaces del `README.md` de esta carpeta hacia esas rutas no abren aquí.

| Carpeta | Qué contiene |
| :--- | :--- |
| `frontend/` | PWA React + Vite, con captura sin conexión en Dexie (IndexedDB) |
| `backend/` | API NestJS, migraciones y pruebas con PostgreSQL 16 y RLS |
| `shared/` | Tipos, contratos y validaciones compartidas |
| `infra/` | Docker, Caddy, respaldos y operación |
| `landing/` | Página pública |
| `specs/`, `plans/`, `tasks/`, `adr/` | Especificaciones, diseño, tareas y decisiones de arquitectura |

## Ejecución local

Requisitos: Node.js 22.12 o superior y Docker activo. Desde esta carpeta (`src/`):

```sh
npm ci
```

Crear el archivo `.env` a partir de `.env.example`. Luego:

```sh
docker compose -f infra/docker-compose.yml up -d
npm run build --workspace @terreno/shared
npm run db:migrate --workspace @terreno/backend
npm run db:seed --workspace @terreno/backend
npm run dev:backend
```

En otra terminal, desde la misma carpeta:

```sh
npm run dev:frontend
```

La app queda en http://localhost:5173 y la API en http://localhost:3000. Los valores de `.env.example` son solo para desarrollo local.
