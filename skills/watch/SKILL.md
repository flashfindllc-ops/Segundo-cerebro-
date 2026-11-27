---
name: "watch"
description: "Analiza los videos de anuncios (del competidor o propios) escena por escena: transcripción con marcas de tiempo, gancho de los primeros 3 segundos, estructura, ángulos, formato y llamada a la acción, y guarda el análisis en el producto en Brain Scale. Usar con /watch, \"mirá estos videos\", \"analizá los anuncios de X\"."
---

# /watch: mirar y desarmar anuncios

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md` e `Índice.md`. Los videos suelen estar en `Productos/<producto>/Competencia/Anuncios/` (de `/metaads-downloader`) o los pasa el usuario.

## 1. Ver el video
- Si hay archivo: sacá fotogramas cada 1 segundo los primeros 5 segundos y después cada 2-3 segundos (ffmpeg si está disponible) y miralos. Transcribí el audio con **ElevenLabs** (`elevenlabs-speech-to-text`, con `file_url` o el archivo si pesa menos de 1 MB; gasta créditos, avisá antes si son muchos videos). Alternativa: Whisper de **APIMart** (`apimart-api-request` a `v1/audio/transcriptions`). Si no se puede, usá los subtítulos en pantalla y el texto del anuncio, y aclaralo.
- Si es un link de YouTube: abrilo en el navegador integrado y leé la transcripción ("Mostrar transcripción").
- Si es otro link: miralo con el navegador y describí lo que ves.

## 2. Analizar cada video
- **Gancho (0-3 s)**: qué se ve, qué se dice, a quién nombra.
- **Estructura** escena por escena con marcas de tiempo: problema, agitación, solución, prueba, oferta, cierre.
- **Ángulo**: la situación que le muestra a la persona (no la forma del video).
- **Formato**: voz en off + b-roll, persona a cámara (UGC), animación, placa con texto; duración; subtítulos; ritmo de cortes.
- **Se muestra el producto** en 5 segundos? ¿Precio tachado? ¿"Lo que ve el cliente"?
- **Llamada a la acción.**

## 3. Guardar
`Productos/<producto>/Competencia/Análisis de videos.md`: una sección por video y, al final, **patrones**: formatos y ángulos que más usa el competidor, los 3 ganchos más fuertes y la recomendación de qué modelar con `/anunciante-supremo` (mismo formato que le funciona al referente). Línea en `Bitácora.md`.