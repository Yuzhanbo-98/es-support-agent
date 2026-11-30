# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**Um agente de atendimento com IA, em espanhol, para lojas [Shopify](https://www.shopify.com) de vendedores chineses do comércio internacional.**

> Avaliado em uma loja de desenvolvimento real da Shopify: **99%** de acerto em 32 casos escritos à mão (95/96). Em perguntas sobre pedidos (consulta, devolução, reembolso, cancelamento): **7/7**; a IA nativa do Shopify Inbox fez 1/7.

> Projeto irmão: [ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent), um agente de análise de dados para o dono da mesma loja.

> Tradução feita com ajuda de IA. Em caso de divergência, vale a [versão em inglês](README.md).

Um agente de atendimento com IA para vendedores chineses na Shopify que vendem para clientes hispanofalantes na Espanha e na América Latina. Os clientes conversam em espanhol (qualquer variante, ou misturado com inglês). O agente responde com **dados da loja em tempo real**: produtos, tamanhos, estoque, envio, políticas e status do pedido. Ele nunca faz reembolsos nem cancelamentos por conta própria. Esses pedidos viram tickets que o vendedor aprova em um **painel em chinês**, e o cliente recebe um aviso em espanhol.

Tudo foi escrito à mão: sem LangChain nem outro framework de agentes, sem SDKs de fornecedores. Os modelos são chamados via HTTP simples com `httpx`, por meio de um pequeno adaptador que fala tanto a API compatível com OpenAI quanto a da Anthropic, então dá para trocar de modelo só mudando a configuração.

## Demo ao vivo

| | Link | Acesso |
|---|---|---|
| **Teste o agente** (converse em espanhol) | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | Público. A hospedagem gratuita entra em modo de espera quando ociosa, então a primeira resposta pode levar cerca de 50 s |
| **A loja Shopify** que ele atende: *Lumi Shiba Club*, uma loja de produtos de shiba inu (pelúcias, acessórios para cães, ecobags, bottons) | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | Loja de desenvolvimento protegida por senha; peça a senha para mim |
| Painel do vendedor (em chinês) | `/admin` no host da demo | Protegido por senha |

Experimente: *"¿Qué talla de collar le va a un shiba adulto?"* ou *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*

> **Vídeo da demo:** _em breve_

## Resultados

Avaliado em uma loja de desenvolvimento real da Shopify com 32 casos escritos à mão, cobrindo es-ES, es-MX, es-CO, es-AR, spanglish, um cliente que escreve em inglês e 3 ataques de injeção de prompt ou fora do tema. Cada caso é pontuado com verificações por regras (chamadas de ferramentas obrigatórias, frases obrigatórias e proibidas, resposta em espanhol) e um juiz LLM que avalia se a resposta se baseia nos dados e se o tratamento (tú / usted) está adequado. Modelo: DeepSeek V4.1 Flash.

| Etapa | Taxa de acerto |
|---|---|
| Primeira execução, dados simulados, só regras | 26/32 (81%) |
| Após correções, dados simulados, 3 execuções, regras + juiz | 92/96 (96%) |
| Loja Shopify real, 3 execuções, regras + juiz | 92/96 (96%) |
| **Loja real, após a segunda rodada de correções** | **95/96 (99%)** |

Cerca de **US$ 0,002 por conversa** e **4,4 s** de latência média na loja real.

As execuções na loja real usaram o catálogo de teste original (roupas e artigos de viagem). Depois a loja virou uma loja de shiba inu e esse catálogo foi arquivado; para repetir as avaliações na Shopify, primeiro desarquive esses 5 produtos. As avaliações com a loja simulada (`SHOP_BACKEND=mock`) reproduzem os números como estão.

### Comparação com o agente de IA nativo da Shopify

Em 2026 a Shopify adicionou um agente de IA gratuito ao Shopify Inbox. Fiz as mesmas perguntas a ele na mesma loja (28 das 32; as outras 4 não foram coletadas).

| | Este agente | Agente do Shopify Inbox |
|---|---|---|
| Perguntas sobre produto, tamanho e políticas (21) | 21/21 | 19/21 |
| Pedidos: consulta, devolução, reembolso, cancelamento (7) | **7/7** | **1/7** |
| Total | **28/28** | 20/28 (71%) |

O que isso mostra: em perguntas sobre produtos, o agente da Shopify é mais ou menos tão bom quanto, e é gratuito. A diferença está nos pedidos. O agente da Shopify só encontra pedidos de clientes logados e não consegue abrir solicitações de devolução, reembolso ou cancelamento. Este agente confere número do pedido + e-mail (importante para compras como visitante, comuns em lojas internacionais) e encaminha as solicitações ao vendedor para aprovação.

