# FEATURE-DESIGN.md
# Feature Design – Stock Price Read Path

**Student:** Reul Alexei  
**Grupa:** INFA-241  
**Sistem:** Personal Investment Dashboard  
**Status:** Propunere pentru review  
**Versiune:** 1.0

---

## 1. Scop și motiv

Acest document descrie citirea ultimului preț acceptat pentru un Stock prin Dashboard. Feature-ul merită un design de nivel mediu deoarece implică mai multe instanțe Dashboard, două niveluri de cache, read replicas, sursa durabilă, reguli de prospețime și comportament la indisponibilitate.

### 1.1 În scop

- Endpoint: `GET /api/v1/stocks/{symbol}/price`.
- Cache L1 în memoria instanței Dashboard.
- Redis comun.
- Citire din Market Data Store când ambele cache-uri au miss.
- Returnarea indicatorului `freshness` și a timpilor `source_time`, `accepted_at`.
- Fallback limitat la date stale, conform politicii.

### 1.2 În afara scopului

- Colectarea datelor de la provider.
- Istoricul zilnic.
- Watchlist.
- Tranzacționare și recomandări.
- Streaming live.

---

## 2. Cerințe și reguli

### MUST
- Prețul returnat trebuie să provină dintr-un `accepted_price`.
- Sistemul trebuie să păstreze separat `source_time` și `accepted_at`.
- Cache key-ul trebuie să includă simbolul și moneda.
- Cache-ul trebuie să poată fi reconstruit din Market Data Store.
- Redis indisponibil nu trebuie să provoace pierderea datelor durabile.
- Un preț expirat nu trebuie prezentat ca fiind curent.

### SHOULD
- L1 să aibă un TTL scurt.
- Redis să folosească TTL și să fie încălzit pentru simbolurile populare.
- Cererile simultane pentru aceeași cheie să fie grupate pentru a limita cache stampede.
- Răspunsul să includă `freshness` și `delayed`.

### MUST NOT
- Să se considere TTL-ul Redis drept dovadă de prospețime.
- Să se citească providerul direct pentru fiecare Browser request.
- Să se returneze un preț stale fără marcarea lui.
- Să se folosească cache public pentru informații private.

---

## 3. Componente și responsabilități

| Componentă | Responsabilitate |
|---|---|
| Browser | Cere prețul și afișează valoarea și freshness |
| L7 Load Balancer | Trimite cererea către o instanță ready |
| Dashboard API | Validează simbolul, execută cache lookup și construiește răspunsul |
| L1 Local Memory | Cache rapid, per instanță, cu expirare scurtă |
| Redis | Cache distribuit, comun instanțelor |
| Market Data Store Read Replica | Citește ultimul preț acceptat pentru citirile publice |
| Market Data Store Leader | Păstrează scrierile acceptate; rezervat citirilor ce necesită latest value |

### 3.1 Cache key și valoare

Cheie:

```text
stock:price:{symbol}:{currency}
```

Exemplu:

```text
stock:price:AAPL:USD
```

Valoare JSON:

```json
{
  "symbol": "AAPL",
  "price": 250.50,
  "currency": "USD",
  "source_time": "2026-12-08T14:29:58Z",
  "accepted_at": "2026-12-08T14:29:59Z",
  "cached_at": "2026-12-08T14:30:00Z",
  "delayed": false
}
```

- `source_time`: timpul furnizorului.
- `accepted_at`: momentul salvării ca preț acceptat.
- `cached_at`: momentul scrierii în cache.
- Nu există identificator de utilizator în cheie sau valoare; prețul este public.

### 3.2 Sursa durabilă

`accepted_price` din Market Data Store. Read replica este folosită pentru citirea publică de rutină. Leader-ul este rezervat scrierilor și citirilor care au nevoie de ultima valoare acceptată.

---

## 4. Politica de cache și freshness

