# SYSTEM-DESIGN.md
# Personal Investment Dashboard – High-Level System Design

**Student:** Reul Alexei  
**Grupa:** INFA-241  
**Disciplina:** System Design  
**Status:** Propunere pentru review  
**Versiune:** 1.0

---

## 1. Problemă și scop

### 1.1 Problema

Utilizatorii au nevoie de o aplicație web în care să poată urmări evoluția pieței, căuta acțiuni și consulta prețuri și istoricul zilnic. Utilizatorii autentificați pot administra o listă personală de acțiuni (Watchlist).

### 1.2 Promisiunea produsului

Personal Investment Dashboard oferă informații publice despre piață și o Watchlist privată, cu date provenite de la un furnizor extern, validate și păstrate în Market Data Store. Aplicația indică prospețimea datelor și nu prezintă date întârziate ca fiind în timp real.

### 1.3 Actori

- **Vizitator:** consultă overview, trending, caută și deschide Stocks.
- **Utilizator autentificat:** poate consulta și modifica propria Watchlist.
- **Market Data Provider:** furnizează cotații și date istorice.
- **Operator:** monitorizează colectarea, disponibilitatea și erorile sistemului.

### 1.4 Obiective și non-obiective

**Obiective:**
- Market overview, trending, filtrare și căutare după nume sau simbol.
- Detalii Stock, ultimul preț acceptat și istoric zilnic.
- Citire, adăugare și eliminare Stock din Watchlist.
- Colectare, validare și păstrare a datelor de piață.
- Scalare orizontală și toleranță la pierderea unei instanțe Dashboard.

**În afara scopului:**
- Plasarea ordinelor și tranzacționarea.
- Holdings, profit și pierdere.
- SSE / streaming live.
- Partajarea publică a Watchlist-ului.
- Recomandări financiare.

### 1.5 Constrângeri

- Datele furnizorului pot fi întârziate, invalide, limitate prin rate limit sau indisponibile.
- Cache-urile pot fi goale sau indisponibile.
- Cache-ul nu este sursă de adevăr.
- Identitatea utilizatorului este gestionată de un serviciu extern de autentificare.
- Datele private ale Watchlist-ului nu se cache-uiesc într-un cache public comun.

---

## 2. Cerințe funcționale

### MUST
- Sistemul MUST afișa Market Overview și lista Trending.
- Sistemul MUST permite căutarea și filtrarea Stocks după parametri acceptați.
- Sistemul MUST afișa detaliile Stock, ultimul preț acceptat și istoricul zilnic.
- Sistemul MUST permite utilizatorului autentificat să citească, adauge și elimine elemente din propria Watchlist.
- Sistemul MUST valida datele furnizorului înainte de acceptare.
- Sistemul MUST păstra separat `source_time` și `accepted_at`.
- Sistemul MUST verifica proprietarul la fiecare operație privată.
- Sistemul MUST funcționa fără a depinde de disponibilitatea cache-ului.

### SHOULD
- Sistemul SHOULD folosi cache L1 local și Redis pentru citiri publice frecvente.
- Sistemul SHOULD afișa un indicator de prospețime (`fresh`, `stale`).
- Sistemul SHOULD folosi paginare pentru liste.
- Sistemul SHOULD preîncălzi un set limitat de chei înainte de deschiderea pieței.
- Sistemul SHOULD limita cererile către sursa durabilă când cache-urile sunt goale.

### MUST NOT
- Sistemul MUST NOT trata Redis sau memoria locală drept sursă durabilă.
- Sistemul MUST NOT accepta prețuri invalide.
- Sistemul MUST NOT expune datele Watchlist ale altui utilizator.
- Sistemul MUST NOT prezenta un preț expirat ca fiind curent.
- Sistemul MUST NOT solicita furnizorului o nouă cotație pentru fiecare Browser read.

---

## 3. Calitate și volum de lucru

| Măsură | Țintă | Condiție |
|---|---:|---|
| Stock price reads | 600 RPS inițial; 720 RPS cu buffer 20% | Cazul de 3.000 utilizatori |
| Capacitate Dashboard | 250 Stock price RPS / instanță | Configurația HPA din Lecture 5 |
| Disponibilitate capacitate | Minimum 720 RPS după pierderea unei instanțe | 4 instanțe pornite; rămân 3 × 250 = 750 RPS |
| Market Data Store public reads | 400 RPS / read replica | Leader rezervat pentru scrieri și citiri ce cer ultima valoare |
| Freshness Stock Price | Fresh ≤ 5 s; stale ≤ 30 s; apoi expiră | Măsurat de la `source_time` |
| History cache policy | Fresh ≤ 5 min; stale ≤ 1 h; hard expiry 24 h | Date istorice publice |
| Paginare API | Default 20, min 1, max 100 | Listele publice și Watchlist |

