# Lab 4 -- Scale the Dashboard Read Path

**Student:** Reul Alexei\
**Grupa:** INFA-241\
**Disciplina:** System Design

------------------------------------------------------------------------

## 1. Scalarea serviciului și rutarea cererilor

### 1.1 Calculul instanțelor Dashboard

Date inițiale: - Cereri Stock Price: 600 RPS - Buffer de capacitate:
20% - Capacitatea unei instanțe: 250 RPS

Capacitatea necesară cu buffer:

`600 × 1.20 = 720 RPS`

Pentru a păstra capacitatea după oprirea unei instanțe:

`720 / 250 = 2.88`

Sunt necesare minimum 3 instanțe funcționale după defectare. Prin
urmare, avem nevoie de **4 instanțe Dashboard** în total.

-   4 instanțe: 1000 RPS.
-   După oprirea uneia: 750 RPS.
-   Capacitatea rămasă acoperă ținta de 720 RPS.

### 1.2 Load Balancer

Am ales **L7 Load Balancer cu metoda Least Connections**.

Avantaje: - Distribuie cererile către instanțele cu mai puține conexiuni
active. - Permite Health Checks. - Poate elimina automat instanțele
indisponibile. - Este potrivit pentru cereri HTTP/HTTPS.

Limitare: numărul conexiunilor nu reflectă întotdeauna consumul CPU sau
complexitatea fiecărei cereri.

### 1.3 Persistența datelor

Date care trebuie să supraviețuiască pierderii unei instanțe: - Datele
utilizatorilor. - Istoricul investițiilor și tranzacțiilor. - Prețurile
acceptate și timpul furnizorului. - Setările și preferințele
utilizatorilor.

Date temporare care pot rămâne în memoria locală: - Cache L1. -
Rezultate temporare ale cererilor. - Date temporare de procesare.

Pierderea cache-ului local nu trebuie să afecteze corectitudinea
sistemului.

------------------------------------------------------------------------

## 2. Scalarea Market Data Store

Arhitectura include: - Load Balancer. - 4 instanțe Dashboard. - Redis
pentru cache distribuit. - Database Leader pentru scrieri și citiri care
necesită cea mai recentă valoare. - Database Read Replicas pentru
citirile publice.

### Container View

``` mermaid
flowchart TD
    U[Browser / User]
    LB[L7 Load Balancer]

    subgraph Dashboard["Dashboard Service"]
        D1[Dashboard Instance 1]
        D2[Dashboard Instance 2]
        D3[Dashboard Instance 3]
        D4[Dashboard Instance 4]
    end

    R[(Redis Cache)]

    subgraph Store["Market Data Store"]
        L[(Database Leader)]
        R1[(Read Replica 1)]
        R2[(Read Replica 2)]
    end

    P[Market Data Provider]

    U --> LB
    LB --> D1
    LB --> D2
    LB --> D3
    LB --> D4

    D1 --> R
    D2 --> R
    D3 --> R
    D4 --> R

    D1 --> R1
    D2 --> R2
    D3 --> R1
    D4 --> R2

    P --> L
    L --> R1
    L --> R2
```

Leader-ul gestionează scrierile, iar replicile preiau citirile publice.
Redis este comun tuturor instanțelor Dashboard.

------------------------------------------------------------------------

## 3. Cache pentru două tipuri de citiri publice

Am ales două cazuri: 1. Stock Price 2. History

Ambele rezultate sunt publice și nu conțin date private ale
utilizatorilor.

### 3.1 Stock Price Cache

**Problema:** Aceleași prețuri sunt solicitate repetat de mai mulți
utilizatori. Cache-ul reduce citirile repetate din baza de date.

  Decizie       Configurare
  ------------- ------------------------------------------------
  Key           `stock:price:AAPL:USD`
  Value         Preț, simbol, currency, source_time, cached_at
  Source        Market Data Store
  L1 lifetime   2 secunde
  Fresh         5 secunde
  Stale         30 secunde
  Expiry        60 secunde
  Strategie     Stale-While-Revalidate

**Funcționare:** - L1 Hit: rezultatul este returnat direct. - L1 Miss:
se verifică Redis. - Redis Hit: rezultatul este copiat în L1 și
returnat. - Redis Miss: se citește Market Data Store și se completează
ambele cache-uri. - Source Failure: se returnează ultima valoare stale
dacă este permisă; altfel, eroare temporară.

