---
name: "ebook-apimart"
description: "Produce el entregable de un infoproducto (PDF o ebook) página por página según lo prometido en la oferta y la landing, lo verifica contra el anuncio y lo deja listo para cargar en Impultienda, guardándolo en el producto en Brain Scale. Usar con /ebook-apimart, \"hacé el ebook\", \"armá el PDF del producto\"."
---

# /ebook-apimart: el producto que se entrega

Español rioplatense, breve. Regla de oro: **lo anunciado tiene que ser lo entregado**.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Manual.md` (R22, R23) y `Productos/<producto>/Oferta.md`, la landing y los anuncios: todo lo que se prometió.

## 1. Cuándo se hace
Lo ideal es validar la oferta primero (que venda) y producir después, siempre dentro del plazo prometido en el PDF de bienvenida. Si el usuario lo pide antes, se hace antes.

## 2. Plan
`Productos/<producto>/Entregable/Índice del producto.md`: capítulos o secciones organizadas por situación, cada bono, cantidad de páginas, qué lleva ilustración, unidades y ejemplos del país, idioma con calidad nativa.

## 3. Producir
- Escribí el contenido completo sección por sección (contenido real y útil, verificado contra fuentes cuando hay datos técnicos, de salud, legales o financieros).
- Ilustraciones con **APIMart**: avisá cuántas y el costo aproximado y esperá el OK; saldo con `apimart-get-balance`, generá con `apimart-create-image-generation` y `apimart-wait-for-task` (descargalas enseguida, los links vencen). Sin saldo o conector, dejá los prompts listos.
- Si el producto lleva audio (ej. una guía narrada como bono), generalo con **ElevenLabs** (`elevenlabs-text-to-speech`, voz nativa del país).
- Maquetá en PDF con la tipografía del brandbook (que soporte el alfabeto del idioma) y campos para completar cuando algo tiene que ser "a medida". Entrega 100 % automática.
- Alternativa: en tiendas clásicas de Impultienda, el conector puede generar el ebook con IA (`impultienda_generar_ebook`). Si se usa, igual se revisa contra lo prometido (paso 4).

## 4. Verificar
Abrí el PDF y revisá una muestra de páginas al azar contra lo que muestran anuncio y landing (si se prometen fichas ilustradas, todas tienen que estarlo). Ortografía en el texto final. Si no se puede cumplir algo, se baja la promesa en landing y anuncios, no la calidad.

## 5. Guardar y cargar
PDF final en `Productos/<producto>/Entregable/`. Línea en `Bitácora.md`. Con el OK del usuario, cargalo en Impultienda con `impultienda_cargar_entregable` (o pasá a `/checkout-impultienda`).