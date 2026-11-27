---
name: "metaads-downloader"
description: "Descarga o recopila los anuncios de un competidor desde un link de la Biblioteca de anuncios de Meta, cada uno en su carpeta con imagen o video y un .txt con título, texto, llamada a la acción, destino, ID y días corriendo, dentro del producto en Brain Scale. Usar con /metaads-downloader o \"bajame los anuncios de X\"."
---

# /metaads-downloader: bajar los anuncios del competidor

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md` e `Índice.md`. Los anuncios se guardan en `Productos/<producto>/Competencia/Anuncios/`.

## 1. Entrada
Un link de la Biblioteca de anuncios (página del anunciante o búsqueda filtrada) y el producto al que corresponde. Si falta el producto, preguntá.

## 2. Recorrer los anuncios
Con el navegador, abrí el link y recorré los anuncios activos **de la oferta que modelamos** (filtrá por página de destino). Priorizá los más viejos (los más escalados).

## 3. Guardar uno por carpeta
Para cada anuncio: carpeta `AD1_IMG`, `AD2_VID`, ... con:
- El archivo de imagen o video en la mejor calidad disponible, si se puede descargar desde el navegador. Si el entorno no permite descargar, guardá el link directo al anuncio y una descripción precisa de la imagen o del video (escenas, texto en pantalla).
- `anuncio.txt` con: título, texto principal completo, descripción, llamada a la acción, URL de destino, ID del anuncio, fecha de inicio y días corriendo, plataformas, idioma/país.

## 4. Resumen
Creá `Productos/<producto>/Competencia/Resumen de anuncios.md`: cuántos anuncios, % video vs imagen, los 5 más viejos, ganchos que se repiten. Línea en `Bitácora.md`.

## Honestidad
Si no se puede descargar un archivo, decilo; nunca inventes texto de un anuncio que no viste.