#### Mermaid -- Stock Price Cache Sequence

``` mermaid
sequenceDiagram
    participant U as User
    participant D as Dashboard
    participant L1 as Local Memory
    participant R as Redis
    participant DB as Market Data Store

    U->>D: Request Stock Price
    D->>L1: GET stock:price:AAPL:USD

    alt L1 Hit
        L1-->>D: Fresh value
    else L1 Miss
        D->>R: GET stock:price:AAPL:USD

        alt Redis Hit
            R-->>D: Cached value
            D->>L1: SET L1
        else Redis Miss
            D->>DB: Read accepted price

            alt Source Available
                DB-->>D: Price + source_time
                D->>R: SET Redis with TTL
                D->>L1: SET L1
            else Source Unavailable
                DB-->>D: Error
                D-->>U: 503 or allowed stale value
            end
        end
    end

    opt Stale value available
        D-->>U: Return stale price
        D->>DB: Background refresh
        DB-->>D: Refresh failed
        Note over D: Keep stale value until hard expiry
    end

    D-->>U: Return price
```

### 3.2 History Cache

**Problema:** Istoricul prețurilor pentru același simbol și aceeași
perioadă poate fi solicitat repetat. Cache-ul reduce interogările și
procesarea repetată a rezultatelor.

  Decizie       Configurare
  ------------- -----------------------------------
  Key           `stock:history:AAPL:1D:30D:USD`
  Value         Lista prețurilor și timpul sursei
  Source        Market Data Store
  L1 lifetime   30 secunde
  Fresh         5 minute
  Stale         1 oră
  Expiry        24 ore
  Strategie     Stale-While-Revalidate

Cheia conține toate filtrele care modifică rezultatul: simbol, interval,
perioadă și monedă.

**Funcționare:** - L1 Hit: returnează istoricul din memoria locală. - L1
Miss: verifică Redis. - Redis Hit: copiază rezultatul în L1. - Redis
Miss: citește istoricul din baza de date și completează cache-urile. -
Source Failure: returnează istoricul stale dacă se află în limita
permisă; în caz contrar, afișează eroare temporară.

#### Mermaid -- History Cache Sequence

``` mermaid
sequenceDiagram
    participant U as User
    participant D as Dashboard
    participant L1 as Local Memory
    participant R as Redis
    participant DB as Market Data Store

    U->>D: Request History
    D->>L1: GET history key

    alt L1 Hit
        L1-->>D: Fresh history
    else L1 Miss
        D->>R: GET history key

        alt Redis Hit
            R-->>D: Cached history
            D->>L1: SET L1
        else Redis Miss
            D->>DB: Read historical prices

            alt Source Available
                DB-->>D: Historical data
                D->>R: SET Redis with TTL
                D->>L1: SET L1
            else Source Unavailable
                DB-->>D: Error
                D-->>U: 503 or allowed stale history
            end
        end
    end

    opt Stale history available
        D-->>U: Return stale history
        D->>DB: Background refresh
        DB-->>D: Refresh failed
        Note over D: Keep stale history until expiry
    end

    D-->>U: Return history
```

------------------------------------------------------------------------

## 4. Cache Warmup și fallback

### 4.1 Pre-warming

Înainte de deschiderea pieței, sistemul încarcă un număr limitat de
chei: - Cele mai populare simboluri (AAPL, MSFT, GOOGL). - Indicii
principali. - Cele mai solicitate intervale de istoric. - Date publice
utilizate frecvent în Dashboard.

După recuperarea Redis, warmup-ul se execută din nou, folosind baza de
date ca sursă.

Nu se încarcă toate combinațiile posibile de filtre și simboluri.

### 4.2 Reguli de fallback

-   Dacă warmup-ul este incomplet, utilizatorul primește datele
    disponibile din cache sau date obținute din sursa durabilă.
-   Dacă sursa este indisponibilă, se poate returna o valoare stale
    numai în limita definită.
-   Dacă toate capacitățile de fallback sunt ocupate, cererile noi sunt
    limitate prin rate limiting și o coadă cu dimensiune limitată.
-   Dacă nu există date valide, utilizatorul primește mesajul: **„Datele
    sunt temporar indisponibile. Încercați din nou."**
