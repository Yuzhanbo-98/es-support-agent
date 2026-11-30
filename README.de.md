# es-support-agent

[简体中文](README.zh-CN.md) · [English](README.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Português](README.pt.md)

[![Live demo](https://img.shields.io/badge/live%20demo-online-46E3B7?logo=render&logoColor=white)](https://es-support-agent.onrender.com) [![Tests](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/Yuzhanbo-98/es-support-agent/actions/workflows/tests.yml) [![GitHub stars](https://img.shields.io/github/stars/Yuzhanbo-98/es-support-agent?logo=github)](https://github.com/Yuzhanbo-98/es-support-agent/stargazers) [![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)](requirements.txt)

**Ein spanischsprachiger KI-Kundenservice-Agent für [Shopify](https://www.shopify.com)-Shops chinesischer Cross-Border-Händler.**

> Evaluiert in einem echten Shopify-Entwicklungsshop: **99 %** Erfolgsquote bei 32 handgeschriebenen Fällen (95/96). Bei Bestellfragen (Abfrage, Rücksendung, Erstattung, Stornierung) **7/7**, die integrierte KI von Shopify Inbox 1/7.

> Schwesterprojekt: [ShopLens](https://github.com/Yuzhanbo-98/shoplens-data-agent), ein Datenanalyse-Agent für den Inhaber desselben Shops.

> Diese Übersetzung wurde mit KI-Unterstützung erstellt. Bei Abweichungen gilt die [englische Fassung](README.md).

Ein KI-Kundenservice-Agent für chinesische Händler auf Shopify, die an spanischsprachige Kunden in Spanien und Lateinamerika verkaufen. Kunden chatten auf Spanisch (in jeder Varietät oder mit Englisch gemischt). Der Agent antwortet auf Basis von **Live-Shopdaten**: Produkte, Größen, Lagerbestand, Versand, Richtlinien und Bestellstatus. Er erstattet oder storniert nie selbst. Solche Anfragen werden zu Tickets, die der Händler in einem **chinesischsprachigen Dashboard** freigibt; der Kunde erhält eine Benachrichtigung auf Spanisch.

Alles ist von Hand geschrieben: kein LangChain oder anderes Agent-Framework, keine Hersteller-SDKs. Die Modelle werden per einfachem HTTP mit `httpx` aufgerufen, über einen kleinen Adapter, der sowohl die OpenAI-kompatible als auch die Anthropic-API spricht. Das Modell lässt sich daher per Konfiguration austauschen.

## Live-Demo

| | Link | Zugang |
|---|---|---|
| **Agent ausprobieren** (Chat auf Spanisch) | [es-support-agent.onrender.com](https://es-support-agent.onrender.com) | Öffentlich. Das kostenlose Hosting schläft bei Inaktivität ein, die erste Antwort kann daher ca. 50 s dauern |
| **Der Shopify-Shop**, den er betreut: *Lumi Shiba Club*, ein Shop für Shiba-Inu-Artikel (Plüschtiere, Hundezubehör, Stofftaschen, Anstecker) | [lumi-es-test.myshopify.com](https://lumi-es-test.myshopify.com) | Entwicklungsshop, passwortgeschützt; das Passwort gebe ich auf Anfrage heraus |
| Händler-Dashboard (Chinesisch) | `/admin` auf dem Demo-Host | Passwortgeschützt |

Zum Ausprobieren: *"¿Qué talla de collar le va a un shiba adulto?"* oder *"¿Dónde está mi pedido #1001? Mi email es lucia@example.com"*

> **Demo-Video:** _folgt in Kürze_

## Ergebnisse

Evaluiert in einem echten Shopify-Entwicklungsshop mit 32 handgeschriebenen Testfällen: es-ES, es-MX, es-CO, es-AR, Spanglish, ein englischsprachiger Kunde sowie 3 Prompt-Injection- oder themenfremde Angriffe. Jeder Fall wird mit Regelprüfungen bewertet (Pflicht-Toolaufrufe, Pflicht- und verbotene Formulierungen, Antwort auf Spanisch) und zusätzlich von einem LLM-Bewerter, der prüft, ob die Antwort auf den Daten beruht und ob die Anrede (tú / usted) passt. Modell: DeepSeek V4.1 Flash.

| Phase | Erfolgsquote |
|---|---|
| Erster Lauf, Testdaten, nur Regeln | 26/32 (81 %) |
| Nach Korrekturen, Testdaten, 3 Läufe, Regeln + Bewerter | 92/96 (96 %) |
| Echter Shopify-Shop, 3 Läufe, Regeln + Bewerter | 92/96 (96 %) |
| **Echter Shop, nach der zweiten Korrekturrunde** | **95/96 (99 %)** |

Etwa **0,002 $ pro Gespräch** und **4,4 s** durchschnittliche Latenz im echten Shop.

Für die Läufe im echten Shop wurde der ursprüngliche Testkatalog verwendet (Kleidung und Reiseartikel). Der Shop wurde inzwischen zu einem Shiba-Inu-Shop umgestaltet und dieser Katalog archiviert. Um die Shopify-Evaluierung erneut auszuführen, müssen diese 5 Produkte zuerst wieder aktiviert werden. Die Evaluierung mit dem Test-Shop (`SHOP_BACKEND=mock`) reproduziert die Zahlen unverändert.

### Vergleich mit dem integrierten KI-Agenten von Shopify

Shopify hat 2026 einen kostenlosen KI-Agenten in Shopify Inbox eingeführt. Ich habe ihm im selben Shop dieselben Fragen gestellt (28 von 32; die übrigen 4 wurden nicht erhoben).

| | Dieser Agent | Shopify-Inbox-Agent |
|---|---|---|
| Fragen zu Produkten, Größen und Richtlinien (21) | 21/21 | 19/21 |
| Bestellungen: Abfrage, Rücksendung, Erstattung, Stornierung (7) | **7/7** | **1/7** |
| Gesamt | **28/28** | 20/28 (71 %) |

Was das zeigt: Bei Produktfragen ist der Shopify-Agent etwa gleich gut, und er ist kostenlos. Der Unterschied liegt bei Bestellungen. Der Shopify-Agent findet nur Bestellungen eines angemeldeten Kundenkontos und kann keine Rücksende-, Erstattungs- oder Stornierungsanfragen anlegen. Dieser Agent prüft Bestellnummer + E-Mail (wichtig für Gastbestellungen, die in grenzüberschreitenden Shops häufig sind) und leitet Anfragen zur Freigabe an den Händler weiter.

Einschränkungen: Die Shopify-Antworten stammen aus einem einzigen manuellen Durchlauf; die Testbestellungen waren Gastbestellungen, ein angemeldeter Kunde hätte den Bestellstatus also wahrscheinlich gesehen; die Einstellung „Rücksendungen per Chat“ war möglicherweise nicht aktiviert. Bewertungen und Antworten je Fall stehen in [`evals/results/`](evals/results/).

## Was ich unterwegs behoben habe, und wie

| Von der Evaluierung gefundener Fehler | Korrektur |
|---|---|
| Der Agent sagte einem Kunden „noch 7 in Grau“ (genauer Lagerbestand verraten) | **Code:** Die Tools geben dem Modell keinen genauen Bestand mehr, nur `in_stock` und ein `low_stock`-Flag |
| Er fragte „welches Produkt?“, statt zu suchen, als der Kunde „el pañuelo“ schrieb | Prompt: zuerst suchen, nur nachfragen, wenn mehrere Produkte gleich gut passen |
| Er sagte, Größe L sei „in beiden Farben“ verfügbar, obwohl es sie nur in einer gab | Prompt: vor jeder Verfügbarkeitsaussage die genaue Kombination aus Größe + Farbe prüfen |
| Er duzte (*tú*) Kunden aus Kolumbien und Mexiko, die *usted* erwarten (eine reine Prompt-Korrektur hielt nicht) | **Code:** `register_hint()` erkennt *usted* / *vos* / Spanien an den Worten des Kunden und teilt es dem Modell ausdrücklich mit |
| Der LLM-Bewerter markierte richtige Antworten als „erfunden“ | Fehler in der Evaluierung: Der Trace wurde nach 500 Zeichen abgeschnitten, der Bewerter sah die Größentabelle nicht. Jetzt werden die vollständigen Tool-Ergebnisse protokolliert |
| Nach der Archivierung des alten Katalogs lieferte die Produktsuche ihn trotzdem noch | **Code:** `search_products` sucht nur Produkte mit `status:active`; die Bestellabfrage ist unverändert, alte Bestellungen funktionieren also weiter |

Regeln, die ein günstiges Modell immer wieder bricht, wandern vom Prompt in den Code.

## Architektur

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

**Tools:** `search_products`, `get_product_details`, `get_store_policies`, `lookup_order` (braucht Bestellnummer **und** E-Mail), `request_return_or_refund` (legt ein Ticket an, erstattet nichts), `handoff_to_human`.

**Authentifizierung:** Die neuen Dev-Dashboard-Apps von Shopify stellen keine dauerhaften Tokens mehr aus. `ShopifyShop` nutzt den Client-Credentials-Flow, speichert das 24-Stunden-Token zwischen, erneuert es vor Ablauf und versucht es bei einem 401 einmal erneut.

**Sicherheit:** Der Prompt behandelt Kundennachrichten als nicht vertrauenswürdige Eingabe (keine Rabatte, keine Offenlegung des Prompts, keine themenfremden Antworten). Der öffentliche Endpunkt hat ein Rate-Limit pro IP, und CORS lässt nur `*.myshopify.com`-Storefronts zu.

## Repository

```
es_agent/
  llm.py       Modell-Adapter (OpenAI-kompatibel + Anthropic), Umwandlung des Toolaufruf-Formats, Wiederholungen
  agent.py     Agent-Schleife, System-Prompt, Erkennung der Anrede (tú / usted / vos)
  tools.py     die 6 Tools
  shop.py      MockShop (JSON) und ShopifyShop (Admin GraphQL, Client-Credentials-Authentifizierung)
  store.py     SQLite: Gespräche, Nachrichten, Tickets
  server.py    FastAPI: Chat-API, widget.js, chinesisches Händler-Dashboard
  static/      widget.js (einbettbarer Chat), demo.html
evals/         32 Fälle, Ausführungsskript, Modellvergleich, alle Ergebnisdateien
tools_scripts/ Entwicklungsshop befüllen (Richtlinien + Testbestellungen), Widget ins Theme einbauen
tests/         26 Unit-Tests, kein API-Schlüssel nötig
render.yaml    Ein-Klick-Deployment auf Render
```

## Ausführen

```bash
pip install -r requirements.txt
python -m pytest -q                      # 26 passed, ohne Netzwerk
cp .env.example .env                     # Modell-URL, Schlüssel, Modellname; Shopify-Einstellungen
uvicorn es_agent.server:app --reload     # http://localhost:8000 (Demo-Shop), /admin (Dashboard)
```

Evaluierung:

```bash
SHOP_BACKEND=mock    python -m evals.compare --judge   # reproduzierbar, Test-Shop
SHOP_BACKEND=shopify python -m evals.compare --judge   # gegen den eigenen Entwicklungsshop
```

Wie man einen Shopify-Entwicklungsshop anbindet, befüllt, auf Render deployt und das Widget in ein Theme einbaut, steht Schritt für Schritt im [chinesischen README](README.zh-CN.md).

## Noch nicht umgesetzt

- Veröffentlichung als öffentliche Shopify-App (OAuth-Installation, Theme-App-Erweiterung, Abrechnung)
- Ausführung freigegebener Erstattungen über die Shopify-Erstattungs-API (derzeit ändert sich nur der Ticketstatus und der Kunde wird benachrichtigt)
- WhatsApp- und Mercado-Libre-Kanäle, die der Shopify-Agent nicht abdeckt
- Benchmarks mit weiteren Modellen (bisher nur DeepSeek)
