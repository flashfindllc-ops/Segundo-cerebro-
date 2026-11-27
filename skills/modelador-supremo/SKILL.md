---
name: "modelador-supremo"
description: "Modela el infoproducto ganador de un competidor y arma una oferta superior de punta a punta, guardando todo en el producto en Brain Scale: autopsia, oferta, brandbook, landing con la misma estructura, imágenes, banner de checkout y PDF de bienvenida. Usar con /modelador-supremo, \"modelemos X\", \"creá la página de X\", \"lancemos X en un país\", o cuando el usuario pega la landing o un anuncio de un competidor."
---

# /modelador-supremo: de una oferta ajena a la tuya, mejorada

Español rioplatense, breve. Antes de cada entrega grande, mostrale al usuario lo que hiciste para que lo pruebe.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Índice.md`, `Manual.md` (R20 a R24) y `Productos/<producto>/Ficha.md`. Todo lo que produzcas va en `Productos/<producto>/`.

## 1. Autopsia del competidor
Abrí su landing real (navegador) y anotá en `Autopsia.md`: orden exacto de secciones y su largo, dónde aparece el primer botón, promesa, dolores, avatar, mecanismo, qué incluye, bonos, garantía, precio, prueba social, upsells, tipo de imágenes. Puntaje de su oferta de 0 a 100.

## 2. Core offer (lo que hacemos nuestro)
En `Oferta.md`: nombre propio, mecanismo, promesa, stack de bonos (cada uno mata una objeción), garantía, precio en la moneda local (elegido directo, número que suene natural; ahorro dicho en dinero, no en %). Objetivo: superar claramente al referente (ej. de 58/100 a 85/100). Incluí un cuadro **oferta anterior (competidor) vs oferta nueva**.

## 3. Brandbook
`Brandbook.md`: nombre de marca, paleta, tipografías (que soporten el alfabeto del idioma), tono de voz, estilo de imágenes.

## 4. Landing
- **Misma estructura que el referente**, sección por sección, mismo ritmo y misma posición del primer botón. Cambiá solo lo nuestro: nombre, mecanismo, precio, bonos, garantía, textos, imágenes.
- Copy con calidad nativa en el idioma del país, con los dolores explícitos arriba y la misma promesa que van a tener los anuncios.
- Entregá la landing como HTML listo para subir, guardada en `Landing/`. Si el producto va con tienda clásica de Impultienda, se carga con el conector de Impultienda (`impultienda_guardar_html` o los editores de landing), siempre con el OK del usuario.
- Antes de cerrar: compará lado a lado con la del referente y contá las secciones.
- No copies trampas: ni cuentas regresivas falsas, ni testimonios ajenos, ni escasez inventada.

## 5. Imágenes y piezas
Listá las imágenes necesarias (hero, mockup del producto, secciones, banner del checkout) con un prompt para cada una en `Imágenes/prompts.md`, en el mismo tipo de toma que las del referente sin reutilizarlas. Con el conector de **APIMart**: avisá el costo aproximado y esperá el OK, mirá el saldo con `apimart-get-balance`, generá con `apimart-create-image-generation` y obtené los links con `apimart-wait-for-task` (vencen en 24-72 h: descargalas y guardalas en `Imágenes/` enseguida). Si no hay saldo o conector, dejá los prompts listos.

## 6. Entregable inicial
Si el usuario quiere validar la oferta antes de producir el producto: armá un **PDF de bienvenida** corto que confirma la compra y avisa que el material llega en 24-48 horas. Solo usalo si el plazo se cumple de verdad.

## 7. Cerrar
Actualizá la ficha (estado `modelando`), el `Índice.md` y una línea en `Bitácora.md`. Siguiente paso sugerido: `/checkout-impultienda` y después `/anunciante-supremo`.