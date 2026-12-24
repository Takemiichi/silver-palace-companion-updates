# Registro de cambios

## 2026-12-23
- Añadido el canal estable `updates/manifest.json` para datos curados del juego.
- Documentado el formato `schema_version: 1` para paquetes de personajes.
- La aplicación 0.3.39 puede comprobar el manifiesto cada 24 horas y desde el botón manual.
- Los paquetes se validan por HTTPS, ruta permitida, tamaño, SHA-256, esquema, IDs y campos autorizados.
- La aplicación pide confirmación antes de aplicar datos y crea una copia del catálogo.
- Los retratos locales, preferencias, favoritos, equipos y materiales personales quedan fuera del paquete.
- El manifiesto inicia en modo `monitoring`, con juego 1.0 verificado y sin paquete curado publicado.
- Se mantiene el bloqueo de redistribución de retratos sin autorización expresa.

## Anteriores
- Añadido el manifiesto de retratos en modo `awaiting_permission`, sin imágenes descargables.
- Preparada la conexión segura de recursos visuales.
