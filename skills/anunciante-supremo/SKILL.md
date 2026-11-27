---
name: "anunciante-supremo"
description: "Crea anuncios para vender infoproductos (videos verticales 9:16 e imágenes) modelando los formatos y ángulos más escalados del competidor: guion, voz, b-roll, subtítulos y textos en el idioma del país, más variaciones cada 48 horas. Guarda todo en el producto en Brain Scale. Usar con /anunciante-supremo, \"hacé los anuncios\", \"variaciones del ganador\"."
---

# /anunciante-supremo: anuncios que calcan lo que funciona

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale`. Leé `CLAUDE.md`, `Manual.md` (R45), `Oferta.md` del producto y, si existen, `Competencia/Resumen de anuncios.md`, `Competencia/Análisis de videos.md` y `Formatos creativos/Conclusión.md` (de `/metaads-downloader`, `/watch` y `/formatos-creativos`). Si existe la Conclusión, la tanda de 5 que propone es el lote inicial: producí esos anuncios en ese formato. Si no existen, corré o pedí esos pasos primero: primero se mira a la competencia.

## 1. Qué hacer
- **Calcar el formato del referente**: si él hace videos, videos; si hace imágenes, imágenes. Mismo formato, estructura y tipo de gancho, con nuestro mensaje, traducido y adaptado (no traducción literal).
- Sumar **ángulos propios** para testear.
- Lote inicial típico: 4 a 5 anuncios por producto y país (uno por conjunto en la prueba).

## 2. Plantillas de video (9:16)
1. B-roll + voz en off.
2. UGC: persona a cámara (A-roll) cosida con b-roll.
3. Claymation (animación tipo plastilina) + voz en off.
4. Estilo de video corto narrado tipo "curiosidad" con animación 3D simple.
Para cada video: guion con tiempos, gancho de 3 s que nombra a la persona o el momento del dolor, el producto visible en los primeros 5 s, precio tachado si es entrada barata, cierre con llamada a la acción. Subtítulos sincronizados.

## 3. Producción
Antes de gastar, avisale al usuario qué vas a generar y cuánto cuesta más o menos, y esperá su OK. Cada generación gasta saldo.
- **Voz (ElevenLabs)**: buscá una voz nativa del país con `elevenlabs-search-voices` / `elevenlabs-search-shared-voices` (filtrá por idioma y acento) o `elevenlabs-list-voices`; elegí modelo con `elevenlabs-list-models` (para no inglés, `eleven_multilingual_v2` con su `language_code`). Generá con `elevenlabs-text-to-speech` (o `elevenlabs-text-to-dialogue` si hay dos voces). Mirá el saldo con `elevenlabs-get-subscription`. Si el plan es gratis, avisá que puede no permitir uso comercial. Verificá que diga bien las cifras transcribiendo el audio con `elevenlabs-speech-to-text` y comparándolo con el guion.
- **Efectos de sonido**: `elevenlabs-text-to-sound-effects` (0,5-5 s).
- **Imágenes y clips (APIMart)**: mirá el saldo con `apimart-get-balance`; imágenes con `apimart-create-image-generation` y videos con `apimart-create-video-generation`, después `apimart-wait-for-task` para obtener los links (vencen en 24-72 h: descargalos y guardalos enseguida). Para partir de una imagen de referencia, subila antes con `apimart-upload-image`. Si no hay saldo o no hay conector, dejá guion, prompts de cada escena y textos listos para producir.
- **Armado del video**: uní voz, clips, subtítulos y música con ffmpeg si está disponible; si no, entregá las piezas separadas con las indicaciones de edición.
- Textos del anuncio: texto principal, título, descripción, llamada a la acción, en el idioma del país.
- Si se usan voces o personas generadas con IA, revisá las reglas de transparencia del mercado.
- Con el OK del usuario, las piezas finales se pueden subir a Meta con el conector oficial (`ads_creative_upload_media`) para que `/admin-supremo` las use.

## 4. Variaciones (cada 48 h, solo de lo que ya vendió)
- Clase A: mismo video, gancho distinto (primeros 3 s).
- Clase B: mismo mensaje, otro formato (video ↔ imagen).
- Clase C: video entero distinto, mismo ángulo.
Decidí con los números: gancho bajo → A; retención baja → C; ambos bien pero se apaga → B. Seis variaciones por ganador (CBO 1-6-1). Nunca variar algo que no vendió.

## 5. Guardar
`Productos/<producto>/Anuncios/` con una carpeta por anuncio (guion, textos, archivos o prompts). Línea en `Bitácora.md`. El usuario da el OK de los creativos antes de prender.