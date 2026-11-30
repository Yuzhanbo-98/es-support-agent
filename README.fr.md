# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**Un agent IA de service client en espagnol pour les boutiques [Shopify](https://www.shopify.com) de vendeurs chinois du e-commerce transfrontalier.**

> Évalué sur une vraie boutique de développement Shopify : **99 %** de réussite sur 32 cas écrits à la main (95/96). Sur les questions de commande (suivi, retour, remboursement, annulation) : **7/7**, contre 1/7 pour l'IA intégrée de Shopify Inbox.

> Projet associé : [ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent), un agent d'analyse de données pour le propriétaire de la même boutique.

> Traduction réalisée avec l'aide de l'IA. En cas de divergence, la [version anglaise](README.md) fait foi.

Un agent de service client IA pour les vendeurs chinois sur Shopify qui vendent à des clients hispanophones en Espagne et en Amérique latine. Les clients écrivent en espagnol (n'importe quelle variante, ou mélangé à de l'anglais). L'agent répond à partir des **données de la boutique en temps réel** : produits, tailles, stock, livraison, politiques et statut des commandes. Il ne rembourse et n'annule jamais rien de lui-même : ces demandes deviennent des tickets que le vendeur valide dans un **tableau de bord en chinois**, et le client reçoit une notification en espagnol.

Tout est écrit à la main : pas de LangChain ni d'autre framework d'agents, pas de SDK de fournisseur. Les modèles sont appelés en HTTP avec `httpx`, via un petit adaptateur qui parle à la fois l'API compatible OpenAI et l'API Anthropic ; on change de modèle en modifiant la configuration.

## Démo en ligne

| | Lien | Accès |
|---|---|---|
| **Essayer l'agent** (chat en espagnol) | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | Public. L'hébergement gratuit se met en veille quand il n'est pas utilisé, la première réponse peut donc prendre environ 50 s |
| **La boutique Shopify** qu'il sert : *Lumi Shiba Club*, une boutique d'articles shiba inu (peluches, accessoires pour chiens, tote bags, badges) | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | Boutique de développement protégée par mot de passe ; demandez-le-moi |
| Tableau de bord vendeur (en chinois) | `/admin` sur l'hôte de la démo | Protégé par mot de passe |

À essayer : *"¿Qué talla de collar le va a un shiba adulto?"* ou *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*

> **Vidéo de démo :** _bientôt disponible_

## Résultats

