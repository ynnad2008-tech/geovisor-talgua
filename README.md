# Geovisor microcuenca Talgua

Visor web estatico (MapLibre GL JS) que muestra tres capas alojadas en Supabase/PostGIS:

- `microcuenca_talgua` (poligono)
- `drenaje_microcuenca` (lineas, grosor segun el campo `orden`)
- `red_vial` (lineas, visible desde el zoom 9)

## Como funciona

El visor no lee las tablas directamente. Llama a dos funciones RPC de Supabase:

- `mvt_capa(capa, z, x, y)`: devuelve la tesela vectorial (MVT en base64) de una capa. Las geometrias estan en EPSG:32616 y se reproyectan a 3857 al generar la tesela.
- `capas_extent()`: devuelve la extension de la microcuenca en EPSG:4326 para centrar el mapa.

Las tablas tienen RLS activo y sin politicas para la clave publica. Solo las dos funciones se pueden ejecutar con la clave anon.

## Publicar con GitHub Pages

1. En el repositorio, ve a Settings > Pages.
2. En Source elige Deploy from a branch, rama `main`, carpeta `/ (root)`.
3. Guarda. La URL sera `https://ynnad2008-tech.github.io/geovisor-talgua/`.

## Seguridad

`SUPABASE_ANON_KEY` en `index.html` es la clave publica (anon). Nunca pongas aqui la clave `service_role`.

## Notas

- Mapa base: OpenStreetMap (raster). Respeta su politica de uso de teselas.
- Si cambias las columnas de las tablas, actualiza la funcion `mvt_capa` en Supabase.
