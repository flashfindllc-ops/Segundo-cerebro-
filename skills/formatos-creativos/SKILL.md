---
name: "formatos-creativos"
description: "Decide en qué formato hacer los anuncios de una oferta (competencia + país + formatos nuevos) y lo guarda en el producto en Brain Scale. Usar con /formatos-creativos, \"qué formato uso en este país\", \"bolsa de anuncios\"."
---

# /formatos-creativos: en qué formato hacemos los anuncios

Español rioplatense, breve. Los anuncios no se inventan: salen de contar lo que ya vende. Se cruzan tres fuentes:

1. **La oferta que modelamos**: sus anuncios, uno por uno.
2. **El país de lanzamiento**: cómo anuncian los que más venden productos digitales ahí.
3. **Formatos nuevos**: los que crecen en la Biblioteca de anuncios y todavía no usamos.

Sale: **un formato para el país + los ángulos y dolores más repetidos + una tanda de 5 anuncios**, cada uno con el patrón que usa. Eso es lo que después produce `/anunciante-supremo`.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Índice.md`, `Manual.md` y `Productos/<producto>/Oferta.md`. Todo lo de esta skill se guarda en `Productos/<producto>/Formatos creativos/`.

## 1. Entrada (pedir solo lo que falta)
- Producto de Brain Scale al que corresponde.
- Link de la Biblioteca de anuncios de la competencia, su landing o el nombre de su página.
- País de lanzamiento e idioma.

## 2. La bolsa (anuncios de la oferta)
1. Si ya existe `Productos/<producto>/Competencia/Anuncios/` (de `/metaads-downloader`), usala y completá solo lo que falte. Si no existe, corré `/metaads-downloader` primero.
2. Para juntar más, abrí la página del competidor ordenada por impresiones:
   `https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=ALL&view_all_page_id=<PAGE_ID>&search_type=page&media_type=all&sort_data[mode]=total_impressions&sort_data[direction]=desc`
   y buscá el mismo producto en otras páginas (nombre del producto y frase gancho como palabra clave). Con el conector de Meta, `ads_library_search` sirve para la búsqueda.
3. Meta: 100 a 200 anuncios. Si hay más de 50, avisá cuántos son y arrancá por los 50 con más días activos; seguí con el resto si el usuario quiere. Si no se llega a 100, decí cuántos hay y por qué. Nunca inventes.
4. Guardá cada anuncio con la misma estructura de `/metaads-downloader` (`AD<n>_IMG|VID` con archivo y `anuncio.txt`).

## 3. Mirar todo, uno por uno
Para los videos usá `/watch` (o su `Competencia/Análisis de videos.md` si ya está). Una fila por anuncio en `Formatos creativos/fichas.csv`, sin resumir con muestras:

| Campo | Qué anotar |
|---|---|
| Persona | sí/no · mujer/hombre · edad aprox. · cara o solo manos |
| Voz | mujer/hombre · real o generada · ritmo · idioma |
| Formato | de la lista de abajo |
| Gancho | tipo (curiosidad, pregunta-dolor, autoridad, prueba) y primeras palabras textuales |
| Dolores | los que nombra |
| Promesa | y el número que usa |
| Otros | duración, música, llamada a la acción, días activo, id |

Después **contá**: «211 de 270 son persona a cámara», «el dolor X aparece 163 veces», qué formato tienen los que llevan más días. Lo que más dura activo pesa más que lo que más se repite.

## 4. El formato del país
1. En el idioma del país, buscá con palabras de producto digital (`ebook`, `pdf`, `guía`, `plantilla`, `curso`, `kit`), filtrado por país y ordenado por impresiones:
   `https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=<ISO>&q=<palabra>&search_type=keyword_unordered&media_type=all&sort_data[mode]=total_impressions&sort_data[direction]=desc`
2. Quedate con las 5 páginas que más anuncios activos y más días llevan vendiendo un producto digital (de cualquier tema).
3. Mirá 5 anuncios de cada una y anotá el formato. Contá: «20 de 23 muestran el PDF», «nadie sale a cámara». Anotá cuántos anuncios con 7+ días y activos tiene cada página.
4. Guardalo en `Formatos creativos/pais.csv`.

## 5. Formatos nuevos
Buscá en la Biblioteca (todos los países, ordenado por impresiones): `claymation`, `stop motion`, `pixel art`, `3D animation`, `AI animation`, `singing ad`, `song`, `explainer`, `whiteboard`, `microdrama`, `talking object`, `podcast`, `green screen`, `carousel`, `before after`, más los que aparezcan en el `Manual.md`. Anotá los anuncios con más días en `Formatos creativos/formatos-nuevos.csv`. Si aparece un formato que no está en la lista de abajo, sumalo con 1 ejemplo real (id de la biblioteca) y costo estimado.

## 6. Conclusión y tanda de 5
En `Formatos creativos/Conclusión.md`, una sola frase arriba:
> **Lanzamos en <país> con <formato del país> · ángulo: <el que más dura en la oferta> · dolores: <los 2 más repetidos>.**

Después los conteos que la sostienen y 5 anuncios, cada uno con: formato · gancho textual en el idioma del país · dolor · patrón que usa (con su número) · id del anuncio que calca, si calca uno.
- 1 o 2 con el formato que más dura en la oferta.
- 3 o 4 con el formato del país.

Publicá además un resumen visual como artifact privado (conteos, portadas que se hayan podido guardar y la conclusión) y dá el link. Línea en `Bitácora.md`. Siguiente paso: `/anunciante-supremo` para producir la tanda.

## Formatos y costo aproximado por anuncio (APIMart)
Referencia, no precio real: antes de pasarle un costo al usuario, confirmalo con `apimart-get-model-price`.

| Formato | Qué es | ≈ USD |
|---|---|---|
| UGC a cámara (persona IA) | persona que habla a cámara con subtítulos | 1,30 |
| VSL con persona IA | video largo de venta, 1 min | 3,50-5 |
| Foto con persona | imagen fija con el producto y titular | 0,02 |
| Musical | canción propia que nombra el producto | 2-2,40 |
| Hojeo del PDF | páginas reales del PDF con voz en off | 0,06 |
| Manos con el PDF | manos que pasan y usan el producto impreso | 0,50 |
| Libros y páginas en movimiento | portadas y páginas animadas con texto grande | 0,10 |
| Imagen collage | portadas, dispositivos y datos en una imagen | 0,02 |
| B-roll + voz en off | tomas cortas que cambian cada 1,5 s | 0,15 |
| Tarjetas de frases | citas o datos en tarjetas con voz | 0,10 |
| Tipográfica | una pregunta grande y la portada | 0 |
| Explainer de datos | fondo negro, un dato por pantalla | 0,01 |
| Animación ilustrada | personajes dibujados que cuentan una historia | 0,80 |
| Plastilina | muñecos de plastilina en stop-motion con voz | 1,10 |
| 3D tipo Pixar | animación 3D que explica algo por dentro | 1,10 |
| Pixel art | estética de videojuego retro | 0,60 |

## Reglas
- Solo lectura de páginas públicas. Nada de cargar datos, comprar ni escribirle a nadie.
- Cada número lleva su fuente (id de la biblioteca o conteo). Lo que no se midió se dice «sin medir».
- Nunca usar la cara de una persona real sin permiso escrito; nada de testimonios inventados.
- Antes de subir, revisar el texto del anuncio contra las políticas de Meta.