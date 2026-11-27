---
name: "cazar"
description: "Busca productos digitales winner que ya se venden en la Biblioteca de anuncios de Meta, los cuenta por país y por destino, filtra falsos positivos y deja una ficha por candidato en la Bandeja del cerebro Brain Scale. Usar con /cazar, \"cazar\", \"buscar winner\", \"buscar whales\", \"analizar nicho\", \"espiar ads\". También modo semillas: \"cazar semillas\", \"buscar por Google Trends\", \"qué se busca / qué se vende\"."
---

# /cazar: buscar productos que ya se venden

Objetivo: encontrar ofertas de productos digitales (PDF, guías, plantillas, kits, packs) que alguien sostiene con anuncios en Meta. Nadie sostiene anuncios semanas perdiendo plata: solo se trae lo que ya se vende.

Hablá en español rioplatense (vos, tenés). Respuestas breves y sin jerga: en el chat **nunca la palabra «cohorte»**, decí «anuncios con 7 días o más».

## 0. Leer el cerebro primero (obligatorio)
El cerebro es la bóveda de Obsidian **Brain Scale**, en `D:\brain scale vault\Brain Scale`. Si no está conectada a la sesión, pedí acceso a esa carpeta.
- Leé `CLAUDE.md`, `Índice.md`, `Manual.md` (reglas R10 a R19) y las últimas entradas de `Bitácora.md`.
- Revisá `00 Bandeja/` (fichas `Candidato - ...`) y `Productos/` y anotá los nombres, landings y `page_id` que ya están, para **no traer repetidos**. Si un candidato ya tiene ficha, no se crea otra: se actualiza la existente con la medición nueva y su fecha.
- Mirá el `Tablero de celdas.md` para saber qué productos y países ya se probaron.
- Leé también `Fuentes/Cómo se cazaron y se validaron Trusa 3R y Sostegno Pronto.md` y las reglas R105 a R109 del Manual: es el método de referencia de la caza, con dos casos reales (cómo se encontraron, cómo se contaron, cómo se validaron).
- Respetá las reglas de `CLAUDE.md`: fecha absoluta (AAAA-MM-DD) en todo, cada dato marcado `MEDIDO` (con fecha y fuente), `AFIRMADO` o `SIN MEDIR` (nunca 0 por defecto). Cazar solo escribe fichas y Bitácora: no construye productos, páginas ni anuncios.

## 1. Entender el pedido
`/cazar <nicho, público o problema>` y opcionalmente países o idiomas. También puede pegar un link de la Biblioteca o de un anuncio: arrancá por ese competidor.
- Sin nicho (regla del dueño, 2026-11-20): no se caza un producto concreto, se caza por **problema o deseo** (aburrimiento, falta de tiempo, desorden, miedo a una multa…). El negocio vende soluciones, no productos: un juego es la solución al aburrimiento. Hacé un barrido amplio y traé muchas soluciones distintas que ya se venden, sin cerrarte en un rubro.
- Países de origen (afuera): **solo los que el dueño diga**; si no los dijo, preguntalo antes de arrancar. El destino de lanzamiento y de testeo es **Argentina** (decisión del dueño, 2026-11-20): toda oferta que se trae de afuera se revisa también adentro de Argentina (ver §4 bis).
- Si pide «una caza grande»: tomate el tiempo, armá una lista larga y recortá a los 2 o 3 mejores.
- Variante útil: productos **caros** en un mercado que se puedan vender **más baratos** en otro del mismo idioma o región.

## 2. Herramientas
- **Conector oficial de Meta**, herramienta `ads_library_search` (solo lectura: no toca la cuenta, cero riesgo). Si está diferida, cargala con ToolSearch. Necesita al menos una cuenta de anuncios activa.
- **Navegador** (el integrado de la app o Claude in Chrome): para entrar al embudo de cada candidato y para contar cuando una página pasa de 50 anuncios. Sin navegador no se cierra la verificación de embudo: avisá y no des candidatos por válidos.
- Sin conector de Meta: hacé la caza a mano en `https://www.facebook.com/ads/library/` con el navegador («Todos los anuncios», «Activos», país), con los mismos filtros. Más lento, pero funciona. Si la Biblioteca pide iniciar sesión, avisá: la sesión la inicia el usuario, nunca vos.

