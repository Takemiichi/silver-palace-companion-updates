# Silver Palace Companion | Actualizaciones

Repositorio público de metadatos para **Silver Palace Companion**.

- Versión de escritorio con conexión al repositorio: **0.3.22**
- Rama estable: `main`
- Manifiesto: [`resources/resources_manifest.json`](resources/resources_manifest.json)
- URL usada por la aplicación: https://raw.githubusercontent.com/Takemiichi/silver-palace-companion-updates/main/resources/resources_manifest.json

## Estado actual

**Conexión preparada. Recursos visuales pendientes de autorización.**

El manifiesto activo utiliza `schema_version: 1`, `status: awaiting_permission` y una lista `assets` vacía. La aplicación 0.3.22 reconoce este estado, confirma que el repositorio responde y conserva intactas las tarjetas locales. No se ofrecen descargas hasta que exista autorización para redistribuir los archivos.

## Publicación futura

Cuando los titulares confirmen por escrito los permisos, el manifiesto podrá cambiar a `status: published` e incluir una entrada por cada archivo WebP autorizado. Cada entrada deberá contener `id`, `filename`, `url`, `sha256` y `size_bytes`.

La aplicación verifica HTTPS, IDs permitidos, nombre exacto, formato WebP, tamaño y SHA-256 antes de reemplazar un archivo local.

## Derechos y atribución

Las ilustraciones, retratos y tarjetas del juego pertenecen a sus respectivos titulares. Este repositorio no redistribuirá esos materiales mientras no se confirme la autorización aplicable. La atribución por sí sola no concede derechos de redistribución.

Silver Palace Companion es un proyecto comunitario no oficial y no está afiliado con Elementa.