### Ipoteze

- O instanță Dashboard suportă 250 Stock price RPS la latența cerută.
- Read replica suportă 400 public read RPS la latența cerută.
- Nu se presupune un hit rate pentru cache la dimensionare.
- Sunt necesare 4 instanțe Dashboard: după oprirea uneia rămân 750 RPS capacitate, peste ținta de 720 RPS.
- Pentru citirile publice, read replicas sunt dimensionate separat. Pentru 720 RPS sunt necesare cel puțin două replici de 400 RPS, fără a include leader-ul.
- Valorile sunt ipoteze didactice; în producție se confirmă prin teste de încărcare și failover.

---

## 4. Arhitectură

### 4.1 System View

```mermaid
flowchart LR
    Visitor[Browser / Visitor]
    User[Authenticated User]
    subgraph Boundary["Personal Investment Dashboard – System Boundary"]
        Dashboard[Dashboard System]
    end
    Provider[Market Data Provider]
    Identity[External Identity Provider]

    Visitor --> Dashboard
    User --> Dashboard
    Dashboard <--> Provider
    User --> Identity
    Dashboard <--> Identity
```

### 4.2 Container View

```mermaid
flowchart TD
    B[Browser]
    IDP[External Identity Provider]
    LB[L7 Load Balancer<br/>Least Connections]

    subgraph System["Personal Investment Dashboard"]
        subgraph App["Dashboard Service"]
            D1[Instance 1]
            D2[Instance 2]
            D3[Instance 3]
            D4[Instance 4]
        end
        Redis[(Redis Cache)]
        Leader[(Market Data Store Leader)]
        RR1[(Read Replica 1)]
        RR2[(Read Replica 2)]
        Collector[Market Data Collector]
    end
    Provider[Market Data Provider]

    B --> LB
    LB --> D1
    LB --> D2
    LB --> D3
    LB --> D4
    B -. Login / token .-> IDP
    D1 <--> IDP
    D2 <--> IDP
    D3 <--> IDP
    D4 <--> IDP
    D1 <--> Redis
    D2 <--> Redis
    D3 <--> Redis
    D4 <--> Redis
    D1 --> RR1
    D2 --> RR2
    D3 --> RR1
    D4 --> RR2
    Collector <--> Provider
    Collector --> Leader
    Leader --> RR1
    Leader --> RR2
    D1 --> Leader
    D2 --> Leader
    D3 --> Leader
    D4 --> Leader
```

### 4.3 Responsabilități

- **Browser:** interfață și apeluri HTTP; nu păstrează date authoritative.
- **L7 Load Balancer:** health checks și distribuirea cererilor prin Least Connections.
- **Dashboard Service:** API REST `/api/v1`, validare input, autorizare Watchlist și compunerea răspunsurilor.
- **Local Memory (L1):** cache temporar per instanță; poate pierde orice intrare.
- **Redis:** cache distribuit pentru date publice; poate fi gol sau indisponibil.
- **Market Data Store Leader:** acceptă scrieri și servește citiri care necesită ultima valoare.
- **Read Replicas:** servesc citirile publice de rutină.
- **Market Data Collector:** comunică cu providerul, validează și salvează date acceptate.
- **Identity Provider:** autentificare și emiterea tokenurilor.

### 4.4 Date authoritative

- Catalogul `stock` și prețurile acceptate (`accepted_price`) sunt păstrate în Market Data Store.
- Istoricul zilnic este păstrat în `daily_price`.
- Elementele private sunt păstrate în `watchlist_item`, cu `owner_subject` din identitatea autentificată.
- Progresul colectării este păstrat în `provider_sync`.
- L1 și Redis conțin doar copii reconstruibile și nu stabilesc adevărul datelor.

---

## 5. Flux principal și eșecuri

### 5.1 Călătoria utilizatorului

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant LB as Load Balancer
    participant D as Dashboard
    participant C as L1 / Redis
    participant DB as Market Data Store

    U->>B: Deschide Trending
    B->>LB: GET /api/v1/stocks/trending
    LB->>D: Route către instanță ready
    D->>C: Caută rezultat public
    alt Cache hit
        C-->>D: Trending data
    else Cache miss
        D->>DB: Citește date acceptate
        DB-->>D: Stocks și prețuri
        D->>C: Completează cache
    end
    D-->>B: 200 + listă paginată
    B-->>U: Afișează Trending
    U->>B: Deschide AAPL
    B->>LB: GET /stocks/AAPL și /price și /history
    LB->>D: Cereri HTTP
    D-->>B: Detalii, preț, istoric
    B-->>U: Afișează pagina Stock
