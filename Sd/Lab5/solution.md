# Lab 5 – Model the Dashboard and Define Its API

**Student:** Reul Alexei  
**Grupa:** INFA-241  
**Disciplina:** System Design

---

## 1. Modelul de date

Modelul separă datele publice despre piață de datele private ale Watchlist-ului. Identitatea utilizatorului este furnizată de mecanismul extern de autentificare; nu există tabel local `user`.

### 1.1 Entități

| Entitate | Scop și identitate | Câmpuri stocate (snake_case) |
|---|---|---|
| `stock` | Instrument financiar; PK `stock_id`, simbol unic | `stock_id` – identificator; `symbol` – ex. `AAPL`; `name` – ex. `Apple Inc.`; `exchange` – ex. `NASDAQ`; `currency` – ex. `USD`; `sector` – ex. `Technology`, poate lipsi; `active` – dacă instrumentul este disponibil; `created_at` – data creării |
| `accepted_price` | Ultimul preț acceptat pentru un Stock; PK `price_id` | `price_id`; `stock_id`; `price` – ex. `250.50`; `currency`; `source_time` – timpul furnizorului; `accepted_at` – timpul acceptării; `provider` – ex. `market_provider`; `delayed` – dacă datele sunt întârziate |
| `daily_price` | Istoric zilnic; PK compus logic `stock_id + trading_date` | `stock_id`; `trading_date`; `open`; `high`; `low`; `close`; `volume`; `currency`; `source_time`; `accepted_at` |
| `watchlist_item` | Asocierea privată dintre identitatea externă și Stock; PK `watchlist_item_id` | `watchlist_item_id`; `owner_subject` – subiectul din token; `stock_id`; `added_at` |
| `provider_sync` | Evidența sincronizării cu furnizorul; PK `sync_id` | `sync_id`; `provider`; `started_at`; `finished_at`; `status`; `records_received`; `records_accepted`; `error_code` – poate lipsi |

### 1.2 Reguli pentru valori lipsă

- Câmpurile de identificare, simbolul, numele și prețurile acceptate nu pot lipsi.
- `sector`, `error_code` și `finished_at` pot lipsi când nu sunt disponibile sau sincronizarea este în curs.
- `volume` poate lipsi dacă furnizorul nu îl transmite.
- `source_time` și `accepted_at` sunt obligatorii pentru prețurile acceptate.
- `delayed` este întotdeauna `true` sau `false`.
- Prețurile invalide nu sunt salvate ca `accepted_price`.
- `owner_subject` este preluat exclusiv din tokenul autentificat, nu din request.

### 1.3 Relații și cardinalitate

```mermaid
erDiagram
    EXTERNAL_USER ||--o{ WATCHLIST_ITEM : owns
    STOCK ||--o{ WATCHLIST_ITEM : included_in
    STOCK ||--o{ ACCEPTED_PRICE : has
    STOCK ||--o{ DAILY_PRICE : has
    PROVIDER_SYNC ||--o{ ACCEPTED_PRICE : accepts

    EXTERNAL_USER {
        string subject PK
    }
    STOCK {
        string stock_id PK
        string symbol UK
        string name
        string exchange
        string currency
        string sector
        boolean active
        datetime created_at
    }
    ACCEPTED_PRICE {
        string price_id PK
        string stock_id FK
        decimal price
        string currency
        datetime source_time
        datetime accepted_at
        string provider
        boolean delayed
    }
    DAILY_PRICE {
        string stock_id PK,FK
        date trading_date PK
        decimal open
        decimal high
        decimal low
        decimal close
        integer volume
        string currency
        datetime source_time
        datetime accepted_at
    }
    WATCHLIST_ITEM {
        string watchlist_item_id PK
        string owner_subject FK
        string stock_id FK
        datetime added_at
    }
    PROVIDER_SYNC {
        string sync_id PK
        string provider
        datetime started_at
        datetime finished_at
        string status
        integer records_received
        integer records_accepted
        string error_code
    }
```

