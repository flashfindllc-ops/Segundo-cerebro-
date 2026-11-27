---
name: "checkout-impultienda"
description: "Arma y verifica de punta a punta el checkout de un infoproducto en Impultienda usando el conector de Impultienda (tienda, moneda y precios por país, productos, embudo, diseño de checkout, entregable, píxel y upsells post-compra), con la checklist de infraestructura del cerebro Brain Scale. Usar con /checkout-impultienda, \"armá el checkout\", \"cargá en Impultienda\"."
---

# /checkout-impultienda: cobro listo y verificado

Español rioplatense, breve.

## 0. Cerebro
Bóveda **Brain Scale** en `D:\brain scale vault\Brain Scale` (pedí acceso si no está conectada). Leé `CLAUDE.md`, `Manual.md` (R30, R31) y `Productos/<producto>/Oferta.md` (nombre, precio, bonos, garantía, moneda, países), `Brandbook.md` y, si existe, `Escalera.md`.

## 1. Herramienta: conector de Impultienda
Usá las tools `impultienda_*` del conector. Reglas del conector:
- Ante cualquier duda de cómo funciona la plataforma (pasarelas, entrega, píxel, monedas, planes), consultá `impultienda_faq` antes de afirmar nada.
- Las escrituras se aplican al instante: **mostrale al usuario qué vas a hacer y esperá su OK** antes de cada bloque de cambios. No hagas cambios que no pidió.
- Si un dato no es válido (precio, color, idioma), no lo reemplaces por uno parecido: preguntá.
- Si una tool dice que el cambio quedó pendiente de aprobar en el panel, avisale y pasale el link.
Si el conector no está disponible en la sesión, decilo y ofrecé hacerlo por el panel en el navegador.

## 2. Montar (en este orden)
1. **Tienda**: `impultienda_listar_tiendas` para ver si hay una para reciclar. Si no, `impultienda_crear_tienda`:
   - `tipo: checkout` si la landing la hace `/modelador-supremo` (landing externa); `clasica` si se usa la landing de Impultienda.
   - `modo_cobro`: `multidivisa` para vender en varios países (cada comprador ve su moneda); `ARS` o `USD` si es un solo mercado.
   - `idioma` del país, `subdominio` con la marca.
2. **Productos**: `impultienda_crear_producto` → `main` (precio y tachado), `bonus` (precio 0, valor percibido) y, si ya están definidos, `upsell` con `solo_post_compra: true`.
3. **Precios por país**: `impultienda_activar_markets`, `impultienda_configurar_mercado`, `impultienda_asignar_paises`, `impultienda_precio_por_pais`. Precio elegido directo en la moneda local, número que suene natural.
4. **Embudo**: `impultienda_crear_embudo` y `impultienda_agregar_item_embudo`.
5. **Diseño**: `impultienda_disenar_checkout` (plantilla, colores del brandbook, estilo del bump) y `impultienda_configurar_checkout` (texto y color del botón de pagar, datos a pedir). Logo con `impultienda_cambiar_logo`. Si el cerebro tiene guardado un diseño ganador, usá ese.
6. **Entregable**: `impultienda_cargar_entregable` (el PDF del producto o el PDF de bienvenida con plazo de entrega real).
7. **Post-compra**: `impultienda_crear_funnel_postcompra` y `impultienda_agregar_oferta_postcompra` con el árbol de `/escalera-suprema` (downsells con `impultienda_configurar_downsell`).
8. **Tracking**: `impultienda_configurar_tracking` con el píxel de Meta y el token de conversiones (pedíselos al usuario).
9. **Pasarela**: `impultienda_estado_pasarela`; si falta, `impultienda_conectar_pasarela` devuelve el link del panel para que el usuario la conecte.
10. **Estado**: `impultienda_estado_onboarding` para ver qué falta.

## 3. Verificar (nada sale sin esto)
- [ ] La tienda cobra: pasarela conectada y activa (`impultienda_estado_pasarela`).
- [ ] Moneda e importe correctos por país (`impultienda_ver_markets`).
- [ ] Botones de la landing van al link del checkout/embudo y pasan los parámetros UTM.
- [ ] Píxel y token de conversiones configurados.
- [ ] Entregable real cargado y entrega automática.
- [ ] Post-compra activo, si corresponde.
- [ ] Checkout revisado como comprador del país (idioma y moneda).

## 4. Guardar
`Productos/<producto>/Checkout.md`: id y URL de la tienda, link del checkout/embudo, modo de cobro, precios por país, productos con sus ids, upsells, y la checklist tildada con fecha. Línea en `Bitácora.md`. Si falta algo de la checklist: la campaña NO se prende, y se dice qué falta.