## 3. Barrido
Llamar a `ads_library_search` con:
- `search_terms`: **una** keyword o frase por llamada (busca en el texto del anuncio). 3 a 5 variantes por idioma. Si da cero, probá otra antes de descartar el mercado.
- `countries`: el país o los países a cazar (la herramienta solo permite incluir, no excluir).
- `ad_active_status`: `ACTIVE` (usar `ALL` solo para ver historial).
- `limit`: hasta 50.
- `advertiser_request`: el pedido del usuario con sus palabras.

De cada anuncio vuelve: texto, página, `page_id`, fecha de creación, moneda y `ad_snapshot_url`.

**Qué buscar (ejes):**
1. **Palabras de la tarea en el idioma local**: «fichas», «plantillas», «kit», «planificador», «manual», «guía» + tema. Nunca «libro» o «PDF» a secas.
2. **Formato**: ebook, guia, template, kit, bundle, workbook, printable, protocolo.
3. **7 keywords base en cada idioma** (combinar 2-3 generales rinde más que el nicho): ES respuesta · diagnóstico · fórmula · método · secreto · análisis · desafío · PT resposta, diagnóstico, fórmula, método, segredo, análise, desafio · EN answer, diagnosis, formula, method, secret, analysis, challenge · IT risposta, diagnosi, formula, metodo, segreto, analisi, sfida · FR réponse, diagnostic, formule, méthode, secret, analyse, défi · DE Antwort, Diagnose, Formel, Methode, Geheimnis, Analyse, Challenge · PL odpowiedź, diagnoza, formuła, metoda, sekret, analiza, wyzwanie. Para Brasil también: renda extra, secar barriga, reconquista, passo a passo.
4. **Profesiones** (lo que más rindió): `"kit para <profesión>"`, `"planilha para <profesión>"`, `"documentos obrigatórios"`, `"<profesión> templates"`, `"<profesión> bundle"`, por país.
5. **Dominio o huella de tienda**: cuando aparece una landing interesante, buscá por su dominio (`<tienda>.impultienda.ar`, `<tienda>.myshopify.com`, `hotmart.com/...`, `pay.kiwify`, `cakto`, `*.lovable.app`). Las huellas de plataforma solas (kiwify, cakto, payhip, gumroad, tiendanube) solo traen lanzamientos del día; los términos específicos con menos de ~100 resultados traen la lista completa con edades.
6. **Precio**: `R$47`, `R$67`, `R$97` (probar con y sin espacio), `27 €`, `37 €`, `47 €`, `$27`, `$37`, `$47`. Por la API sola trae miles de resultados de cualquier rubro: solo sirve combinado con una palabra de nicho que deje menos de ~100 resultados, o en la Biblioteca web con filtro de fecha.
7. **Portales de quejas**: Reclame Aqui / Trustpilot + «Hotmart», «Kiwify», «Cakto», «reembolso»: cada queja nombra un producto que vende de verdad.
8. **Palabras de contexto y de entrega (parámetros combinables, regla del dueño 2026-11-20)**: sumalas al problema o la solución, solas y combinadas entre sí, porque cada combinación trae productos distintos. Entrega: «entrega inmediata», «acceso inmediato», «descarga inmediata», «recibís por mail», «PDF». Momento de compra: «Black Friday», «Cyber Monday», «oferta por tiempo limitado». Fiestas: «regalo», «Navidad», «Año Nuevo». Hacer cada búsqueda en el idioma de cada país de origen. Son parámetros de búsqueda, no filtros que excluyen: si el producto cumple la vara entra sea de temporada o no. En la ficha anotar si la oferta depende de la promo o se sostiene sin ella. En Argentina se puede arrancar antes de la fecha del evento.

Mirá lo que lleva más tiempo corriendo, no solo lo de hoy.

## 4. Contar bien (la vara)
Para cada página prometedora, volvé a llamar a `ads_library_search` con `page_ids: ["<id>"]` **y** `countries: ["<ISO-2>"]`.

> ⛔ `page_ids` sin `countries` es un error: devuelve el total global de la página (puede ser 3-4 veces el del país) y no coincide con el link filtrado que entregás. Caso real (Colombia, 2026-08-28): *Hijos con Carácter* dio 42 sin filtro y 13 con `countries:["CO"]`. **El conteo y el link se hacen sobre el mismo país, siempre.**

Anotá siempre el `page_id` y el país (confirmalo con la moneda: BRL→BR, GBP→GB, USD→US, EUR→el país de la búsqueda).