`EXTERNAL_USER` este o identitate externă reprezentată conceptual, nu un tabel administrat de Dashboard. Utilizatorul deține zero sau mai multe elemente Watchlist. Un Stock poate apărea în mai multe Watchlist-uri.

### 1.4 Valori derivate și prospețime

Nu se stochează ca fapte independente:
- `watchlist_count` – calculat din numărul elementelor Watchlist.
- `change_percent` – calculat din prețul curent și prețul de referință.
- `trending_rank` – calculat la generarea listei.
- `freshness` – calculat din diferența dintre timpul curent și `source_time`.

Politica de prospețime păstrează timpii separați:
- `source_time`: timpul raportat de furnizor.
- `accepted_at`: momentul acceptării în Market Data Store.
- `cached_at`: momentul scrierii în cache; nu este câmp durabil al modelului de bază.

Un preț este `fresh` până la 5 secunde, `stale` între 5 și 30 secunde și expirat după 30 secunde. Un preț stale poate fi afișat cu avertizare; după expirare, API-ul nu îl prezintă ca preț curent. Politica este evaluată folosind `source_time`, nu TTL-ul Redis.

### 1.5 Trending ranking

Lista Trending este calculată din date publice. Clasarea folosește schimbarea procentuală absolută pe parcursul zilei, combinată cu volumul relativ. Sunt excluse instrumentele inactive și cele fără date valide. La egalitate, ordinea este după simbol, alfabetic. `trending_rank` este derivat și nu este stocat în `stock`.

---

## 2. Endpoint-urile API

### 2.1 Inventarul endpoint-urilor

Base URL: `https://api.investdash.example.com/api/v1`

| Acțiune | Method și path | Parametri / body | Succes | Acces |
|---|---|---|---|---|
| Market overview | `GET /market/overview` | `region` opțional | `200` | Public |
| Trending Stocks | `GET /stocks/trending` | `limit`, `page_token` | `200` | Public |
| Filtrare Stocks | `GET /stocks` | `q`, `exchange`, `sector`, `active`, `limit`, `page_token` | `200` | Public |
| Căutare după nume/simbol | `GET /stocks` | `q` obligatoriu pentru căutare | `200` | Public |
| Detalii Stock | `GET /stocks/{symbol}` | `symbol` în path | `200` | Public |
| Ultimul preț acceptat | `GET /stocks/{symbol}/price` | `symbol` în path | `200` | Public |
| Istoric zilnic | `GET /stocks/{symbol}/history` | `from`, `to`, `limit`, `page_token` | `200` | Public |
| Citire Watchlist | `GET /me/watchlist` | `limit`, `page_token` | `200` | Privat |
| Adăugare Stock în Watchlist | `POST /me/watchlist` | `{ "symbol": "AAPL" }` | `201` | Privat |
| Eliminare Stock din Watchlist | `DELETE /me/watchlist/{symbol}` | `symbol` în path | `204` | Privat |

### 2.2 Politici comune

**Versiune:** versiunea majoră este în URL (`/api/v1`). Adăugarea unui câmp opțional este compatibilă. Schimbarea tipului unui câmp existent sau eliminarea lui este breaking change și necesită o versiune majoră nouă.

**Autentificare:** Bearer JWT transmis în header-ul `Authorization`. Endpoint-urile publice nu necesită autentificare. Pentru `/me/watchlist`, `owner_subject` este extras din claim-ul `sub`. Clientul nu poate specifica proprietarul.

**Autorizare:** fiecare citire sau modificare privată filtrează după `owner_subject` din token. Un element al altui utilizator nu poate fi citit sau șters.

**Paginare:** `limit` implicit `20`, minim `1`, maxim `100`. `page_token` este opac și este returnat în `next_page_token`. Ordinea este deterministă. Clientul continuă până când `next_page_token` lipsește sau este `null`.