```

### 5.2 Punctul de succes

Pentru o citire publică, operația are succes când Dashboard returnează un răspuns valid cu date din cache sau din Market Data Store, împreună cu informația de prospețime. Pentru o modificare Watchlist, succesul este confirmarea tranzacției durabile în Market Data Store și răspunsul `201` sau `204`.

### 5.3 Eșecuri și rezultat vizibil

| Eșec | Comportament intern | Rezultat pentru User |
|---|---|---|
| O instanță Dashboard se oprește | Health check o scoate din rotație; LB folosește celelalte instanțe | Cererea este reluată sau primește eroare temporară dacă conexiunea s-a întrerupt |
| L1 miss / pierdere | Verifică Redis | Fără impact vizibil |
| Redis gol sau indisponibil | Citește din replica durabilă, cu limitare de concurență | Încărcare posibil mai lentă |
| Read replica indisponibilă | Folosește altă replică ready; nu mută citirile publice pe leader fără politică explicită | Date temporar indisponibile dacă nu există capacitate |
| Provider indisponibil | Păstrează ultimul preț acceptat; collector marchează sync failed | Se afișează ultimul preț permis de politica stale sau avertizare |
| Token invalid | Respinge accesul privat | `401`, solicitare de autentificare |
| Acces Watchlist neautorizat | Filtrare după `owner_subject` | `404` sau `403`, fără divulgarea datelor altui utilizator |

---

## 6. Soluții alternative și decizie

### Alternativa A – Dashboard stateless + cache distribuit + read replicas

- 4 instanțe Dashboard în spatele L7.
- L1 local pentru acces rapid.
- Redis comun pentru date publice.
- Leader pentru scrieri; read replicas pentru citiri de rutină.
- Watchlist și date acceptate persistate în Market Data Store.

### Alternativa B – Dashboard cu cache distribuit, fără L1

- 4 instanțe Dashboard.
- Toate citirile de cache merg direct la Redis.
- Read replicas pentru cache miss.
- Mai puține variații între instanțe, dar fiecare request face un hop de rețea.

| Criteriu | Alternativa A | Alternativa B |
|---|---|---|
| Latență la cache hit | Mai mică | Mai mare, un hop Redis |
| Complexitate invalidare | Mai mare, L1 per instanță | Mai mică |
| Rezistență la Redis down | Poate servi temporar L1 | Depinde direct de sursă |
| Coerență între instanțe | TTL scurt și invalidare best-effort | Mai simplă |
| Cost Redis | Mai mic pentru hit-urile L1 | Mai multe operații Redis |

**Decizie:** Alegem Alternativa A. L1 reduce latența și traficul Redis pentru citiri publice repetate. Consecința negativă este că instanțele pot avea temporar valori diferite; limităm acest risc prin TTL L1 scurt și verificarea `source_time`. Cache-ul nu este folosit pentru date private.

---

## 7. Riscuri și întrebări deschise

| Risc / întrebare | Owner | Acțiune următoare | Termen de rezolvare |
|---|---|---|---|
| Provider poate întârzia sau trimite date invalide | Backend / Data Engineer | Definirea regulilor de validare și a pragurilor de întârziere | Înainte de implementarea Collector |
| Replicile pot avea lag | Database Engineer | Măsurare replication lag și prag maxim acceptat | Înainte de testarea de performanță |
| Cache stampede după golirea Redis | Backend Engineer | Single-flight / request coalescing și limitarea fallback | Înainte de testul de market open |
| L1 poate servi temporar date diferite între instanțe | Backend Engineer | TTL mic și monitorizare `source_time` | Înainte de lansare |
| Politica exactă de întârziere diferă după provider | Product Owner + Data Engineer | Confirmarea SLA și a câmpurilor providerului | Înainte de integrarea reală |
| Politica de retenție pentru istoricul zilnic nu este stabilită | Product Owner + Database Engineer | Stabilirea perioadei și arhivării | Înainte de migrarea schemei |
| JWT issuer / audience încă nu sunt fixate | Security Engineer | Selectarea Identity Provider și configurarea verificării tokenului | Înainte de endpoint-urile private |

**Criteriu de review:** întrebările despre validarea datelor, lag-ul replicilor și verificarea JWT trebuie rezolvate înainte de implementarea în producție. Restul pot fi urmărite ca decizii înainte de lansare.

---

## 8. Legătura cu designul de feature

Documentul de nivel mediu asociat este `FEATURE-DESIGN.md`. Acesta detaliază citirea Stock Price prin L1, Redis și Market Data Store, inclusiv prospețimea, fallback-ul și recuperarea după eșec.
