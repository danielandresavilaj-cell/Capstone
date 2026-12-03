# Diagramas actualizados de Terreno Conectado

**Revisión:** Fase 3 · 30 de noviembre de 2026
**Fuente:** código y 28 migraciones del commit `0442c94` (v1.4) del [repositorio de producto](https://github.com/danielandresavilaj-cell/terreno-conectado).

Estos cinco diagramas reemplazan a la versión del 18 de noviembre, que tenía relaciones incorrectas en el modelo ER y textos fuera de sus cajas (queda en el historial de Git). Son los mismos insertos en el Documento 05 - Diseño, revisión 04. Los originales de Fase 2 se conservan como registro del corte anterior.

- `arquitectura.png`: zonas del dispositivo, la VM y los servicios externos, con la comunicación entre ellos (agregado el 3 de diciembre de 2026 para la revisión 04 del Documento 05).
- `casos-uso.svg`: actores y operaciones de la v1.4, incluidas captura sin señal, QR, firma y seguimiento de hallazgos.
- `clases.svg`: tipos locales, módulos de captura y sincronización, y servicios NestJS.
- `componentes.svg`: PWA, almacenamiento local, entrada HTTPS, API, PostgreSQL, adjuntos, respaldo y despliegue.
- `modelo-er.svg`: relaciones principales, con activos QR, firmas y hallazgos de inspección o de bitácora.
- `secuencia.svg`: captura sin señal, sincronización idempotente, RLS y gestión posterior.

La carpeta [`secuencias/`](secuencias/README.md) tiene un diagrama de secuencia por cada historia de usuario implementada (HU01 a HU16), en SVG y PNG. Son los del anexo del Documento 05, revisión 05 (3 de diciembre de 2026).

El modelo ER es una vista resumida de 18 de las 22 tablas de dominio. Los avisos y la programación recurrente no se muestran como funciones disponibles.
