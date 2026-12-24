# Canal de datos de Silver Palace Companion

Este directorio publica metadatos y paquetes JSON revisados para el cliente de escritorio.

## Manifiesto estable

- Archivo: `updates/manifest.json`
- Cliente mínimo: `0.3.39`
- Comprobación automática del cliente: cada 24 horas.
- Comprobación manual: botón **Buscar actualizaciones**.
- Origen admitido por el cliente: este repositorio, servido por HTTPS desde `raw.githubusercontent.com`.

El cliente nunca descarga ni ejecuta código desde este canal. Solo acepta JSON con esquema conocido y campos de personaje permitidos.

## Estado inicial

El manifiesto inicial está en modo `monitoring`:
- Versión del juego registrada: **1.0**, contrastada con el calendario oficial publicado el 12-12-2026.
- Versión de datos curados: `0.0.0`.
- No existe todavía un paquete de datos curados publicado.

La sincronización automática de fichas que consulta las fuentes comunitarias ya integradas sigue funcionando por separado. El manifiesto no finge que haya un paquete nuevo cuando no se ha preparado ni revisado.

## Cómo publicar un paquete de datos

1. Preparar un archivo JSON dentro de `updates/packages/`.
2. Usar el esquema de abajo y comprobar manualmente las fuentes de cada cambio.
3. Calcular SHA-256 y tamaño exacto en bytes del archivo.
4. Actualizar `updates/manifest.json` con `status: "published"`, una nueva `data_version` y la referencia del paquete.
5. Añadir notas de versión en español y enlaces de fuente.

Ejemplo de descriptor en el manifiesto:

```json
{
  "filename": "spc-data-1.1.0.json",
  "url": "https://raw.githubusercontent.com/Takemiichi/silver-palace-companion-updates/main/updates/packages/spc-data-1.1.0.json",
  "sha256": "REEMPLAZAR_POR_SHA256_REAL",
  "size_bytes": 1234
}
```

El SHA-256 y el tamaño son valores ilustrativos hasta que se calcule el archivo final. No se debe publicar un descriptor con valores ficticios.

## Esquema del paquete (schema_version 1)

```json
{
  "schema_version": 1,
  "package_version": "2027.01.25.1",
  "game_version": "1.1",
  "release_notes_es": [
    "Resumen de los cambios verificados."
  ],
  "character_updates": [
    {
      "operation": "upsert_character",
      "character": {
        "id": "stable_character_id",
        "name": "Nombre del personaje",
        "rarity": "5★",
        "element": "Elemento",
        "identity": "Identidad",
        "combat_style": "Estilo",
        "skills_es": {},
        "build": {},
        "materials": {},
        "combos_es": {},
        "source_status": "Verificado; fuente comunitaria",
        "source_checked_at": "2027-01-25",
        "source_url": "https://fuente-verificada.example/"
      }
    }
  ]
}
```

El ejemplo es solo una plantilla; no contiene datos reales del juego. `package_version` debe coincidir exactamente con `data_version` del manifiesto.

Campos permitidos para cada personaje: `name`, `rarity`, `element`, `identity`, `combat_style`, `combat_role_es`, `combat_subrole_es`, `skills`, `skills_es`, `skills_es_source`, `skills_es_source_url`, `build`, `build_source`, `build_checked_at`, `materials`, `materials_source`, `materials_source_url`, `materials_checked_at`, `combos_es`, `combos_source_url`, `combos_checked_at`, `source_status`, `source_checked_at`, `source_url`, `profile_url`, `status`, `notes` y `release_status`.

No se permiten rutas de archivos, código, scripts, retratos ni referencias a archivos locales. Los retratos personales/importados quedan fuera de los paquetes.

## Qué hace el cliente

- Consulta el manifiesto automáticamente cada 24 horas y también desde el botón manual.
- Descarga un paquete solo desde la carpeta permitida del repositorio.
- Verifica HTTPS, ruta, tamaño y SHA-256 antes de leer el JSON.
- Valida operaciones, IDs y campos permitidos.
- Muestra el número de fichas afectadas y pide confirmación antes de aplicar.
- Crea una copia de seguridad de `data/personajes.json` antes de escribir.
- Conserva los campos locales que no estén incluidos en el paquete y nunca sustituye retratos ni preferencias.

La versión del programa de escritorio se sigue instalando mediante paquetes de versión. Este canal actualiza datos, no reemplaza `main.py` ni instala ejecutables.

## Alcance actual

La versión 0.3.39 aplica paquetes curados de fichas de personajes. Los módulos de Tier List, mapas y demás apartados recibirán sincronización específica cuando tengan sus propios formatos de datos integrados. No se debe anunciar que esos módulos se actualizan automáticamente hasta que esa integración exista.

Silver Palace Companion es un proyecto comunitario no oficial y no está afiliado con Elementa.
