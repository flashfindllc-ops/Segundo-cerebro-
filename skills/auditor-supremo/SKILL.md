---
name: "auditor-supremo"
description: "Audita candidatos de la Bandeja del cerebro Brain Scale (o un competidor que pase el usuario) anunciante por anunciante, verifica que la oferta se sostiene, mide el hueco por país, completa la ficha y da el veredicto y el orden de lanzamiento. Usar con /auditor-supremo, \"auditá\", \"cuál tiro primero\", \"en qué países lo lanzo\"."
---

# /auditor-supremo: validar antes de modelar

Español rioplatense. Breve, sin tanta explicación.

## 0. Leer el cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale` (pedí acceso si no está conectada). Leé `CLAUDE.md`, `Índice.md`, `Manual.md` y las fichas de `00 Bandeja/` que se van a auditar.

## 1. Verificar anunciante por anunciante
Para cada candidato, en la Biblioteca de anuncios de Meta:
- Recontá los anuncios **por página de destino** con fecha de hoy. Si el número cayó mucho desde la caza, anotalo.
- Confirmá antigüedad: ¿hay anuncios con semanas corriendo? ¿Renueva creativos (anuncios parecidos con pequeños cambios)? Eso es señal de escala.
- Confirmá que no es marca personal, suscripción ni red de páginas.
- Entrá como comprador hasta el checkout: producto, promesa, precio, qué incluye, upsells después de pagar.
- Encontrá el **país de origen** del referente (donde más anuncios tiene): ese país se descarta para lanzar, ahí está el dueño original.

## 2. Hueco por país (dos fases)
- **Barrido**: para cada país de la lista de países validados del usuario (si está en el cerebro) o los que pida, uno por uno: competidores locales del mismo producto (cuántos, quiénes), anuncios con 7+ días, demanda HAY / NO HAY. Lo que no se pudo medir va `SIN MEDIR` con motivo, nunca 0. Nunca proponer países de memoria o "por cercanía".
- **Profundo**: en los que dieron bien, confirmá que de verdad no hay competencia y que hay demanda.
- Resultado: países priorizados del 1 al N (más demanda, menos competencia) y en cuáles NO, con motivo.

## 3. Puntaje y veredicto
Puntuá la oferta del referente de 0 a 100 (promesa, claridad, bonos, garantía, landing, upsells) y estimá a cuánto puede llegar la nuestra.
Veredicto por candidato: **modelar / guardar (volver a medir el AAAA-MM-DD) / descartar**, con dónde gana y dónde pierde. Evaluación multivariable: nunca rechazar con "no cumple X" si X es el molde de otro producto.

## 4. Guardar
Completá la ficha (plantilla `Plantillas/Ficha de producto.md`). Si el veredicto es modelar: creá `Productos/<nombre>/Ficha.md` y mové ahí la ficha; actualizá la tabla de productos del `Índice.md`. Línea en `Bitácora.md`.

## 5. Responder
Breve: en orden de prioridad, cuál modelarías primero con `/modelador-supremo`, por qué (una línea) y en qué países primero (lista priorizada).