**Rate limiting:** la depășirea limitei se returnează `429 Too Many Requests`, cu `Retry-After`. Clientul așteaptă timpul indicat și reîncearcă folosind backoff exponențial cu jitter.

### 2.3 Validare și răspunsuri

- `symbol`: 1–12 caractere, litere mari, cifre, punct sau cratimă.
- `q`: 1–100 caractere după eliminarea spațiilor de la capete.
- `limit`: întreg între 1 și 100.
- `from` și `to`: date ISO `YYYY-MM-DD`; `from` nu poate fi după `to`.
- `exchange`, `sector` și `active` sunt filtre opționale.
- `POST /me/watchlist` acceptă numai `symbol`; câmpurile server-controlled nu sunt acceptate.
- Adăugarea unui simbol inexistent returnează `404`; adăugarea repetată returnează `409`.

Format comun de eroare:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid input.",
    "details": [
      {
        "field": "limit",
        "reason": "Must be between 1 and 100."
      }
    ],
    "request_id": "req_01JEXAMPLE"
  }
}
```

Statusuri folosite:
- `200` – citire reușită.
- `201` – element creat.
- `204` – element eliminat.
- `400` – input invalid.
- `401` – token lipsă sau invalid.
- `404` – Stock sau resursă inexistentă.
- `409` – element deja existent.
- `429` – limită de cereri depășită.
- `503` – sursa de date indisponibilă.

### 2.4 Exemple JSON

**Market overview – `GET /market/overview`**

```json
{
  "market_status": "open",
  "region": "US",
  "indices": [
    {
      "symbol": "SPX",
      "name": "S&P 500",
      "value": 6012.50,
      "change_percent": 0.82
    }
  ],
  "as_of": "2026-12-08T14:30:00Z"
}
```

**Trending – `GET /stocks/trending?limit=2`**

```json
{
  "items": [
    {
      "symbol": "NVDA",
      "name": "NVIDIA Corporation",
      "price": 145.20,
      "change_percent": 3.42,
      "trending_rank": 1,
      "freshness": "fresh"
    },
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "price": 250.50,
      "change_percent": 1.25,
      "trending_rank": 2,
      "freshness": "fresh"
    }
  ],
  "next_page_token": null
}
```

**Filtrare – `GET /stocks?exchange=NASDAQ&sector=Technology&limit=2`**

```json
{
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "active": true
    },
    {
      "symbol": "MSFT",
      "name": "Microsoft Corporation",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "active": true
    }
  ],
  "next_page_token": "eyJvZmZzZXQiOjJ9"
}
```

**Rezultat gol – `GET /stocks?q=unknown-company`**

```json
{
  "items": [],
  "next_page_token": null
}
```

**Detalii Stock – `GET /stocks/AAPL`**

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "exchange": "NASDAQ",
  "currency": "USD",
  "sector": "Technology",
  "active": true
}
```

**Ultimul preț – `GET /stocks/AAPL/price`**

```json
{
  "symbol": "AAPL",
  "price": 250.50,
  "currency": "USD",
  "source_time": "2026-12-08T14:29:58Z",
  "accepted_at": "2026-12-08T14:29:59Z",
  "freshness": "fresh",
  "delayed": false
}
```

**Istoric – `GET /stocks/AAPL/history?from=2026-12-01&to=2026-12-08`**

```json
{
  "symbol": "AAPL",
  "currency": "USD",
  "items": [
    {
      "trading_date": "2026-12-08",
      "open": 248.10,
      "high": 251.00,
      "low": 247.90,
      "close": 250.50,
      "volume": 42000000
    }
  ],
  "next_page_token": null
}
```

**Watchlist – `GET /me/watchlist`**

```json
{
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "added_at": "2026-12-01T10:00:00Z"
    }
  ],
  "next_page_token": null
}
```

**Adăugare – `POST /me/watchlist`**

Request:

```json
{
  "symbol": "AAPL"
}
```