Évalué sur une vraie boutique de développement Shopify avec 32 cas écrits à la main couvrant es-ES, es-MX, es-CO, es-AR, le spanglish, un client anglophone et 3 attaques par injection de prompt ou hors sujet. Chaque cas est noté par des vérifications à base de règles (appels d'outils obligatoires, expressions obligatoires et interdites, réponse en espagnol) et par un juge LLM qui évalue si la réponse s'appuie sur les données et si le registre (tú / usted) est approprié. Modèle : DeepSeek V4.1 Flash.

| Étape | Taux de réussite |
|---|---|
| Premier passage, données fictives, règles seules | 26/32 (81 %) |
| Après corrections, données fictives, 3 passages, règles + juge | 92/96 (96 %) |
| Vraie boutique Shopify, 3 passages, règles + juge | 92/96 (96 %) |
| **Vraie boutique, après la deuxième série de corrections** | **95/96 (99 %)** |

Environ **0,002 $ par conversation** et **4,4 s** de latence moyenne sur la vraie boutique.

Les passages sur la vraie boutique utilisaient le catalogue de test d'origine (vêtements et articles de voyage). La boutique a depuis été transformée en boutique shiba inu et ce catalogue est archivé ; pour relancer les évaluations Shopify, il faut d'abord désarchiver ces 5 produits. Les évaluations sur la boutique fictive (`SHOP_BACKEND=mock`) reproduisent les chiffres tels quels.

### Comparaison avec l'agent IA intégré de Shopify

En 2026, Shopify a ajouté un agent IA gratuit à Shopify Inbox. Je lui ai posé les mêmes questions sur la même boutique (28 sur 32 ; les 4 autres n'ont pas été collectées).

| | Cet agent | Agent Shopify Inbox |
|---|---|---|
| Questions sur les produits, tailles et politiques (21) | 21/21 | 19/21 |
| Commandes : suivi, retour, remboursement, annulation (7) | **7/7** | **1/7** |
| Total | **28/28** | 20/28 (71 %) |

Ce que cela montre : sur les questions produits, l'agent de Shopify est à peu près aussi bon, et il est gratuit. L'écart porte sur les commandes. L'agent de Shopify ne trouve que les commandes d'un compte client connecté et ne peut pas ouvrir de demande de retour, de remboursement ou d'annulation. Cet agent vérifie numéro de commande + e-mail (important pour les achats en tant qu'invité, fréquents dans les boutiques transfrontalières) et transmet les demandes au vendeur pour validation.

Réserves : les réponses de Shopify proviennent d'un seul passage manuel ; les commandes de test étaient des commandes invité, un client connecté aurait donc probablement obtenu le statut de sa commande ; l'option « retours par chat » n'était peut-être pas activée. Les scores et réponses de chaque cas sont dans [`evals/results/`](evals/results/).

## Ce que j'ai corrigé en chemin, et comment

| Échec détecté par les évaluations | Correction |
|---|---|
| L'agent a dit à un client « il en reste 7 en gris » (fuite du stock exact) | **Code :** les outils ne transmettent plus le stock exact au modèle, seulement `in_stock` et un indicateur `low_stock` |
| Il demandait « quel produit ? » au lieu de chercher quand le client disait « el pañuelo » | Prompt : chercher d'abord, ne demander que si plusieurs produits correspondent autant |
| Il a dit que la taille L était disponible « dans les deux couleurs » alors qu'elle n'existait qu'en une | Prompt : vérifier la combinaison exacte taille + couleur avant d'affirmer qu'un article est en stock |
| Il tutoyait (*tú*) des clients colombiens et mexicains qui attendent *usted* (la correction du prompt seule n'a pas suffi) | **Code :** `register_hint()` détecte *usted* / *vos* / Espagne à partir des mots du client et l'indique explicitement au modèle |
| Le juge LLM marquait des réponses correctes comme « inventées » | Bug de l'évaluation : la trace était tronquée à 500 caractères, le juge ne voyait donc pas le guide des tailles. Les résultats complets des outils sont désormais enregistrés |
| Après l'archivage de l'ancien catalogue, la recherche de produits le renvoyait encore | **Code :** `search_products` ne cherche que les produits `status:active` ; la recherche de commandes est inchangée, les anciennes commandes restent donc accessibles |

Les règles qu'un modèle bon marché enfreint sans cesse passent du prompt au code.

## Architecture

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

**Outils :** `search_products`, `get_product_details`, `get_store_policies`, `lookup_order` (nécessite le numéro de commande **et** l'e-mail), `request_return_or_refund` (crée un ticket, ne rembourse rien), `handoff_to_human`.

**Authentification :** les nouvelles apps du Dev Dashboard de Shopify n'émettent plus de jetons permanents. `ShopifyShop` utilise le flux client credentials, met en cache le jeton valable 24 heures, le renouvelle avant expiration et réessaie une fois en cas de 401.

**Sécurité :** le prompt traite les messages des clients comme des entrées non fiables (pas de réductions, pas de divulgation du prompt, pas de réponses hors sujet). Le point d'accès public est limité en débit par IP, et CORS n'autorise que les boutiques `*.myshopify.com`.

## Dépôt

```
es_agent/
  llm.py       adaptateurs de modèle (compatible OpenAI + Anthropic), conversion du format des appels d'outils, nouvelles tentatives
  agent.py     boucle de l'agent, prompt système, détection du registre (tú / usted / vos)
  tools.py     les 6 outils
  shop.py      MockShop (JSON) et ShopifyShop (Admin GraphQL, authentification client credentials)
  store.py     SQLite : conversations, messages, tickets
  server.py    FastAPI : API de chat, widget.js, tableau de bord vendeur en chinois
  static/      widget.js (chat intégrable), demo.html
evals/         32 cas, script d'exécution, comparaison multi-modèles, tous les fichiers de résultats
tools_scripts/ alimentation de la boutique de dev (politiques + commandes de test), installation du widget dans le thème
tests/         26 tests unitaires, sans clé d'API
render.yaml    déploiement en un clic sur Render
```

## Lancer le projet

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed, sans réseau
cp .env.example .env                     # URL, clé et nom du modèle ; réglages Shopify
uvicorn es_agent.server:app --reload     # http://localhost:8000 (boutique démo), /admin (tableau de bord)
```

Évaluations :

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # reproductible, boutique fictive
SHOP_BACKEND=shopify python -m evals.compare --judge   # sur votre boutique de développement
```

La connexion d'une boutique de développement Shopify, son alimentation, le déploiement sur Render et l'ajout du widget à un thème sont décrits pas à pas dans le [README en chinois](README.zh-CN.md).

## Pas encore fait

- Publication comme app Shopify publique (installation OAuth, extension de thème, facturation)
- Exécution des remboursements validés via l'API de remboursement de Shopify (aujourd'hui, le statut du ticket change et le client est notifié)
- Canaux WhatsApp et Mercado Libre, que l'agent de Shopify ne couvre pas
- Comparaison avec d'autres modèles (seulement DeepSeek pour l'instant)
