# Silver Palace Companion | Actualizaciones

Repositorio público de metadatos para **Silver Palace Companion**.

- Cliente de escritorio compatible con el canal de datos: **0.3.39**
- Rama estable: `main`
- Manifiesto de retratos: [`resources/resources_manifest.json`](resources/resources_manifest.json)
- Manifiesto de datos del juego: [`updates/manifest.json`](updates/manifest.json)
- Especificación de paquetes: [`updates/README.md`](updates/README.md)

## Canal de actualizaciones de datos

La aplicación 0.3.39 consulta `updates/manifest.json` al iniciar (si han transcurrido 24 horas desde la última comprobación) y desde el botón manual.

El manifiesto inicial está en modo `monitoring`:
- Versión del juego registrada: **1.0**, contrastada con el [calendario oficial](https://silverpalace.elementagames.com/es-es/newsDetail?id=213) publicado el 12-12-2026.
- Versión de datos curados: `0.0.0`.
- Todavía no hay un paquete curado de datos publicado.

La sincronización de fichas que consulta fuentes comunitarias sigue funcionando por separado. Cuando se publique un paquete revisado, el cliente comprobará HTTPS, ruta, tamaño y SHA-256, validará el JSON y pedirá confirmación antes de aplicarlo. Siempre crea una copia del catálogo y no reemplaza retratos ni preferencias personales.

Este canal actualiza datos, no reemplaza el programa de escritorio ni ejecuta código descargado.

## Recursos visuales

Los retratos y tarjetas del juego pertenecen a sus respectivos titulares. El manifiesto de recursos usa actualmente `schema_version: 1`, `status: awaiting_permission` y una lista `assets` vacía. No se ofrecen descargas hasta que exista autorización para redistribuir los archivos.

La aplicación verifica HTTPS, IDs permitidos, nombre exacto, formato WebP, tamaño y SHA-256 antes de reemplazar un recurso permitido.

## Derechos y atribución

La atribución por sí sola no concede derechos de redistribución. Este repositorio no redistribuirá ilustraciones, retratos o tarjetas del juego mientras no se confirme la autorización aplicable.

Silver Palace Companion es un proyecto comunitario no oficial y no está afiliado con Elementa.