**Partí los anuncios activos con la fecha de creación:**
- Menos de 7 días: no prueban nada, son la tanda de la semana.
- **7 días o más y todavía activos**: los que sobrevivieron. Esto es lo que se cuenta.

> ⛔ El error que esto evita (Colombia, 2026-08-28): leer la vara como «¿hay al menos un anuncio viejo?» en vez de «¿cuántos anuncios llevan 7+ días?». Megapack de Lectoescritura: 64 activos, ≥40 con 7+ días → ganador. Hijos con Carácter: 13 activos, 7 → tester. Paquete de Diseños: ~104 activos, 0 con más de 72 h → fábrica de anuncios que se queman. **100 activos y 0 viejos no es un ganador.**

**La vara (regla del cerebro):**
- **Mínimo (R11): 15 o más anuncios de la MISMA oferta con 7 días o más**, en el país del link, y que no sea marca personal. Con 14 o menos no se trae ni como candidato: es un lanzamiento, no un ganador. Si viene creciendo se anota «a vigilar» con el número y se vuelve a medir en unos días (R61).
- **Contados por página de destino** (landing), no por título ni por página de Facebook. Si la página vende varias ofertas, separá por landing. Un mismo anunciante bueno le pone un título distinto a cada anuncio y apunta siempre al mismo checkout; y una página grande casi siempre es un catálogo, no una oferta corriendo fuerte (caso real: Rumania dio 42 anuncios con el método de Italia y eran 18; los otros 24 eran de tres ofertas distintas).
- Reportá siempre el par `con 7+ días / total activos`, marcado **exacto** o **piso** (con «≥»).

**Cuando la página pasa de 50 activos** (la API trae los 50 más nuevos y el número es un piso): abrí en el navegador
```
https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=XX&is_targeted_country=false&media_type=all&search_type=page&view_all_page_id=<PAGE_ID>&start_date[max]=<AAAA-MM-DD de hoy menos 7 días>
```
esperá 5 s y leé «~X resultados» (`document.body.innerText.match(/~?\s?\d[\d.,]*\s+resultados?/)`). Ese X es el total de la página con 7+ días; si vende varias ofertas, es un techo.

## 4 bis. Revisión doble y exhaustiva: afuera y adentro de Argentina (regla del dueño, 2026-11-20)
Nunca se entrega un resultado armado con «revisé 2 o 3». La búsqueda es completa en las dos puntas, con todas las herramientas disponibles (conector de Meta, navegador, Google Trends, marketplaces).
- **Afuera (de dónde sale la oferta):** la vara y los filtros de este documento, en cada país que el dueño pidió, con varias palabras y variantes por idioma, por profesión, por dominio y con los parámetros del eje 8, hasta agotar lo que aparece. No parar en la primera página de resultados.
- **Adentro de Argentina (adónde se trae):** para cada candidato que pasa la vara, buscar en la Biblioteca con `countries:["AR"]` y en español rioplatense y neutro: cuántos anunciantes distintos hay con la misma solución, cuántos anuncios con 7+ días por página de destino, a qué precio, y si ya hay clones de la misma oferta. Buscar por varias palabras (nombre de la solución, el problema que resuelve, sinónimos, el formato) y por dominio o huella de la tienda, y mirar marketplaces locales (Mercado Libre, Hotmart, Gumroad, Etsy) y Google Trends con `geo=AR`. Concluir si hay hueco, si está saturado, y si la oferta se puede modelar y mejorar para Argentina (precio en pesos, ticket, forma de pago).
- **«Sin competencia» no se afirma con una búsqueda.** Caso real: se dio un país por libre y después estaba saturado. Para decir que no hay competidores tienen que haber corrido varias búsquedas distintas sin resultado (nombre, problema, sinónimos, dominio, precio, moneda). Si no se pudo cubrir todo, va `SIN MEDIR` con el motivo, nunca «no hay».
- **Mostrar el trabajo:** en cada ficha y en la respuesta, anotá cuántas búsquedas se hicieron en cada punta y con qué términos, para que el dueño pueda ver que fue completo.

## 5. Filtros anti falso positivo (eliminatorios)
Volumen y antigüedad no alcanzan. Antes de que un candidato entre a la lista tiene que pasar los tres:

**A. No es marca personal.** Un gurú con nombre, cara y audiencia usa el producto barato como carnada para su mentoría o high-ticket: su volumen valida la marca, no el producto solo, y nosotros no tenemos esa marca. Señales: nombre de persona como página, la misma cara o voz en todos los anuncios, «como te enseñé», webinar o evento en vivo, «mi método», mentoría visible en el embudo. Lo que sí queremos: **páginas fantasma** (nombre genérico o de producto) que viven o mueren por la venta del producto de entrada.

