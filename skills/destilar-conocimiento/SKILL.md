---
name: "destilar-conocimiento"
description: "Convierte cursos, mentorías, videos, documentos, transcripciones y aprendizajes propios en conocimiento ordenado dentro del cerebro Brain Scale (reglas al Manual, notas de fuentes, choques con lo medido), marcando todo como AFIRMADO o MEDIDO. Usar con /destilar-conocimiento, \"guardá esto en el cerebro\", \"destilá este curso\", \"procesá la bandeja\"."
---

# /destilar-conocimiento: que el cerebro aprenda

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Índice.md` y `Manual.md` completos antes de escribir, para no duplicar reglas.

## 1. Entrada
Un documento, un PDF, una transcripción, un link (si es un video de YouTube, leé su transcripción con el navegador integrado), notas del usuario, o "procesá la bandeja" (todo lo que haya en `00 Bandeja/`).

## 2. Destilar
- **Fuente**: creá `Fuentes/<título>.md` con autor/origen, fecha, link y un resumen breve en palabras propias (sin copiar textos largos). Si es un video, anotá el minuto de cada idea.
- **Reglas**: cada regla accionable nueva va al `Manual.md` como una línea `Rxx · AFIRMADO · <regla> (fuente: [[<título>]], min/pág)`. Si ya existe, no la dupliques: sumá la fuente. Si contradice una regla existente, anotá el choque en ambas y en `Bitácora.md`; lo MEDIDO gana sobre lo AFIRMADO.
- **Procesos y plantillas**: si la fuente describe un paso a paso, actualizá `Proceso.md` o la skill correspondiente en `Skills/`.
- **Bandeja**: cada nota se mueve a donde corresponde (Productos, Fuentes, Manual) o se descarta con motivo en la Bitácora.

## 3. Higiene
Fechas absolutas. Nunca borrar reglas viejas: marcar `SUPERADA (AAAA-MM-DD)`. Datos de otros sin medir son hipótesis. Si el usuario pidió no guardar algo todavía, no se guarda.

## 4. Cerrar
Actualizá `Índice.md` si cambió algo importante y una línea en `Bitácora.md` con qué se destiló y cuántas reglas entraron.