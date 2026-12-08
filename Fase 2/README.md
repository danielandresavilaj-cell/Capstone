# Fase 2 de Terreno Conectado

Corte: 16 de octubre de 2026. Equipo: Daniel Ávila y Raúl González. Capstone PTY4614, Ingeniería en Informática, sede Alameda. Docente consignado en Fase 1: Carlos Herrera.

Producción actual: https://terrenoconectado.cl (la demo de este corte estaba en un subdominio de DuckDNS, retirado el 14-11-2026).

> **Actualización 18-11-2026.** Los documentos ágiles se actualizaron al cierre del Sprint 3: Product Vision, Product Backlog y Definition of Done pasan a la revisión 03, y se agregan el **Documento 03 - Sprint Backlog** y el **Documento 06 - Retrospectivas**. El resto de esta página conserva el corte del 16-10-2026.
>
> **Actualización 30-11-2026.** El informe final 2.6 (español e inglés) y el Documento 05 - Diseño (revisión 03) se actualizaron a la v1.4 en producción.
>
> **Actualización 08-12-2026.** El informe final 2.6 en español incorpora índice, Abstract y Resumen, y es la versión entregada en el AVA.
>
> **Actualización 03-12-2026.** El Documento 05 - Diseño pasa a la revisión 04: agrega principios y decisiones, diagrama de arquitectura, componentes, comunicación entre servicios, diccionario del modelo de datos, diseño Docker, seguridad y trazabilidad con las historias de usuario. El mismo día pasa a la revisión 05, con un anexo de 16 diagramas de secuencia, uno por cada historia de usuario implementada. El Documento 06 - Retrospectivas pasa a la revisión 02: una acta por sprint, en su propia página, con los datos de la reunión y espacio para la firma de los integrantes y del docente. Más tarde, el Documento 05 pasa a la revisión 06: agrega requisitos no funcionales con su verificación, la estrategia de pruebas con sus resultados y la innovación, y corrige el número de revisión de la portada.

## Entrega organizada según el correo y la pauta

- **Evidencias Grupales:** 2.4 en español e inglés, 2.6 en español e inglés e informe de avance corregido. En Evidencias Individuales se agrega la autoevaluación 2.2 de Daniel.
- **Evidencias Individuales:** diario 2.1 identificado por apellido/nombre de cada estudiante.
- **Evidencias Proyecto (version Agil):** 01 Product Vision, 02 Product Backlog, 03 Sprint Backlog, 04 Definition of Done, 05 Diseño y 06 Retrospectivas (03 y 06 agregados el 18-11-2026; 06 en formato de acta desde el 03-12-2026).
- **Evidencias Proyecto:** Presentación Proyecto.pptx, documentación y Sistema (Aplicacion / Base de datos).

## Documentación específica de la Fase 2

Dónde está cada tema que pide el docente para la Fase 2 (lámina «Documentación Especifica Fase 2»). Salvo que se indique otra cosa, las secciones son del [Documento 05 - Diseño](Evidencias%20Proyecto%20%28version%20Agil%29/Documento%2005%20-%20Documento%20de%20Dise%C3%B1o.docx), revisión 06.

| Tema | Dónde está |
| :--- | :--- |
| Arquitectura | Principios y decisiones, Arquitectura de la solución (diagrama, componentes y comunicación entre servicios) |
| Modelo de datos | Modelo E-R y diccionario de las 22 tablas; también [Base de datos](Evidencias%20Proyecto/Sistema/Base%20de%20datos/README.md) |
| Diagramas UML mínimos | Casos de uso, clases, secuencia principal, componentes y un diagrama de secuencia por historia de usuario (anexo); fuentes en [Diagramas](../Fase%203/Evidencias%20Proyecto/Documentacion/Diagramas/README.md) |
| Requisitos no funcionales | Requisitos no funcionales: NFR-01 a NFR-12 con su meta, verificación y estado |
| Docker | Diseño Docker: servicios, imágenes, redes, salud y volúmenes |
| Pruebas | Estrategia de pruebas y resultados: niveles, 816 pruebas, caos 1 a 7, matriz de requisitos y aceptación en iPhone |
| Innovación | Innovación: qué distingue al producto y su evidencia |