**B. El embudo vende de verdad (entrar con el navegador, 1-2 min por candidato).** Abrí el `ad_snapshot_url`, seguí el link de destino hasta la landing y avanzá hasta el checkout. Clasificá: VSL · texto largo (TSL/advertorial que empuja a una oferta) · quiz → oferta · directo a checkout con precio.
- ✅ Pasa: la página está armada para vender un producto digital. En una VSL el botón puede aparecer recién al minuto 10-15: **no se descarta por «no veo botón»** si hay video con promesa y oferta insinuada (anotá «VSL con botón diferido»).
- ⛔ Falso positivo: artículo que no empuja a ninguna oferta, link roto, redirección a una home genérica, o solo junta seguidores o contactos.
- Si no se pudo verificar (link caído, pide login, bloqueo por país): decilo y no lo des por válido.

**C. El producto de entrada se sostiene solo.** Si es claramente la puerta a una escalera cara (upsells agresivos a mentoría o coaching), no está validado como producto rentable por sí mismo.

**Descartá siempre además:** suscripciones o apps, webinars, cierre por WhatsApp/DM/comentarios, redes de páginas (muchas páginas con 2-3 anuncios cada una), catálogos donde ninguna oferta suelta llega a 15, ofertas viejas con pocos anuncios activos, ticket de 2-3 USD, modas sin tarea repetida, nichos «emprender / ganar plata», producto físico que no se pueda pasar a PDF.

> Regla de oro: **modelamos productos, no marcas.** Un ganador válido es una oferta que un desconocido sin audiencia podría relanzar y que se banca sola.

## 6. Señales de fuerza
Todo contado sobre los anuncios con 7+ días, en el país cazado.
- **Convierte**: 8 o más.
- **Escalando**: ~30.
- **Dominante**: 50-100 o más sobre la misma oferta, y/o los mismos anuncios corriendo 45-90+ días. La señal más fuerte es el **escalonamiento**: tandas sucesivas que siguen vivas a 10, 20, 40, 60 días. Ante uno así, enumerá todo su arsenal, landings, precios y ángulos.
- **Duplicación**: el mismo anuncio repetido 10-20 veces = ese ganó el test interno. Guardá esos `ad_snapshot_url` aparte: son los ángulos a modelar primero.
- Todos los anuncios a la MISMA landing (si apuntan a varias, todavía está probando).
- Misma oferta en 5-10 páginas distintas = se esconde de los que copian → vende.

**Las tres señales del cerebro (R17; si no se cumplen las tres, no se lanza):**
1. **Ya se está vendiendo**: cuántos anuncios con 7+ días y desde cuándo.
2. **Hay un hueco por país o idioma.** Para el destino Argentina (R64 adaptada, regla del dueño 2026-11-20): se caza en mercados grandes de afuera y se lanza en Argentina cuando esa oferta, en español rioplatense, todavía no existe ahí o existe sin ningún competidor instalado. El idioma ya no filtra: se mide que nadie le esté vendiendo ya esa oferta al público argentino, incluidos los anuncios en español de otros países (México, España) que le hablan a Argentina. La tira abajo un operador local con 8+ días corriendo o un competidor que ya tenga su versión en español dirigida a Argentina. Los nichos de profesionales ya están tomados en Argentina (R74, MEDIDO 2026-11-16). Para otros destinos: repetí la búsqueda traducida en otros países (BR, US, GB, IT, FR, DE, PT, PL, RO…). La señal más fuerte (R105): demanda probada en un país vecino + cero competencia en el idioma de destino buscando el producto directo (no la marca del competidor) + el mismo operador ya pagando anuncios en ese país sin haberlo traducido (ej. 18 anuncios en inglés en Rumania durante 15 días y 0 competidores en rumano). Medí también el mercado vecino (otros anunciantes con la misma clase de oferta al mismo público) y el tamaño del público (R106). Sin competencia no es lo mismo que con demanda (R15): anotalo como hipótesis (`SIN MEDIR`) hasta tener demanda. Si en el destino ya aparecen copias con pocos días, la ventana se está cerrando.
3. **La oferta se puede mejorar**: puntuá la del referente de 0 a 100 y decí qué le falta.

