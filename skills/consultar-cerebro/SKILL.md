---
name: "consultar-cerebro"
description: "Responde dudas y ayuda a decidir usando todo lo que hay en el cerebro Brain Scale (Índice, Manual, Bitácora, fichas, tablero, fuentes), citando de qué nota y regla sale cada cosa y separando lo medido de lo afirmado. Usar con /consultar-cerebro, \"qué nos falta\", \"qué dice el cerebro de X\", \"qué hago con este producto\"."
---

# /consultar-cerebro: decidir con lo que ya sabemos

Español rioplatense. Breve, directo, sin tanta explicación.

## 1. Leer
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale` (pedí acceso si no está conectada). Siempre: `CLAUDE.md`, `Índice.md`, `Manual.md`, últimas entradas de `Bitácora.md`. Según la pregunta: la ficha y archivos del producto, `Tablero de celdas.md`, `Fuentes/`.

## 2. Responder
- Respuesta primero, en pocas líneas.
- Cada afirmación con su origen: `[[Nota]]` y número de regla o fecha de la bitácora, y si es **MEDIDO** o **AFIRMADO**. Si una fuente cita un minuto de video, incluilo.
- Si el cerebro no tiene el dato: decilo ("SIN MEDIR en el cerebro") y proponé cómo medirlo. No completes con suposiciones presentadas como hechos.
- Si dos reglas chocan, mostrá las dos y cuál gana (lo medido).

## 3. "¿Qué nos falta?"
Leé la ficha del producto y devolvé la lista de pendientes en orden: caza → auditoría → oferta y landing → checkout verificado → anuncios → OK del dueño → prender → medir → upsells. Marcá qué está hecho y qué falta, con la skill que corresponde a cada paso.

## 4. Registrar
Si la conversación produce una decisión, anotala en `Bitácora.md`. Si produce una regla nueva, sugerí sumarla al Manual (o usá `/destilar-conocimiento`).