Se conserva únicamente la versión ágil, acorde con el desarrollo iterativo e incremental, el backlog y los criterios de aceptación utilizados por el equipo.

Las guías 2.6 documentan los resultados alcanzados al corte y sus limitaciones. No certifican finalización de todas las pruebas físicas. Diarios y conclusiones personales requieren lectura y validación de su respectivo integrante antes de la entrega académica.

## Mapeo de la pauta sumativa

| Criterio | Archivos o evidencia | Qué permite comprobar |
|---|---|---|
| 1 Ajustes (10%) | Guía 2.4, informe §6 | Dificultad, corrección y evidencia de resultado. |
| 2 Metodología (10%) | 2.4, Product Vision, Product Backlog, Sprint Backlog, DoD y Retrospectivas | Scrum adaptado con SDD: sprints, requisitos, aceptación y mejora continua. |
| 3 Evidencias técnicas (25%) | Diseño, Documentacion y Sistema | Documentación, código, pruebas, esquema y demo. |
| 4 Lenguaje técnico (5%) | Informe y documento de diseño | Offline-first, RLS, outbox e idempotencia definidos con precisión. |
| 5 Redacción y referencias (5%) | Informe, guías y bibliografía | Idiomas requeridos y enlaces verificables. |
| 6 Estructura y Git (20%) | Índice de Fase 2 y commit de entrega | Archivos por categoría, esquema y snapshots identificados. |
| 7 Aportes individuales (15%) | Contribuciones-equipo y diarios | Enlaces reales por integrante; no se deduce equidad de conteos. |
| 8 Trabajo de equipo (10%) | Presentación y ensayo | Participación de ambos y dominio del tema; requiere exposición. |

## Estado técnico al corte del 16-10-2026

> Esta sección conserva el estado de la entrega de la Fase 2. Varios de los pendientes que lista se cerraron después, como la aceptación en un teléfono real (iPhone, Sprint 3); el estado actual está en el Documento 05, revisión 06 (requisitos no funcionales y pruebas), y en el [índice de la Fase 3](../Fase%203/README.md).

Release `8185fd75c143a8d414c179a051e75d1e7b348e32`. La publicación y validación CI tienen [ejecución identificada](https://github.com/danielandresavilaj-cell/terreno-conectado/actions/runs/38870126308), al igual que los [2 E2E dirigidos](https://github.com/danielandresavilaj-cell/terreno-conectado/actions/runs/38870622764). Los 17 E2E y siete caos de la evidencia histórica conservan su fecha, sin atribuirlos al release actual. No se reporta porcentaje de cobertura actual no recalculado.

Quedan pendientes el recorrido público controlado de importación Excel y foto offline, la instalación en Android/iOS, la sesión prolongada y la revisión cruzada del PR #160. La auditoría diaria de Actions requiere incorporar su workflow a main. El respaldo diario del servidor sí está activo.

## Índice de evidencia técnica

- [Resultados y límites](Evidencias%20Proyecto/Documentacion/Resultados-validacion.md)
- [Aportes del equipo](Evidencias%20Proyecto/Documentacion/Contribuciones-equipo.md)
- [Aplicación y recorrido](Evidencias%20Proyecto/Sistema/Aplicacion/README.md)
- [Base de datos](Evidencias%20Proyecto/Sistema/Base%20de%20datos/README.md)
- [Registro del snapshot](Evidencias%20Proyecto/Documentacion/manifest-snapshot.json)

Las fuentes oficiales del profesor se tomaron de https://github.com/FelipeKraussDOUC/capstone_2026_duoc_alameda. Las respuestas del equipo y la actualización técnica pertenecen a esta entrega. La Fase 1 se conserva como antecedente. El código fuente continúa en https://github.com/danielandresavilaj-cell/terreno-conectado.
