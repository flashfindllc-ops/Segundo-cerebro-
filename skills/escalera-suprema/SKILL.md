---
name: "escalera-suprema"
description: "Diseña, valida y monta la escalera de valor de un infoproducto (upsells post-pago con downsells, y order bumps cuando corresponde): qué vender en cada escalón, precios de referencia, pantallas de venta y metas de aceptación, guardado en el producto en Brain Scale. Usar con /escalera-suprema, \"armá los upsells\", \"post-pago\", \"order bump\"."
---

# /escalera-suprema: lo que deja cada comprador

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Manual.md`, `Oferta.md` y `Checkout.md` del producto.

## 1. Arquitectura
- Un checkout nuevo sale **solo con post-pago**. Order bump recién después de verificar que el producto de entrada vende y se entrega bien.
- Árbol: 3 upsells para empezar (el plan de Impultienda permite hasta 3 por tienda). Cada uno con 2 downsells del **mismo producto** (−20 % y −50 %). Acepte o rechace, el comprador pasa al siguiente hasta terminar.

## 2. Qué vender
- **Upsell 1**: el mismo problema, mejor resuelto (más completo, más fácil, más rápido).
- **Upsells 2 y 3**: el problema siguiente que le aparece al aplicar lo que compró.
- Cada upsell con **entregable real** cargado antes de activar.
- Asistente de consultas con IA como upsell caro: solo si el nicho tiene preguntas repetidas, nunca en salud, legal o finanzas, y avisando que es una IA.

## 3. Precios de referencia (F = precio de entrada)
- Upsell 1 ≈ 1,3 a 1,5 × F.
- Upsell 2 ≈ 2 a 3,5 × F (el más caro va segundo).
- Upsell 3 ≈ 0,8 a 1 × F.

## 4. Pantalla de cada upsell (en este orden)
1. Felicitá y tranquilizá. 2. Validá el producto y presentá un "pero". 3. Solución con nombre propio y mecanismo real. 4. Razón verdadera para decidir ahora (sin escasez inventada). 5. Qué incluye y bonos. 6. Ancla de precio, pago único, ahorro en dinero. 7. Garantía igual a la de entrada. 8. Un botón y qué pasa al tocarlo.
Nada de pseudociencia, "prohibido", "filtrado" ni descuentos distintos del que se cobra.

## 5. Metas y ajustes
- Meta: 10 a 15 % de aceptación **por oferta** (vistas y aceptaciones de cada una, no por órdenes).
- Menos de 5 % tras ~100 vistas: bajar precio 20-30 %. Más de 15 %: probar subirlo. Menos de 5 ventas: "muestra chica".
- Ticket promedio = entrada + Σ(precio upsell × aceptación).

## 6. Guardar y montar
`Productos/<producto>/Escalera.md` con el árbol, precios, textos de cada pantalla y métricas por oferta. Línea en `Bitácora.md`. Para montarlo en Impultienda: `/checkout-impultienda` (funnel post-compra y downsells con el conector, con OK del usuario).

## 7. Pantalla de downsell: plantilla de la bóveda
Modelo de pantalla de downsell: `Plantillas/Downsell cajón de papeles.md` (código HTML listo para pegar en el bloque HTML de la página de downsell de Impultienda; ejemplo de Origami Lab). Reglas de uso:
- El precio del downsell va al **50 %** del precio del upsell: tachado = el del upsell, grande = el de ahora. Cubre el downsell de −50 %; el de −20 % se diseña.
- Se cambia: nombre, promesa, los 3 puntos de la lista y la URL del mockup (`REEMPLAZAR-URL-FIJA`). `{first-name}`, `{price}`, `{compare}`, `{savings}` y `{timer}` los completa la plataforma. No tocar `data-pp-accept` ni `data-pp-decline`.
- Siempre rebrandear y acomodar la oferta a nuestro producto, nunca dejar el contenido del ejemplo (R110).
- Decidido por el dueño (2026-11-17): se mantiene el cajón tal cual, siempre 50 % OFF y con «un solo intento», aunque el §4 pida «sin escasez inventada». Vale solo para esta pantalla; no hace falta volver a preguntar.
- Montaje: `/checkout-impultienda` (`impultienda_configurar_downsell`, `impultienda_guardar_html_postcompra`), con OK del usuario.

## 7. Pantalla de downsell: plantilla de la bóveda
Modelo de pantalla de downsell: `Plantillas/Downsell cajón de papeles.md` (código HTML listo para pegar en el bloque HTML de la página de downsell de Impultienda; ejemplo de Origami Lab). Reglas de uso:
- El precio del downsell va al **50 %** del precio del upsell: tachado = el del upsell, grande = el de ahora. Cubre el downsell de −50 %; el de −20 % se diseña.
- Se cambia: nombre, promesa, los 3 puntos de la lista y la URL del mockup (`REEMPLAZAR-URL-FIJA`). `{first-name}`, `{price}`, `{compare}`, `{savings}` y `{timer}` los completa la plataforma. No tocar `data-pp-accept` ni `data-pp-decline`.
- Siempre rebrandear y acomodar la oferta a nuestro producto, nunca dejar el contenido del ejemplo (R110).
- Decidido por el dueño (2026-11-17): se mantiene el cajón tal cual, siempre 50 % OFF y con «un solo intento», aunque el §4 pida «sin escasez inventada». Vale solo para esta pantalla; no hace falta volver a preguntar.
- Montaje: `/checkout-impultienda` (`impultienda_configurar_downsell`, `impultienda_guardar_html_postcompra`), con OK del usuario.

## 7. Pantalla de downsell: plantilla de la bóveda
Modelo de pantalla de downsell: `Plantillas/Downsell cajón de papeles.md` (código HTML listo para pegar en el bloque HTML de la página de downsell de Impultienda; ejemplo de Origami Lab). Reglas de uso:
- El precio del downsell va al **50 %** del precio del upsell: tachado = el del upsell, grande = el de ahora. Cubre el downsell de −50 %; el de −20 % se diseña.
- Se cambia: nombre, promesa, los 3 puntos de la lista y la URL del mockup (`REEMPLAZAR-URL-FIJA`). `{first-name}`, `{price}`, `{compare}`, `{savings}` y `{timer}` los completa la plataforma. No tocar `data-pp-accept` ni `data-pp-decline`.
- Siempre rebrandear y acomodar la oferta a nuestro producto, nunca dejar el contenido del ejemplo (R110).
- Choque abierto: el cajón dice «un solo intento» con premio fijo y el §4 pide «sin escasez inventada»; lo decide el dueño. Mientras tanto, avisarle antes de montarlo.
- Montaje: `/checkout-impultienda` (`impultienda_configurar_downsell`, `impultienda_guardar_html_postcompra`), con OK del usuario.