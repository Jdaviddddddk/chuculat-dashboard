# Arquitectura

## Webhooks (n8n → dashboard)

| Endpoint | Workflow | Devuelve |
|---|---|---|
| `GET /webhook/get-ventas?date_start&date_end` | dashboard-ventas-siigo | Ventas B2C/B2B/Export, categorías, productos, cartera, pivots |
| `GET /webhook/get-logs` | get-logs | Log de puntos (suma/redención) |
| `GET /webhook/get-surveys` | get-surveys | Respuestas de encuestas GHL |
| `GET /webhook/get-all-contacts`, `get-stats` | (otros) | Contactos y puntos GHL |
| `GET /webhook/get-b2c-kpis?date_start&date_end` | KPIs B2C | Composición B2C, ticket, fidelización/recompra (solo personas naturales), experiencias, Chuculatología |
| `GET /webhook/get-crm-kpis` | KPIs CRM | Base activa, nuevos, puntos (solo contactos con puntos + cédula) |
| `GET /webhook/get-ventas-cross?mode=…` | ventas_items | Tablas Dinámicas (pivot/opciones sobre Supabase `ventas_items`) |
| `GET /webhook/get-web-kpis` | KPIs Web (Pixel) | Embudo del Meta Pixel + anuncios |
| `GET /webhook/get-web-vistas` | Vistas Web (Beacon) | Vistas por superficie desde Supabase `web_pageviews` |
| `GET /webhook/get-ventas-canal` | Ventas por Canal (GHL) | Pedidos pagados por UTM, carritos recuperados (UTM leídos por GET por id) |
| `GET /webhook/get-ventas-bot` | Ventas Bot | Pedidos del bot desde facturas Siigo cc168 (`Fuente: Bot` / `Origen: bot`) |
| `GET /webhook/get-ga-kpis` | KPIs Google Analytics (GA4) | Usuarios, sesiones, fuentes, páginas y eventos de ecommerce de la propiedad `G-FBFFGDYY1E` |
| `GET /webhook/get-contador-compras` | Contador compras | Compras, última compra, total gastado y canal de venta por cliente (campos GHL) |
| `POST /webhook/aplicar-etiqueta` | Aplicar Etiqueta | Agrega una etiqueta (aditiva) a contactos por cédula |
| `POST /webhook/set-entrega-3x60` | 3×60 | Marca/desmarca "Entregado" en GHL |

## Centros de costo Siigo (clasificación de ventas)

- **166** = B2B · **168** = B2C · **315** = Exportación · 170 = Planta · 172 = Administrativo.
- Override: facturas de 168 que son empresa (NIT / nombre) se cuentan como B2B.
- **Todos los montos = subtotal sin IVA** (suma de `precio × cantidad` por ítem).
- Genéricos `222222222222` / `7777777777777` (Consumidor Final) cuentan en ventas B2C pero se
  excluyen del programa de puntos.

## Caché y rendimiento

- El histórico (meses cerrados) se lee de archivos; solo el **mes actual** se pide en vivo a Siigo.
- El payload calculado se guarda en `staticData.ventasCache` (TTL 60 min).
- `ventas-pre-warm` (cada 20 min) recalcula en segundo plano → el usuario recibe respuesta
  cacheada (~0.5s) en vez de esperar el cálculo pesado (~30-60s).

## Cierre mensual

`ventas-cierre-mensual` (Schedule, día 1 · 03:00): baja el mes recién cerrado desde Siigo, lo
reduce y lo escribe en `/root/.n8n-files/chuculat_ventas_hist_part_YYYYMM.json`. El workflow de
dashboard lee todos los `chuculat_ventas_hist_part*.json` con wildcard, así que el nuevo mes entra
automáticamente y deja de pedirse en vivo.

## Notas de lectura (sesiones 9–12)

- `get-logs` pagina `puntos_log` de a 1.000 filas (límite de Supabase) y marca las facturas anuladas (NC + `annulled`, caché 3 h; si Siigo da 429 conserva lo ya marcado y reintenta en 10 min).
- `get-ventas` trae además `destacadas.segClientes` / `segProductos`: ventas por cliente × producto × centro × canal de venta, **incluidas** las de los clientes genéricos (marcados `generico:true`). Solo las usa la tabla "Segmentar clientes"; el resto de widgets sigue excluyendo genéricos.
- El **canal de venta** se calcula por factura: observaciones `Fuente: Bot`/`Origen: bot` → Bot; documento 30537 con ítems 661–664 → Site de agendas; 30537 → Página web; resto → POS. Las facturas históricas guardadas sin `observations` clasifican el bot como "Página web"; por eso el dashboard cruza además el campo GHL "Canal de Venta".
- Las llamadas pesadas (`get-stats`, `get-ventas-canal`, `get-ventas-bot`, `get-ventas` all-time) pueden pasar de 30 s en frío; el gateway corta y el navegador lo ve como error CORS.
