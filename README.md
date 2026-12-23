# Silver Palace Companion | Actualizaciones

Repositorio público de metadatos y recursos de actualización para **Silver Palace Companion**.

- Aplicación de escritorio actual: **0.3.21**
- Rama estable: `main`
- Ruta prevista del manifiesto: `resources/resources_manifest.json`
- URL pública prevista: https://raw.githubusercontent.com/Takemiichi/silver-palace-companion-updates/main/resources/resources_manifest.json

## Estado

**Preparación inicial. Las actualizaciones remotas de imágenes todavía no están activadas.**

El cliente 0.3.21 exige un manifiesto compatible con `schema_version: 1` y al menos una entrada válida en `assets`. No se publica un manifiesto activo hasta disponer de archivos WebP que puedan redistribuirse legalmente y cuyas sumas SHA-256 y tamaños se hayan calculado sobre los archivos definitivos.

## Estructura prevista

```
resources/
  README.md
  resources_manifest.json          # Se publicará al autorizar los recursos
  portraits/
    <id>_titlecard.webp
```

El ejemplo de formato está en `resources/resources_manifest.example.json`. **No es un manifiesto activo** y no debe renombrarse ni usarse para configurar el cliente.

## Formato que valida Silver Palace Companion 0.3.21

Cada elemento de `assets` contiene:

- `id`: identificador permitido por la aplicación.
- `filename`: exactamente `<id>_titlecard.webp`.
- `url`: ruta HTTPS relativa al manifiesto, normalmente `portraits/<filename>`.
- `sha256`: SHA-256 hexadecimal de 64 caracteres del archivo final.
- `size_bytes`: tamaño exacto en bytes.

El cliente verifica el formato WebP, el ID, el nombre, el tamaño (si se indica) y SHA-256. Descarga solo imágenes nuevas o modificadas y conserva el archivo anterior si falla la validación.

## Derechos y atribución

Los retratos, ilustraciones, tarjetas y demás materiales del juego pertenecen a sus respectivos titulares. Este repositorio no redistribuirá esos materiales hasta confirmar que existe autorización para hacerlo. La atribución por sí sola no equivale a permiso de redistribución.

## Aviso

Silver Palace Companion es un proyecto comunitario no oficial y no está afiliado con Elementa.
