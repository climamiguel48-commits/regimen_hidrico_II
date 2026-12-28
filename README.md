# Régimen hídrico · Índices Parte II — Clase íntegra en Quarto Reveal.js

Proyecto docente basado en **49 láminas** del archivo PowerPoint original.

## Qué incluye
- `index.qmd`: presentación Reveal.js con cada una de las **49 láminas originales**, seguida de una explicación propia; además de ejemplos y resúmenes didácticos.
- `figuras_originales/`: 49 imágenes de las láminas completas, incluidas tablas, figuras, diagramas y la lámina originalmente oculta 16.
- `transcripcion_original.qmd`: transcripción estructurada de todos los textos editables y tablas del PowerPoint, con enlaces a las imágenes.
- `tablas_originales/`: **21 tablas CSV** preservadas para reutilización; no se recalcularon ni corrigieron los datos de fuente.
- `slides.css`, `_quarto.yml`: formato y salida de GitHub Pages.

## Ejecutar en RStudio

En la **terminal** de RStudio, desde esta carpeta:

```bash
quarto preview index.qmd
```

Para generar `docs/` y publicar en GitHub Pages:

```bash
quarto render
```

Luego configurar GitHub Pages para publicar `main` / `docs`. No subir `.Rproj.user/`.

## Organización y criterio de fidelidad

La presentación reproduce visualmente las 49 láminas originales, en orden. Cada lámina se acompaña de una explicación docente y pregunta de comprobación. Se agregan ejemplos puntuales para mostrar cálculos y distinguir supuestos. Se **preservan literalmente** tablas y figuras en su versión original, incluso cuando existen incongruencias o abreviaciones que conviene discutir.

**Nota:** el PDF del PowerPoint se generó con LibreOffice, incluida la lámina 16, que estaba marcada como oculta. Las imágenes presentan el contenido visual representado por ese renderizador; para consulta absoluta del objeto original, conservar el archivo PPSX proporcionado.
