# CleanYourTV Wallpapers

Catálogo independiente para una futura integración; todavía no está conectado al launcher. `catalog.json` comienza vacío;

## Estructura y contrato

- `wallpapers/{mountains,oceans,forests,deserts,auroras,lakes}/`: imágenes por categoría.
- `catalog.json`: `schema_version` define el formato; `catalog_version` aumenta en cada publicación. `images` contiene entradas con identificador único estable, `name_es`, categoría, URL HTTPS pública y directa, `resolution` (ancho y alto), `size_bytes`, autor, licencia (nombre, URL y fuente) y SHA-256 hexadecimal del archivo publicado.
- Cada archivo publicado: WebP de 1920 × 1080, objetivo **200.000–500.000 bytes**; es un objetivo, no una garantía de calidad ni un límite técnico. Partir de originales con resolución suficiente y licencia compatible; registrar atribución y las modificaciones exigidas.

## Añadir y retirar imágenes

1. Verificar autoría, licencia, procedencia y resolución del original. Convertir a WebP Full HD y comprobar calidad, dimensiones, bytes y SHA-256; ajustar compresión sin deformar ni ampliar.
2. Añadir el archivo a su categoría y crear una entrada en `catalog.json` con una URL HTTPS real y estable; incrementar `catalog_version`. Publicar primero la imagen y luego el catálogo para evitar enlaces rotos.
3. Para retirar, eliminar la entrada e incrementar la versión; conservar temporalmente el archivo durante una transición si hay clientes con catálogos en caché y después retirarlo. La futura aplicación deberá tolerar imágenes ausentes, HTTP fallido y caché obsoleta.

Una vez exista una integración compatible y un alojamiento autorizado, cambiar el catálogo permitirá añadir o retirar entradas sin actualizar el APK. La versión actual del launcher no consulta este archivo. No incluir secretos ni datos personales.

## Créditos y licencias

Las fotografías y sus adaptaciones tienen licencias individuales. Consulta [CREDITOS.md](CREDITOS.md) para ver autores, fuentes, licencias y modificaciones.