-   Nu se returnează valori inventate sau date expirate fără avertizare.

Warmup-ul nu presupune existența unui anumit procent de cache hits.

------------------------------------------------------------------------

## 5. Implementarea Redis Cache

Conexiunea se verifică prin:

``` bash
redis-cli PING
```

Răspuns:

``` text
PONG
```

### 5.1 Stock Price -- Redis Commands

**Pasul 1 -- Verificăm cheia:**

``` bash
redis-cli GET stock:price:AAPL:USD
```

Rezultat:

``` text
(nil)
```

**Pasul 2 -- Citim sursa durabilă și salvăm rezultatul în Redis:**

Exemplu JSON:

``` json
{
  "symbol": "AAPL",
  "price": 250.50,
  "currency": "USD",
  "source_time": "2026-12-08T08:45:00Z",
  "cached_at": "2026-12-08T08:45:02Z"
}
```

Comandă:

``` bash
redis-cli SET stock:price:AAPL:USD '{"symbol":"AAPL","price":250.50,"currency":"USD","source_time":"2026-12-08T08:45:00Z","cached_at":"2026-12-08T08:45:02Z"}' EX 60
```

**Pasul 3 -- Verificăm rezultatul:**

``` bash
redis-cli GET stock:price:AAPL:USD
redis-cli TTL stock:price:AAPL:USD
```

TTL va fi o valoare între 0 și 60 secunde.

### 5.2 History -- Redis Commands

**Pasul 1 -- Verificăm cheia:**

``` bash
redis-cli GET stock:history:AAPL:1D:30D:USD
```

Rezultat:

``` text
(nil)
```

**Pasul 2 -- Citim istoricul din Market Data Store și îl salvăm:**

Exemplu JSON:

``` json
{
  "symbol": "AAPL",
  "interval": "1D",
  "period": "30D",
  "currency": "USD",
  "prices": [
    {"date": "2026-12-06", "close": 248.50},
    {"date": "2026-12-07", "close": 249.80},
    {"date": "2026-12-08", "close": 250.50}
  ],
  "source_as_of": "2026-12-08T08:45:00Z",
  "cached_at": "2026-12-08T08:45:02Z"
}
```

Comandă:

``` bash
redis-cli SET stock:history:AAPL:1D:30D:USD '{"symbol":"AAPL","interval":"1D","period":"30D","currency":"USD","prices":[{"date":"2026-12-06","close":248.50},{"date":"2026-12-07","close":249.80},{"date":"2026-12-08","close":250.50}],"source_as_of":"2026-12-08T08:45:00Z","cached_at":"2026-12-08T08:45:02Z"}' EX 86400
```

**Pasul 3 -- Verificăm rezultatul:**

``` bash
redis-cli GET stock:history:AAPL:1D:30D:USD
redis-cli TTL stock:history:AAPL:1D:30D:USD
```

TTL va fi o valoare între 0 și 86400 secunde.

### 5.3 Redis Persistence

Am ales **No Disk Persistence**.

Motiv: - Redis este utilizat doar pentru cache. - Datele importante sunt
păstrate în Market Data Store. - După restart, Redis poate fi gol. -
Cache-ul se reconstruiește automat la cereri sau prin warmup.

**Important:** TTL indică timpul rămas până la expirarea cheii Redis, nu
prospețimea datelor din sursă.

De exemplu, o cheie poate avea TTL de 50 secunde, dar prețul
furnizorului să fie deja întârziat. Din acest motiv, verificăm separat
`source_time` și `cached_at`.

------------------------------------------------------------------------

## 6. Concluzie

În acest laborator am aplicat conceptele de scalare orizontală și
caching pentru Personal Investment Dashboard.

Principalele rezultate: - 4 instanțe Dashboard pentru 720 RPS și
toleranță la pierderea unei instanțe. - L7 Load Balancer cu Least
Connections. - Market Data Store cu Leader și Read Replicas. - Două
niveluri de cache: Local Memory (L1) și Redis. - Două cazuri de
utilizare: Stock Price și History. - Cache Warmup și mecanisme de
fallback. - Redis fără persistență pe disc, deoarece datele sunt
reconstruibile din sursa durabilă.

Arhitectura permite gestionarea unui număr mai mare de cereri, reduce
încărcarea bazei de date și păstrează disponibilitatea serviciului în
cazul unor defecțiuni.