Ressalvas: as respostas da Shopify vêm de uma única execução manual; os pedidos de teste foram feitos como visitante, então um cliente logado provavelmente veria o status do pedido; talvez a opção de "devoluções pelo chat" não estivesse ativada. As notas e respostas de cada caso estão em [`evals/results/`](evals/results/).

## O que corrigi pelo caminho, e como

| Falha encontrada pelas avaliações | Correção |
|---|---|
| O agente disse a um cliente "restam 7 na cor cinza" (vazando o estoque exato) | **Código:** as ferramentas não passam mais o estoque exato ao modelo, só `in_stock` e um indicador `low_stock` |
| Perguntava "qual produto?" em vez de buscar quando o cliente dizia "el pañuelo" | Prompt: buscar primeiro e só perguntar se vários produtos se encaixarem igualmente |
| Disse que o tamanho L estava disponível "nas duas cores" quando só existia em uma | Prompt: verificar a combinação exata de tamanho + cor antes de afirmar que há estoque |
| Tratava por *tú* clientes colombianos e mexicanos que esperam *usted* (corrigir só o prompt não resolveu) | **Código:** `register_hint()` detecta *usted* / *vos* / Espanha pelas palavras do cliente e informa o modelo explicitamente |
| O juiz LLM marcava respostas corretas como "inventadas" | Bug da avaliação: o rastro era cortado em 500 caracteres e o juiz não via a tabela de tamanhos. Agora os resultados completos das ferramentas são registrados |
| Depois que o catálogo antigo foi arquivado, a busca de produtos ainda o retornava | **Código:** `search_products` só busca produtos com `status:active`; a consulta de pedidos não mudou, então pedidos antigos continuam funcionando |

Regras que um modelo barato vive descumprindo saem do prompt e vão para o código.

## Arquitetura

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

**Ferramentas:** `search_products`, `get_product_details`, `get_store_policies`, `lookup_order` (precisa do número do pedido **e** do e-mail), `request_return_or_refund` (cria um ticket, não reembolsa nada), `handoff_to_human`.

**Autenticação:** os novos apps do Dev Dashboard da Shopify não emitem mais tokens permanentes. `ShopifyShop` usa o fluxo client credentials, guarda em cache o token de 24 horas, renova-o antes de expirar e tenta de novo uma vez em caso de 401.

**Segurança:** o prompt trata as mensagens dos clientes como entrada não confiável (sem descontos, sem revelar o prompt, sem responder a assuntos fora da loja). O endpoint público tem limite de requisições por IP, e o CORS só aceita lojas `*.myshopify.com`.

## Repositório

```
es_agent/
  llm.py       adaptadores de modelo (compatível com OpenAI + Anthropic), conversão do formato de chamadas de ferramentas, novas tentativas
  agent.py     loop do agente, prompt de sistema, detecção do tratamento (tú / usted / vos)
  tools.py     as 6 ferramentas
  shop.py      MockShop (JSON) e ShopifyShop (Admin GraphQL, autenticação client credentials)
  store.py     SQLite: conversas, mensagens, tickets
  server.py    FastAPI: API de chat, widget.js, painel do vendedor em chinês
  static/      widget.js (chat incorporável), demo.html
evals/         32 casos, script de execução, comparação entre modelos, todos os arquivos de resultados
tools_scripts/ popular a loja de desenvolvimento (políticas + pedidos de teste), instalar o widget no tema
tests/         26 testes unitários, sem precisar de chave de API
render.yaml    deploy no Render com um clique
```

## Como rodar

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed, sem rede
cp .env.example .env                     # URL, chave e nome do modelo; configurações da Shopify
uvicorn es_agent.server:app --reload     # http://localhost:8000 (loja demo), /admin (painel)
```

Avaliações:

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # reproduzível, loja simulada
SHOP_BACKEND=shopify python -m evals.compare --judge   # na sua loja de desenvolvimento
```

Como conectar uma loja de desenvolvimento da Shopify, populá-la, fazer deploy no Render e adicionar o widget a um tema está descrito passo a passo no [README em chinês](README.zh-CN.md).

## Ainda não feito

- Empacotar como app público da Shopify (instalação OAuth, extensão de tema, cobrança)
- Executar os reembolsos aprovados pela API de reembolso da Shopify (hoje o status do ticket muda e o cliente é avisado)
- Canais de WhatsApp e Mercado Libre, que o agente da Shopify não cobre
- Testar mais modelos (até agora só DeepSeek)