| Nivel / regulă | Stock Price |
|---|---|
| L1 lifetime | 2 secunde |
| Redis TTL | 60 secunde |
| Fresh | `source_time` cu vârsta ≤ 5 secunde |
| Stale permis | vârsta > 5 secunde și ≤ 30 secunde |
| Hard expiry | vârsta > 30 secunde |
| Sursa | `accepted_price` |

Politica de freshness este calculată din `source_time`, nu din `cached_at` sau TTL Redis.

**Regulă:** TTL Redis de 60 secunde controlează eliminarea copiei cache. Nu înseamnă că sursa a furnizat date proaspete în ultimele 60 secunde. La fiecare citire, Dashboard verifică vârsta `source_time`.

### 4.1 Comportamentul răspunsului

- Fresh: HTTP `200`, `freshness: "fresh"`.
- Stale permis: HTTP `200`, `freshness: "stale"` și `delayed: true` dacă politica/sursa indică întârziere.
- Hard expired sau fără valoare: nu se prezintă ca preț curent; dacă sursa este indisponibilă, HTTP `503`.
- Stock necunoscut: HTTP `404`.

---

## 5. Flux normal

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant LB as L7 Load Balancer
    participant D as Dashboard Instance
    participant L1 as Local Memory
    participant R as Redis
    participant DB as Market Data Store

    U->>B: Deschide pagina Stock
    B->>LB: GET /api/v1/stocks/AAPL/price
    LB->>D: Route către instanță ready
    D->>L1: GET stock:price:AAPL:USD

    alt L1 hit
        L1-->>D: Cached price
    else L1 miss
        D->>R: GET stock:price:AAPL:USD
        alt Redis hit
            R-->>D: Cached price
            D->>L1: Fill L1 (2s)
        else Redis miss
            D->>DB: Read latest accepted price
            DB-->>D: Price + source_time + accepted_at
            D->>R: SET JSON EX 60
            D->>L1: Fill L1 (2s)
        end
    end

    D->>D: Calculate freshness from source_time
    D-->>B: 200 + price + freshness
    B-->>U: Afișează prețul și statusul
```

Punctul de succes este răspunsul HTTP valid construit dintr-o valoare acceptată și etichetat cu freshness corect.

---

## 6. Eșec și recuperare

### 6.1 Redis indisponibil

1. Dashboard încearcă L1.
2. La L1 miss, Redis nu răspunde.
3. Dashboard citește Market Data Store Read Replica.
4. Dacă sursa este disponibilă, returnează prețul și încearcă să repopuleze cache-urile când Redis revine.
5. Dacă sursa nu este disponibilă, folosește numai un preț stale în limita de 30 secunde.
6. Fără valoare eligibilă, răspunde `503`.

### 6.2 Redis gol după restart / market open

- Redis este tratat ca un cache miss, nu ca o pierdere de date.
- Se face warmup pentru un set limitat de simboluri populare.
- Cererile care nu găsesc cheia folosesc read replica.
- Cererile simultane pentru aceeași cheie sunt grupate (single-flight) și fallback-ul este limitat.
- Dacă limita de fallback este atinsă, cererea primește `503` cu mesaj temporar; nu se suprasolicită baza de date.

### 6.3 Sequence – eșec și fallback

```mermaid
sequenceDiagram
    actor U as User
    participant D as Dashboard
    participant L1 as Local Memory
    participant R as Redis
    participant DB as Market Data Store

    U->>D: GET Stock Price
    D->>L1: GET key
    L1-->>D: Miss
    D->>R: GET key
    R--xD: Redis unavailable / miss

    alt Durable source available
        D->>DB: Read accepted price
        DB-->>D: Accepted price
        D->>D: Check source_time
        D-->>U: 200 fresh or allowed stale
        opt Redis recovered
            D->>R: SET value EX 60
        end
    else Durable source unavailable
        D->>D: Check eligible stale copy
        alt Stale age <= 30s
            D-->>U: 200 stale + warning
        else No eligible value
            D-->>U: 503 Service Unavailable
        end
    end