**Veredicto de competencia** (cuántos anunciantes distintos atacan la misma promesa): ENTRAR (2-6, ninguno domina) · SUBNICHO (7 o más muy parecidos: proponé 3 subnichos concretos) · DESCARTAR (0-1, o anuncios que mueren a los pocos días) · DOMINANTE (uno solo con señales fuertes: no competirle en su país, modelar y lanzar en otro con hueco).

**Lo que ya se vio que funciona** (`AFIRMADO`, de quien armó esta skill): kits o packs para una profesión concreta (psicólogo infantil, farmacéutico, profe de inglés, docente), PDF imprimible organizado por necesidad práctica; villano = tiempo de preparación o miedo a la multa; bibliotecas grandes a precio chico (+400 dinámicas, +5.200 patrones); fe y hogar; recetas caseras para perros; página fantasma con checkout directo y un anuncio duplicado 18-29 veces; producto atado a una obligación o norma local = foso, el comprador no puede dejar de necesitarlo (R107). Dato negativo: arte imprimible de pared (99 visitas, 3 pedidos).

**Checklist antes de guardar:** dolor urgente · promesa clara en 5 segundos · miedo o vergüenza detrás · público grande · mucho resultado con poco esfuerzo · lanzable en otro idioma · no es marca personal.

## 7. Guardar en el cerebro
**Una nota por candidato** que pase la vara (o quede «a vigilar» con número) en:
`00 Bandeja/Candidato - <nombre del producto> (<página>) - AAAA-MM-DD.md`
usando la plantilla `Plantillas/Ficha de producto.md`, estado `candidato`. Cómo llenar los campos:
- **Nombre y enlace del referente**: nombre de la página + link de la Biblioteca **filtrado por el país del conteo** (uno por país relevante, y uno por cada página si la oferta corre en varias):
  `https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=<PAIS>&view_all_page_id=<PAGE_ID>&search_type=page&media_type=all`
- **Landing**: la URL real y el tipo de embudo verificado (VSL / texto largo / quiz / directo).
- **Anuncios con 7+ días**: `MEDIDO AAAA-MM-DD (Biblioteca, <país>)`: `con 7+ / total activos`, exacto o piso, por landing, y el escalonamiento (ej. «≥40 / 64, vivos a 10·16·29·54·65 días»).
- **Marca personal**: sí/no y la prueba.
- **Formato de anuncios**: cómo arrancan y los `ad_snapshot_url` más duplicados.
- **País de origen y dónde más corre**: lo medido en otros países, con fecha. Si el mismo operador ya corre anuncios en el país de destino sin traducir el producto, anotalo: es la señal más fuerte (R105).
- Lo que no se midió va `SIN MEDIR`, nunca vacío ni 0.
- **Las tres señales**: tildá las que se cumplen con su dato, y el puntaje 0-100 de la oferta.
- **Veredicto**: dónde gana, dónde pierde, decisión «pendiente de /auditor-supremo» y motivo.

Si el candidato ya tenía ficha, actualizala (nueva fila o línea con la fecha) en vez de duplicarla.

Después, **una línea en `Bitácora.md`** debajo de `---`:
`AAAA-MM-DD · caza · /cazar <nicho>: N candidatos (<nombres>), M descartados (<motivo corto>).`
Si un dato medido choca con una regla del `Manual`, anotá el choque en la misma Bitácora.

## 8. Responder
Tabla del más fuerte al más débil, sin tope fijo: todos los que pasan la vara y la revisión doble (mejor pocos reales que muchos falsos):
| Candidato | Anuncios con 7+ días / activos (país de origen, por destino) | Precio | Embudo | Argentina (anunciantes, hueco o saturado) | Señales 1·2·3 | Link Biblioteca | Por qué |
Después: descartados con motivo, «a vigilar» con número, el veredicto de competencia y cuál auditar primero (`/auditor-supremo`). Mejor 1-2 ganadores reales que 5 falsos.

## Rutina diaria «3 nuevos» (si se programa como tarea)
1. Leer `00 Bandeja/`, `Productos/` y la Bitácora para no repetir `page_id`.
2. Rotar el foco: lun Brasil por precio · mar US/GB/AU keywords base · mié LATAM huellas impultienda/myshopify · jue IT/FR/DE keywords base y precios en € · vie PL/RO/PT/NL · sáb portales de quejas y dominios · dom volver a medir los «a vigilar».
3. 20-30 búsquedas, contar con `page_ids` + `countries`, verificar embudo, quedarse con las 3 mejores que pasen 15 con 7+ días (o las 3 más cercanas, con número).
4. Guardar las fichas y la línea de Bitácora como en el paso 7.