Response `201`:

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "added_at": "2026-12-08T14:35:00Z"
}
```

**Eliminare – `DELETE /me/watchlist/AAPL`**

Response: `204 No Content`.

---

## 3. OpenAPI și definițiile sursă

OpenAPI este generat din definițiile FastAPI din `app/main.py`. Handler-ele sunt stub-uri didactice și întorc exemple statice; logica reală de persistență, integrarea cu Market Data Store și verificarea JWT trebuie conectate ulterior.

Fișiere:
- `app/main.py` – rute, modele, validări, răspunsuri și scheme OpenAPI.
- `requirements.txt` – dependențe.
- `generate_openapi.py` – generează `openapi.json`.
- `openapi.json` – documentul OpenAPI generat.

Comenzi:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
python generate_openapi.py
uvicorn app.main:app --reload
```

Viewer:
1. Deschide `http://127.0.0.1:8000/docs` pentru Swagger UI.
2. Sau importă `openapi.json` în https://editor.swagger.io/.
3. Verifică endpoint-urile, modelele, exemplele, răspunsul gol și schema de eroare.

**Verificare document:** documentul este generat prin `app.openapi()` din codul FastAPI. Comanda de generare este `python generate_openapi.py`. Pentru predare, deschide documentul în viewer și atașează o captură de ecran din mediul tău local.

---

## 4. Fluxul clientului

Base URL: `https://api.investdash.example.com/api/v1`

Pentru endpoint-urile private se transmite:

```http
Authorization: Bearer <JWT>
```

### 4.1 Apeluri în ordine

**1. Deschiderea listei Trending**

```http
GET /stocks/trending?limit=20
```

Răspuns: lista de simboluri, prețuri, variații și clasament.

**2. Deschiderea detaliilor unui Stock**

```http
GET /stocks/AAPL
```

Răspuns: nume, simbol, bursă, sector și monedă.

**3. Încărcarea ultimului preț acceptat**

```http
GET /stocks/AAPL/price
```

Răspuns: preț, `source_time`, `accepted_at`, `freshness` și `delayed`.

**4. Încărcarea istoricului zilnic**

```http
GET /stocks/AAPL/history?from=2026-12-01&to=2026-12-08&limit=30
```

Răspuns: punctele istorice necesare graficului.

**5. Adăugarea în Watchlist (dacă utilizatorul apasă Add)**

```http
POST /me/watchlist
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "symbol": "AAPL"
}
```

Răspuns: `201 Created` cu simbolul și `added_at`.

**6. Reîncărcarea Watchlist-ului (la deschiderea secțiunii Watchlist)**

```http
GET /me/watchlist?limit=20
Authorization: Bearer <JWT>
```

**7. Eliminarea din Watchlist (dacă utilizatorul apasă Remove)**

```http
DELETE /me/watchlist/AAPL
Authorization: Bearer <JWT>
```

Răspuns: `204 No Content`.

### 4.2 Comportamentul UI

- **Loading:** se afișează skeleton/loading indicator.
- **Success:** se afișează lista, detaliile, prețul și graficul.
- **Listă goală:** mesaj „Nu există rezultate pentru criteriile selectate”.
- **Eroare:** mesaj clar și opțiune Retry.
- **401:** utilizatorul este redirecționat către autentificare.
- **429:** clientul respectă `Retry-After` și reîncearcă cu backoff.
- **503:** se afișează indisponibilitatea temporară; un preț stale se marchează explicit dacă politica de prospețime permite afișarea.

---

## 5. Concluzie

În Lab 5 am definit modelul de date pentru Stock, prețuri, istoric, Watchlist și sincronizarea furnizorului. Am stabilit endpoint-urile REST versionate, regulile de autentificare, autorizare, paginare și erori. Definițiile FastAPI generează documentul OpenAPI, care poate fi verificat în Swagger UI sau Swagger Editor.

Modelul păstrează separat datele publice de datele private ale utilizatorului și menține distincția dintre timpul furnizorului, timpul acceptării și prospețimea cache-ului.