```

---

## 7. Alternative și decizie

### Alternativa A – L1 + Redis + Read Replica

- L1 per instanță cu lifetime 2 secunde.
- Redis comun cu TTL 60 secunde.
- La două miss-uri se citește read replica.
- `source_time` este verificat la servire.

### Alternativa B – Redis + Read Replica, fără L1

- Fiecare instanță verifică Redis.
- La Redis miss/unavailable se citește read replica.
- Nu există cache local per instanță.

| Criteriu | Alternativa A | Alternativa B |
|---|---|---|
| Latență la hit repetat | Mai mică | Mai mare |
| Cereri către Redis | Mai puține | Mai multe |
| Complexitate | Mai mare, L1 separat pe instanțe | Mai mică |
| Consistență între instanțe | Poate exista diferență de maximum TTL L1 | Mai uniformă |
| Redis indisponibil | L1 poate servi temporar | Fallback imediat la DB |

**Decizie:** Alegem Alternativa A pentru că reduce latența și presiunea pe Redis pentru simbolurile solicitate frecvent. Dezavantajul este consistența temporar diferită între instanțe; TTL-ul L1 de 2 secunde și verificarea `source_time` limitează riscul.

---

## 8. Concurență, protecție și observabilitate

- **Single-flight:** o singură citire durabilă pentru aceeași cheie în cadrul unei instanțe; la nivel distribuit se poate folosi un lock Redis cu expirare scurtă, fără a-l considera mecanism de corectitudine.
- **Fallback limit:** număr maxim configurat de citiri concurente către replica; cererile peste limită primesc `503` sau sunt respinse controlat.
- **Timeout:** toate apelurile Redis și DB au timeout; nu se așteaptă nelimitat.
- **Metrici:** L1 hit/miss, Redis hit/miss/error, DB fallback count, source age, răspunsuri stale, `503`, latență p50/p95/p99.
- **Loguri:** request ID, symbol, rezultat cache și sursa folosită; fără tokenuri sau date private.
- **Alertare:** creșterea source age, replication lag, cache miss storm și erori repetate DB.

---

## 9. Teste de acceptare

1. L1 hit returnează prețul fără acces la Redis sau DB.
2. L1 miss + Redis hit returnează valoarea din Redis și umple L1.
3. Miss în ambele cache-uri citește `accepted_price` și completează cache-urile.
4. Redis gol după restart nu produce pierdere de date.
5. Redis indisponibil permite fallback controlat la read replica.
6. Prețul cu `source_time` de 4 secunde este `fresh`.
7. Prețul cu `source_time` de 20 secunde este `stale`.
8. Prețul cu `source_time` de 40 secunde nu este prezentat ca preț curent.
9. Dacă DB și cache-urile nu au valoare eligibilă, API răspunde `503`.
10. Cheia cache nu conține date private ale utilizatorului.

---

## 10. Întrebări deschise

| Întrebare | Owner | Acțiune |
|---|---|---|
| Providerul oferă timestamp cu precizie suficientă? | Data Engineer | Confirmă formatul și semnificația `source_time` |
| Care este replication lag maxim acceptabil? | Database Engineer | Măsoară și stabilește prag |
| Care este limita de fallback RPS? | Backend / SRE | Test de încărcare cu Redis gol și indisponibil |
| Ce simboluri intră în warmup? | Product Owner | Definește lista pe baza utilizării și volumului |

Aceste valori trebuie confirmate înainte de lansare. Până atunci, pragurile din document sunt ipoteze de laborator.

---

## 11. Relația cu documentul de sistem

Acest feature implementează citirea publică Stock Price descrisă în `SYSTEM-DESIGN.md`. Respectă aceeași arhitectură: Dashboard stateless, L7 Load Balancer, L1 local, Redis distribuit și Market Data Store cu leader și read replicas.