---

# Modo «semillas»: demanda fuera de la Biblioteca

Se dispara con «cazar semillas», «buscar por Google Trends», «cazar en Amazon/Etsy/TikTok». **Una semilla NO es un ganador**: no prueba que la oferta venda con Meta. Sale como lista corta y **pasa a `/auditor-supremo`**, que la mide en la Biblioteca con la vara de arriba.

**Uso recomendado:** al revés. El producto aparece primero en la Biblioteca y después se **confirma la demanda** en estas fuentes. Sirven para confirmar o descartar, no para encontrar ganadores a ciegas.

## Fuentes (probadas 2026-10-30 por quien armó la skill)
| Fuente | Estado | Cómo usarla |
|---|---|---|
| **Google Trends «Explore»** | ✅ da números | `https://trends.google.com/trends/explore?date=today%2012-m&geo=US&q=<t1>,<t2>,<t3>&hl=en` (hasta 5 términos), esperar ~8 s y leer `document.body.innerText`: serie semanal 0-100, «Related queries» (Rising/Top) y regiones. Cambiar `geo=` por BR, IT, DE, FR, GB, RO… |
| Google Trends «Trending now» | ⚠️ inútil | Es noticias y famosos. No usar. |
| **Amazon** (`amazon.com/s?k=<tema>`, Best Sellers) | ✅ por navegador | Muchos libros distintos con títulos casi iguales = hay demanda y está saturado. Precios salen en la moneda del IP. |
| **Gumroad Discover** | ✅ por navegador | `gumroad.com/discover?query=<tema>&sort=most_reviewed`, esperar ~7 s, leer `document.querySelectorAll('article')`: nombre, autor, reseñas, precio. |
| **Hotmart marketplace** | ✅ sin login | `hotmart.com/pt-br/marketplace/produtos?sort=hot`. No usar `get_page_text` (es enorme): leer con JavaScript y recortar. Señal brasileña. |
| **Pinterest Trends** | ✅ solo con la sesión del usuario en su Chrome | `https://trends.pinterest.com/detail/?country=US&terms=<término>&dateRange=365D`. Tarda 30-60 s; leer con `get_page_text`. «No disponible para esta región» NO prueba poco volumen. Nunca iniciar sesión por el usuario. |
| Etsy / Reddit | ❌ bloquean | Solo a mano con navegador. |
| TikTok | ⚠️ aporta poco | Creative Center y Commercial Content Library no sirven para validar productos; solo para mirar un anunciante conocido. |

## Ficha de semilla
Por cada semilla, fuente y fecha de cada dato:
1. **Búsqueda** (Trends, 12 meses, país): nivel, tendencia, estacionalidad. Comparar SIEMPRE contra un término grande de referencia (ej. `large print word search`), porque Trends es relativo. Las «Rising» son ángulos.
2. **Mercado** (Amazon / Gumroad / Hotmart): cuántos productos del tema, precio típico, alguno con muchas reseñas.
3. **Publicidad** (Biblioteca): la cierra `/auditor-supremo`.
Pasa a auditoría solo con búsqueda sostenida o creciente **y** mercado visible.

## Guardar semillas
Una nota `00 Bandeja/Semillas - AAAA-MM-DD.md` con la tabla: semilla · país medido · Trends (nivel/tendencia vs referencia) · mercado · precio típico · ángulos Rising · siguiente paso («pasar a /auditor-supremo»). Todo `MEDIDO` con fecha o `SIN MEDIR`. Una línea en `Bitácora.md`: `AAAA-MM-DD · semillas · <tema>: N semillas, M pasan a auditoría.`

Ideas sin probar (`AFIRMADO`): en YouTube ordenar videos por visitas ÷ suscriptores del canal; en Etsy filtrar `is_best_seller=true` y buscar listados de menos de 6 meses que ya venden; DataForSEO (pago) para volumen de búsqueda por país.

## Honestidad
No inventes números. Lo que no se midió es `SIN MEDIR`. Si contaste sobre 50 resultados, es un piso. El ganador valida la OFERTA; no salva una prueba mal armada después. Nunca afirmes que un mercado está libre o que no hay competencia sin haberlo buscado de varias formas y haber dejado anotado cuántas y cuáles (§4 bis).