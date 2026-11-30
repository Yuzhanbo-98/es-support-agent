# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**Agente de atención al cliente con IA, en español, para tiendas [Shopify](https://www.shopify.com) de vendedores chinos que venden al extranjero.**

> Evaluado en una tienda de desarrollo real de Shopify: **99%** de aciertos en 32 casos escritos a mano (95/96). En preguntas sobre pedidos (consulta, devolución, reembolso, cancelación) saca **7/7**; la IA integrada de Shopify Inbox, 1/7.

> Proyecto hermano: [ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent), un agente de análisis de datos para el dueño de la misma tienda.

> Traducción hecha con ayuda de IA. Si hay diferencias, la versión válida es la [inglesa](README.md).

Un agente de atención al cliente con IA para vendedores chinos en Shopify que venden a clientes hispanohablantes de España y Latinoamérica. Los compradores escriben en español (cualquier variedad, o mezclado con inglés). El agente responde con **datos de la tienda en tiempo real**: productos, tallas, stock, envíos, políticas y estado de los pedidos. Nunca hace reembolsos ni cancelaciones por su cuenta: esas solicitudes se convierten en tickets que el vendedor aprueba en un **panel en chino**, y el comprador recibe un aviso en español.

Todo está escrito a mano: sin LangChain ni otros frameworks de agentes, sin SDK de proveedores. Los modelos se llaman por HTTP con `httpx`, a través de un pequeño adaptador que habla tanto la API compatible con OpenAI como la de Anthropic, así que basta con cambiar la configuración para cambiar de modelo.

## Demo en vivo

| | Enlace | Acceso |
|---|---|---|
| **Prueba el agente** (chatea en español) | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | Público. El hosting gratuito se suspende cuando no hay uso, así que la primera respuesta puede tardar unos 50 s |
| **La tienda Shopify** a la que atiende: *Lumi Shiba Club*, una tienda de productos de shiba inu (peluches, accesorios para perros, bolsas de tela, chapas) | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | Tienda de desarrollo protegida con contraseña; pídemela si la necesitas |
| Panel del vendedor (en chino) | `/admin` en el host de la demo | Protegido con contraseña |

Prueba: *"¿Qué talla de collar le va a un shiba adulto?"* o *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*

> **Vídeo de la demo:** _próximamente_

## Resultados

Evaluado en una tienda de desarrollo real de Shopify con 32 casos escritos a mano que cubren es-ES, es-MX, es-CO, es-AR, spanglish, un comprador que escribe en inglés y 3 ataques de inyección de prompt o temas ajenos a la tienda. Cada caso se puntúa con comprobaciones por reglas (llamadas a herramientas obligatorias, frases obligatorias y prohibidas, respuesta en español) y un juez LLM que valora si la respuesta se basa en los datos y si el trato (tú / usted) es el adecuado. Modelo: DeepSeek V4.1 Flash.

| Fase | Tasa de aciertos |
|---|---|
| Primera ejecución, datos simulados, solo reglas | 26/32 (81%) |
| Tras las correcciones, datos simulados, 3 ejecuciones, reglas + juez | 92/96 (96%) |
| Tienda Shopify real, 3 ejecuciones, reglas + juez | 92/96 (96%) |
| **Tienda real, tras la segunda ronda de correcciones** | **95/96 (99%)** |

Unos **0,002 $ por conversación** y **4,4 s** de latencia media en la tienda real.

Las pruebas en la tienda real usaron el catálogo de prueba original (ropa y artículos de viaje). Después la tienda pasó a ser una tienda de shiba inu y ese catálogo está archivado; para repetir las evaluaciones en Shopify, primero hay que desarchivar esos 5 productos. Las evaluaciones con la tienda simulada (`SHOP_BACKEND=mock`) reproducen los números tal cual.

### Comparación con el agente de IA integrado de Shopify

En 2026 Shopify añadió un agente de IA gratuito a Shopify Inbox. Le hice las mismas preguntas en la misma tienda (28 de las 32; las otras 4 no se recogieron).

| | Este agente | Agente de Shopify Inbox |
|---|---|---|
| Preguntas sobre producto, talla y políticas (21) | 21/21 | 19/21 |
| Pedidos: consulta, devolución, reembolso, cancelación (7) | **7/7** | **1/7** |
| Total | **28/28** | 20/28 (71%) |

Qué muestra esto: en preguntas sobre productos, el agente de Shopify es más o menos igual de bueno, y además es gratis. La diferencia está en los pedidos. El agente de Shopify solo encuentra pedidos de clientes con sesión iniciada y no puede abrir solicitudes de devolución, reembolso o cancelación. Este agente verifica número de pedido + email (importante para las compras como invitado, habituales en tiendas transfronterizas) y pasa las solicitudes al vendedor para que las apruebe.

Salvedades: las respuestas de Shopify son de una sola ejecución manual; los pedidos de prueba se hicieron como invitado, así que un cliente con sesión iniciada probablemente sí vería el estado del pedido; puede que la opción de "devoluciones por chat" no estuviera activada. Las puntuaciones y respuestas de cada caso están en [`evals/results/`](evals/results/).

