# Fase 3 de Terreno Conectado

Cierre del Proyecto APT. Presentación final ante la comisión el 10 de diciembre de 2026. Equipo: Daniel Ávila y Raúl González. Capstone PTY4614, Ingeniería en Informática, sede Alameda.

Producción: https://terrenoconectado.cl (la app en https://terrenoconectado.cl/app/).

## Evidencias

- **Evidencias Grupales:**
  - `Presentación Final del proyecto (Español)` (.pptx y .pdf): la presentación de 15 láminas para la comisión del 10 de diciembre de 2026. Dura unos 19 minutos: 10:50 de exposición y 8:00 de demo en vivo, dentro del máximo de 20 que fija la pauta de la ES4 (12 de exposición y 8 de demo sugeridos).
  - `Guion Presentación - 10 de diciembre` (.docx): qué dice cada integrante en cada lámina, con tiempos y un anexo de respuestas para las preguntas de la comisión.
- **Versiones anteriores:** `Presentación 19 de noviembre (14 láminas)` (.pptx y .pdf), preparada para el 19 de noviembre de 2026 y conservada sin cambios. Queda fuera de Evidencias Grupales para no confundirla con la entrega final.
- **Evidencias Individuales:** diario de reflexión 3.1 de cada integrante, identificado por apellido y nombre (`Avila_Daniel_…`, `Gonzalez_Raul_…`).

## Contenido de la presentación

Sigue el temario de la ES4 que entregó el docente y los campos del Informe Final (guía 3.3):

| Tema de la pauta | Láminas |
| :--- | :--- |
| Describe el problema | 2 El problema · 3 Objetivos |
| Vínculo con el perfil de egreso | 4 Perfil de egreso: las cuatro competencias definidas en la Fase 1 y cómo se aplicaron |
| Metodología | 5 Metodología: Scrum adaptado con sprints |
| Describe el producto | 6 La solución · 7 En terreno · 11 A quién le sirve |
| Arquitectura y tecnologías | 8 Arquitectura, en lenguaje técnico · 9 IA integrada: formularios desde una foto y resumen de Gerencia, con revisión humana (ADR-005) |
| Planificación original, alteraciones y lecciones | 10 Planificación: Carta Gantt de la Fase 1 contra lo real, antes de la demo |
| Demo en vivo de la funcionalidad relevante (8 minutos) | 12 Demo: captura sin señal, sincronización, supervisión, Gerencia, formulario con IA desde una foto y administración |
| Evidencias y validación | 13 Validación |
| Desarrollo profesional de cada integrante | 14 Desarrollo profesional, a partir del diario de reflexión 3.1 |
| Cierre | 15 Cierre: el producto terminado y un QR para probarlo |

Las dificultades y sus ajustes, incluida la retroalimentación de la Fase 2, y las ideas para después de la v1.4 están en el anexo del guion, para responder si la comisión pregunta.

El texto de las láminas usa al menos 16 pt (las etiquetas en Courier, 14 pt), para que se lea desde el fondo de la sala.

## Evidencia técnica de respaldo

- Informe final 2.6 (español e inglés), actualizado a la v1.4: [Fase 2/Evidencias Grupales](../Fase%202/Evidencias%20Grupales/)
- Diagramas actualizados: [fuentes SVG y descripción](Evidencias%20Proyecto/Documentacion/Diagramas/README.md).
- Diagramas de secuencia por historia de usuario (HU01 a HU16): [índice](Evidencias%20Proyecto/Documentacion/Diagramas/secuencias/README.md).
- Código fuente: [src](../src/LEEME.md) · Docker: [maquinasVirtuales](../maquinasVirtuales/LEEME.md)
- Código, especificaciones, pruebas e historial: https://github.com/danielandresavilaj-cell/terreno-conectado
- Artefactos ágiles (Product Vision, Product Backlog, Sprint Backlog, Definition of Done, actas de retrospectiva): [Fase 2/Evidencias Proyecto (version Agil)](../Fase%202/Evidencias%20Proyecto%20%28version%20Agil%29/)
- Resultados de validación al 18-11-2026:
  - 816 pruebas automatizadas;
  - 28 E2E y de caos en CI nocturno;
  - matriz de requisitos en 100 % verde en lo implementado;
  - Lighthouse móvil 87;
  - aceptación en iPhone.
