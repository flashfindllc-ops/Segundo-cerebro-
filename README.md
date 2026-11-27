# Segundo Cerebro 🧠

**Un segundo cerebro open source para encontrar y validar productos digitales con IA (Obsidian + Claude).**

*An open-source second brain to find and validate digital products with AI. English summary below.*

> Estado: proyecto nuevo (iniciado en noviembre de 2026). Se construye en público: issues y PRs bienvenidos.

## El problema

Cuando trabajás con IA para buscar productos digitales (ebooks, mini cursos, plantillas), siempre pasan dos cosas:

1. **La IA se olvida.** Cada chat nuevo arranca de cero: lo que investigaste ayer, la competencia que analizaste, lo que aprendiste en un curso… se pierde.
2. **Se repiten los mismos errores.** Lo que ya aprendiste (qué funciona, qué no) no queda escrito en ningún lado, así que la IA no lo puede respetar.

## La solución

Un sistema de notas en Obsidian conectado a Claude que hace dos cosas:

- **Memoria:** todo lo que cargás queda guardado y ordenado (investigaciones, ofertas de la competencia, notas de cursos, resultados de tus pruebas). La próxima sesión arranca con todo eso.
- **Reglas:** lo que aprendés se convierte en reglas escritas que la IA tiene que respetar. Así, la próxima búsqueda de producto o la próxima auditoría se apoya en todo lo anterior, en lugar de empezar de cero.

Cada regla se marca como:
- **MEDIDO** → sale de tus propios datos (ventas, anuncios, pruebas).
- **AFIRMADO** → lo dijo un curso, un mentor o un "gurú", pero todavía no lo comprobaste.

## Estructura

```
vault/
  00-Bandeja/      → todo lo nuevo entra acá antes de ordenarse
  01-Productos/    → una ficha por producto candidato
  02-Reglas/       → el manual de reglas que la IA respeta
  03-Bitacora/     → registro de pruebas, decisiones y resultados
prompts/
  buscar-producto.md   → instrucción para buscar candidatos
  auditar-producto.md  → instrucción para auditar un candidato
skills/                → 12 skills de Claude que cubren el ciclo completo
```

## Skills: el ciclo completo, de la búsqueda al lanzamiento

Las skills son instrucciones empaquetadas que Claude ejecuta paso a paso. Todas leen y escriben en el segundo cerebro, así que cada una aprovecha lo que dejaron las anteriores.

| Etapa | Skill | Qué hace |
|---|---|---|
| 1. Buscar | `cazar` | Busca productos digitales que ya se venden en la Biblioteca de anuncios de Meta, los cuenta por país y deja una ficha por candidato en la bandeja |
| 1. Buscar | `metaads-downloader` | Descarga los anuncios de un competidor, cada uno con su imagen o video y sus textos |
| 2. Auditar | `auditor-supremo` | Audita cada candidato, verifica que la oferta se sostiene, mide el hueco por país y da veredicto y orden de lanzamiento |
| 2. Auditar | `watch` | Analiza los videos de anuncios escena por escena: gancho, estructura, ángulos y llamada a la acción |
| 3. Modelar | `modelador-supremo` | Modela el producto ganador del competidor y arma una oferta superior: oferta, brandbook, landing e imágenes |
| 3. Modelar | `escalera-suprema` | Diseña la escalera de valor: upsells, downsells y order bumps |
| 4. Producir | `ebook-apimart` | Produce el entregable (PDF o ebook) página por página según lo prometido en la oferta |
| 4. Producir | `checkout-impultienda` | Arma y verifica el checkout de punta a punta: precios por país, embudo, entregable, píxel y upsells |
| 5. Anunciar | `formatos-creativos` | Decide en qué formato hacer los anuncios según la competencia y el país |
| 5. Anunciar | `anunciante-supremo` | Crea anuncios (videos 9:16 e imágenes) modelando los formatos más escalados, con variaciones cada 48 horas |
| Cerebro | `destilar-conocimiento` | Convierte cursos, videos y aprendizajes propios en reglas del manual, marcadas como MEDIDO o AFIRMADO |
| Cerebro | `consultar-cerebro` | Responde dudas usando todo lo que hay en el cerebro, citando de qué nota y regla sale cada cosa |

Para instalarlas: en Claude, subí la carpeta de cada skill (o un .zip de ella) desde la sección de skills de la configuración.

> Nota: algunas skills usan herramientas externas (Impultienda, APIMart, Meta Ads). Necesitás tus propias cuentas para esas partes.

## Cómo usarlo

1. Descargá este repo (botón verde **Code → Download ZIP**).
2. Abrí la carpeta `vault/` como bóveda en [Obsidian](https://obsidian.md).
3. Conectá la bóveda a Claude y usá las instrucciones de la carpeta `prompts/`.

## Hoja de ruta

- [x] Estructura base de la bóveda
- [x] Plantillas de ficha de producto y bitácora
- [x] Manual de reglas con convención MEDIDO / AFIRMADO
- [x] Primeros prompts (buscar y auditar)
- [x] 12 skills de Claude para el ciclo completo (buscar → auditar → modelar → producir → anunciar)
- [ ] Bóveda de ejemplo completa (anonimizada)
- [ ] Más prompts: anuncios, checkout, upsells
- [ ] Documentación completa en inglés

## Contribuir

Ideas, plantillas, reglas y traducciones son bienvenidas. Abrí un *issue* para charlarlo antes de cambios grandes.

---

## English summary

AI assistants forget everything between sessions, and lessons learned never get written down. **Segundo Cerebro** fixes both: an Obsidian vault connected to Claude that (1) **remembers** every piece of research, competitor offer, course note and test result, and (2) turns lessons into **explicit rules the AI must follow**, so the next product search or audit builds on everything before it. Each rule is tagged **MEASURED** (own data) or **CLAIMED** (from a course or guru). It ships with 12 Claude skills covering the full cycle: finding winning products in the Meta Ad Library, auditing them, modeling a better offer, producing the deliverable and checkout, and creating the ads. Spanish-first, free, and built for the Latin American community of solo digital-product creators.

## Licencia

MIT