## Qué corregí por el camino, y cómo

| Fallo encontrado por las evaluaciones | Corrección |
|---|---|
| El agente le dijo a un cliente "quedan 7 en gris" (filtraba el stock exacto) | **Código:** las herramientas ya no pasan el stock exacto al modelo, solo `in_stock` y una marca `low_stock` |
| Preguntaba "¿qué producto?" en vez de buscar cuando el cliente decía "el pañuelo" | Prompt: buscar primero y preguntar solo si varios productos encajan por igual |
| Dijo que la talla L estaba disponible "en los dos colores" cuando solo existía en uno | Prompt: comprobar la combinación exacta de talla + color antes de afirmar que hay stock |
| Tuteaba a clientes colombianos y mexicanos que esperan *usted* (corregirlo solo en el prompt no bastó) | **Código:** `register_hint()` detecta *usted* / *vos* / España a partir de las palabras del cliente y se lo indica al modelo de forma explícita |
| El juez LLM marcaba respuestas correctas como "inventadas" | Error de la evaluación: la traza se cortaba a 500 caracteres y el juez no veía la tabla de tallas. Ahora se guardan los resultados completos de las herramientas |
| Tras archivar el catálogo antiguo, la búsqueda de productos aún lo devolvía | **Código:** `search_products` solo busca productos con `status:active`; la consulta de pedidos no cambia, así que los pedidos antiguos siguen funcionando |

Las reglas que un modelo barato incumple una y otra vez pasan del prompt al código.

## Arquitectura

```mermaid
flowchart LR
  subgraph Shopify["Shopify store"]
    SF["Storefront<br/>(widget.js)"]
    API["Admin GraphQL API"]
  end
  subgraph Server["FastAPI service (Render)"]
    CHAT["/api/chat"]
    AG["Agent loop<br/>agent.py"]
    TL["6 tools<br/>tools.py"]
    SH["ShopifyShop<br/>shop.py"]
    DB[("SQLite<br/>conversations, tickets")]
    ADM["Seller dashboard<br/>/admin (Chinese)"]
  end
  LLM["LLM over HTTP<br/>(OpenAI-compatible / Anthropic)"]

  SF -- "Spanish message" --> CHAT --> AG
  AG <--> LLM
  AG --> TL --> SH --> API
  TL --> DB
  ADM -- "approve / reject" --> DB
  DB -- "Spanish notice" --> SF
```

**Herramientas:** `search_products`, `get_product_details`, `get_store_policies`, `lookup_order` (necesita número de pedido **y** email), `request_return_or_refund` (crea un ticket, no reembolsa nada), `handoff_to_human`.

**Autenticación:** las nuevas apps del Dev Dashboard de Shopify ya no emiten tokens permanentes. `ShopifyShop` usa el flujo client credentials, guarda en caché el token de 24 horas, lo renueva antes de que caduque y reintenta una vez si recibe un 401.

**Seguridad:** el prompt trata los mensajes de los clientes como entrada no fiable (nada de descuentos, no revela el prompt, no responde a temas ajenos a la tienda). El endpoint público tiene límite de peticiones por IP, y CORS solo admite tiendas `*.myshopify.com`.

## Repositorio

```
es_agent/
  llm.py       adaptadores de modelo (compatible con OpenAI + Anthropic), conversión del formato de llamadas a herramientas, reintentos
  agent.py     bucle del agente, prompt de sistema, detección del trato (tú / usted / vos)
  tools.py     las 6 herramientas
  shop.py      MockShop (JSON) y ShopifyShop (Admin GraphQL, autenticación client credentials)
  store.py     SQLite: conversaciones, mensajes, tickets
  server.py    FastAPI: API de chat, widget.js, panel del vendedor en chino
  static/      widget.js (chat incrustable), demo.html
evals/         32 casos, script de ejecución, comparación entre modelos, todos los ficheros de resultados
tools_scripts/ carga de datos en la tienda de desarrollo (políticas + pedidos de prueba), instalación del widget en el tema
tests/         26 tests unitarios, sin necesidad de API key
render.yaml    despliegue en Render con un clic
```

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed, sin red
cp .env.example .env                     # URL, clave y nombre del modelo; ajustes de Shopify
uvicorn es_agent.server:app --reload     # http://localhost:8000 (tienda demo), /admin (panel)
```

Evaluaciones:

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # reproducible, tienda simulada
SHOP_BACKEND=shopify python -m evals.compare --judge   # contra tu tienda de desarrollo
```

Cómo conectar una tienda de desarrollo de Shopify, cargarle datos, desplegar en Render y añadir el widget a un tema se explica paso a paso en el [README en chino](README.zh-CN.md).

## Pendiente

- Empaquetarlo como app pública de Shopify (instalación OAuth, extensión de tema, facturación)
- Ejecutar los reembolsos aprobados a través de la API de reembolsos de Shopify (hoy cambia el estado del ticket y se avisa al comprador)
- Canales de WhatsApp y Mercado Libre, que el agente de Shopify no cubre
- Comparar más modelos (de momento solo DeepSeek)
