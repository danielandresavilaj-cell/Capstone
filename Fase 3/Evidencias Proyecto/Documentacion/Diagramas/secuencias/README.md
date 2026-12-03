# Diagramas de secuencia por historia de usuario

**Revisión:** Fase 3 · 3 de diciembre de 2026
**Fuente:** código del commit `0442c94` (v1.4) del [repositorio de producto](https://github.com/danielandresavilaj-cell/terreno-conectado): controladores y servicios NestJS, y la PWA.

Un diagrama por cada historia de usuario implementada en la v1.4 (HU01 a HU16), con la misma numeración del Product Backlog (Documento 02). HU17 (programar inspecciones) y HU18 (avisos por correo) no están implementadas y no tienen diagrama. Son los mismos del anexo del Documento 05 - Diseño, revisión 05.

Cómo leerlos: las flechas continuas son mensajes numerados; las discontinuas, respuestas. Los marcos `alt`, `opt` y `loop` muestran alternativas, pasos opcionales y repeticiones. Cada diagrama está en SVG (original, escalable) y PNG (para insertar en documentos).

| Historia | Qué muestra | Archivo |
| :--- | :--- | :--- |
| HU01 Acceso por empresa | Inicio de sesión con empresa y rol; cada consulta posterior queda limitada a esa empresa. | [SVG](HU01-acceso-por-empresa.svg) · [PNG](HU01-acceso-por-empresa.png) |
| HU02 Captura persistente | La inspección se completa y se guarda en el teléfono, con o sin señal. | [SVG](HU02-captura-persistente.svg) · [PNG](HU02-captura-persistente.png) |
| HU03 Foto de evidencia | La foto se comprime en el teléfono, se guarda sin señal y viaja con el lote. | [SVG](HU03-foto-de-evidencia.svg) · [PNG](HU03-foto-de-evidencia.png) |
| HU04 Sincronización idempotente | Al volver la señal, la cola se envía por lotes sin perder ni duplicar. | [SVG](HU04-sincronizacion-idempotente.svg) · [PNG](HU04-sincronizacion-idempotente.png) |
| HU05 Importación y publicación | Un Excel se convierte en un formulario revisado por una persona antes de publicarse. | [SVG](HU05-importacion-y-publicacion.svg) · [PNG](HU05-importacion-y-publicacion.png) |
| HU06 Asignación de formularios | El administrador decide qué formularios ve cada rol en cada faena. | [SVG](HU06-asignacion-de-formularios.svg) · [PNG](HU06-asignacion-de-formularios.png) |
| HU07 Revisión y exportación | Supervisión revisa la inspección con su autor y evidencia, y exporta el documento original rellenado. | [SVG](HU07-revision-y-exportacion.svg) · [PNG](HU07-revision-y-exportacion.png) |
| HU08 Bitácora y conflictos | La bitácora se escribe sin señal; supervisión la consulta y revisa los conflictos de sincronización. | [SVG](HU08-bitacora-y-conflictos.svg) · [PNG](HU08-bitacora-y-conflictos.png) |
| HU09 Publicación y recuperación | Despliegue reproducible con verificación y vuelta atrás, y respaldo diario fuera de la VM. | [SVG](HU09-publicacion-y-recuperacion.svg) · [PNG](HU09-publicacion-y-recuperacion.png) |
| HU10 Aceptación en dispositivo | La PWA instalada abre sin red y la cola sobrevive al vencimiento de la sesión. | [SVG](HU10-aceptacion-en-dispositivo.svg) · [PNG](HU10-aceptacion-en-dispositivo.png) |
| HU11 Cierre con firma | El inspector firma sin señal; supervisión cofirma en línea cuando la plantilla lo exige. | [SVG](HU11-cierre-con-firma.svg) · [PNG](HU11-cierre-con-firma.png) |
| HU12 Activos con QR | El QR identifica un equipo y abre su formulario, también sin señal. | [SVG](HU12-activos-con-qr.svg) · [PNG](HU12-activos-con-qr.png) |
| HU13 Acción correctiva | Cada hallazgo o alerta tiene responsable, plazo, avance y cierre con nota. | [SVG](HU13-accion-correctiva.svg) · [PNG](HU13-accion-correctiva.png) |
| HU14 Formularios desde cualquier fuente | Word, PDF, foto, catálogo o desde cero; la IA propone y una persona decide. | [SVG](HU14-formularios-desde-cualquier-fuente.svg) · [PNG](HU14-formularios-desde-cualquier-fuente.png) |
| HU15 Gerencia para decidir | Lo urgente arriba, la tendencia, un resumen del período y la exportación de lo que se mira. | [SVG](HU15-gerencia-para-decidir.svg) · [PNG](HU15-gerencia-para-decidir.png) |
| HU16 Administración del equipo | El administrador de empresa crea faenas y cuentas, y limita dónde captura cada persona. | [SVG](HU16-administracion-del-equipo.svg) · [PNG](HU16-administracion-del-equipo.png) |
