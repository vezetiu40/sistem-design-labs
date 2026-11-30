## 1. Scalarea serviciului și rutarea cererilor

### 1.1. Calcularea numărului de instanțe Dashboard

Date inițiale:

- Număr utilizatori: 3.000.
- Citiri Stock Price: 600 RPS.
- Marjă de capacitate: 20%.
- Capacitatea unei instanțe Dashboard: 250 RPS.

Calculăm ținta de capacitate:

\[
600 \times 1,2 = 720\ RPS
\]

Calculăm numărul minim de instanțe necesare:

\[
N = \lceil 720/250 \rceil = 3
\]

Pentru a păstra ținta și după oprirea unei instanțe, avem nevoie de încă una:

\[
N_{total} = 3+1=4
\]

Capacitatea după defectarea unei instanțe:

\[
3 \times 250 = 750\ RPS
\]

**Decizie:** folosim 4 instanțe Dashboard. Dacă o instanță se defectează, celelalte trei pot procesa 750 RPS, ceea ce depășește ținta de 720 RPS.

Nu presupunem că toate cererile vor fi găsite în cache. Dimensionarea este realizată pentru întregul trafic de 720 RPS.

### 1.2. Distribuirea traficului

Alegem:

- Nivel: L7 Load Balancer.
- Metodă: Least Connections.

Avantaje:

- Distribuie cererile HTTP/HTTPS.
- Verifică starea instanțelor prin health checks.
- Elimină din distribuire instanțele care nu sunt disponibile.
- Trimite cererile către instanțele cu cele mai puține conexiuni active.

**Limitare:** numărul conexiunilor active nu reflectă întotdeauna costul real de procesare al cererilor. De exemplu, două cereri pot avea durate și costuri diferite.

### 1.3. Păstrarea datelor după pierderea unei instanțe

După oprirea unei instanțe Dashboard, datele importante nu trebuie pierdute.

| Date | Locul de stocare |
|---|---|
| Prețuri și timestamp-uri | Market Data Store |
| Istoricul tranzacțiilor | Stocare durabilă |
| Datele utilizatorilor | Stocare durabilă |
| Cache L1 | Memorie locală temporară |
| Cache L2 | Redis |

Cache-ul L1 poate fi pierdut oricând, deoarece este păstrat doar în memoria locală a instanței.

Redis este un cache distribuit, nu sursa principală de adevăr. Datele importante pot fi reconstruite din stocarea durabilă.

Sesiunile și datele utilizatorilor nu trebuie păstrate exclusiv în memoria unei instanțe Dashboard.

---

## 2. Scalarea Market Data Store

### 2.1. Calcularea replicilor de citire

Date inițiale:

- Capacitatea unui nod pentru citiri publice: 400 RPS.
- Ținta de citire: 720 RPS.
- Liderul este rezervat pentru scrieri și citiri care necesită cea mai recentă valoare.

Numărul minim de replici pentru funcționarea normală:

\[
N = \lceil 720/400 \rceil = 2
\]

Pentru a păstra ținta după defectarea unei replici, avem nevoie de încă una:

\[
N = 2+1=3
\]

Capacitatea normală:

\[
3 \times 400 = 1200\ RPS
\]

Capacitatea după defectarea unei replici:

\[
2 \times 400 = 800\ RPS
\]

**Decizie:** folosim un Write Leader și trei Read Replicas.

După pierderea unei replici rămân două replici disponibile, care pot servi 800 RPS. Astfel, ținta de 720 RPS este păstrată.

Liderul nu este inclus în capacitatea pentru citirile publice obișnuite.

### 2.2. Arhitectura Market Data Store

- Write Leader primește datele acceptate de la Market Data Provider și gestionează scrierile.
- Read Replicas primesc datele replicate de la lider.
- Database Read Load Balancer distribuie citirile publice către replicile disponibile.
- Citirile care necesită cea mai recentă valoare sunt trimise direct către lider.

Market Data Store păstrează durabil prețurile acceptate și timestamp-urile furnizorului.

Market Data Provider poate transmite date întârziate, invalide, poate depăși limitele de rată sau poate să nu răspundă.

Prin urmare, datele furnizorului sunt validate înainte de acceptare și salvare. Datele invalide nu sunt publicate ca prețuri acceptate.

### 2.3. Container View actualizat

```mermaid
flowchart TB
    U[Browser / Users]
    LB[L7 Load Balancer]

    subgraph Dashboard_Service["Dashboard Service"]
        D1[Dashboard Instance 1 - L1]
        D2[Dashboard Instance 2 - L1]
        D3[Dashboard Instance 3 - L1]
        D4[Dashboard Instance 4 - L1]
    end

    R[(Redis L2 Cache)]
    DBLB[Database Read Load Balancer]

    subgraph Market_Data_Store["Market Data Store"]
        P[(Write Leader)]
        R1[(Read Replica 1)]
        R2[(Read Replica 2)]
        R3[(Read Replica 3)]
    end

    MP[Market Data Provider]

    U --> LB
    LB --> D1
    LB --> D2
    LB --> D3
    LB --> D4

    D1 <--> R
    D2 <--> R
    D3 <--> R
    D4 <--> R

    D1 --> DBLB
    D2 --> DBLB
    D3 --> DBLB
    D4 --> DBLB

    DBLB --> R1
    DBLB --> R2
    DBLB --> R3

    D1 -->|Latest value required| P
    D2 -->|Latest value required| P
    D3 -->|Latest value required| P
    D4 -->|Latest value required| P

    MP --> P
    P --> R1
    P --> R2
    P --> R3
```

**Explicație:**

Browser trimite cererile către L7 Load Balancer, care le distribuie către cele patru instanțe Dashboard.

Fiecare instanță are propriul cache L1 și poate accesa Redis, care reprezintă cache-ul L2 comun.

Dacă datele nu se găsesc în cache, Dashboard folosește Database Read Load Balancer pentru a accesa una dintre cele trei replici.

Citirile care necesită cea mai recentă valoare sunt trimise către Write Leader.

Write Leader primește datele validate de la Market Data Provider și le replică spre cele trei Read Replicas.

---

## 3. Punerea în cache a două citiri publice

Pentru reducerea numărului de interogări către baza de date alegem două citiri publice:

1. Stock Price – prețul acțiunilor.
2. Overview – rezumatul pieței.

Ambele sunt date publice și nu conțin informații private ale utilizatorilor.

### 3.1. Cazul 1: Stock Price

**Munca eliminată de cache:**

Fără cache, fiecare cerere pentru același simbol ar necesita o interogare către Market Data Store.

Cache-ul elimină interogările repetitive pentru același preț și reduce timpul de răspuns.

#### Contractul cache-ului Stock Price

| Decizie | Valoare |
|---|---|
| Cheie | `stock:price:{exchange}:{symbol}:{currency}` |
| Valoare | Simbol, bursă, preț, monedă, source_timestamp, accepted_at, cached_at |
| Sursă durabilă | Market Data Store - AcceptedMarketPrices |
| L1 TTL | 2 secunde |
| Redis TTL | Maximum 75 secunde |
| Fresh | Maximum 15 secunde vechime a sursei |
| Stale permis | Maximum 60 secunde vechime a sursei |
| Expirat | Nu se prezintă ca preț actual |
| Defectare | Se afișează o valoare întârziată cu avertisment sau mesaj de indisponibilitate |

Cheia conține bursa, simbolul și moneda, deoarece acestea pot schimba rezultatul.

Exemplu de cheie:

`stock:price:NASDAQ:AAPL:USD`

Exemplu JSON:

```json
{
  "exchange": "NASDAQ",
  "symbol": "AAPL",
  "price": 225.50,
  "currency": "USD",
  "source_timestamp": "2026-11-04T09:55:00Z",
  "accepted_at": "2026-11-04T09:55:02Z",
  "cached_at": "2026-11-04T09:55:03Z"
}
```

Explicația timestamp-urilor:

- `source_timestamp` reprezintă momentul producerii datelor de către furnizor.
- `accepted_at` reprezintă momentul acceptării datelor în Market Data Store.
- `cached_at` reprezintă momentul salvării datelor în cache.

**Reguli de actualitate:**

- Dacă datele au maximum 15 secunde vechime, sunt considerate actuale.
- Dacă au între 15 și 60 de secunde, pot fi afișate ca date întârziate.
- Dacă depășesc 60 de secunde, nu mai sunt afișate ca preț actual.
- Redis poate păstra valoarea maximum 75 de secunde, dar aplicația verifică separat vechimea reală folosind `source_timestamp`.

Se folosește strategia stale-while-revalidate. Dacă există o valoare întârziată permisă, aceasta poate fi afișată cu un avertisment, în timp ce aplicația încearcă actualizarea în fundal.

#### Diagrama de secvență Stock Price

```mermaid
sequenceDiagram
    actor U as User
    participant D as Dashboard
    participant L1 as Local Cache
    participant R as Redis
    participant DB as Market Data Store

    U->>D: GET /stocks/AAPL
    D->>L1: GET stock:price:NASDAQ:AAPL:USD

    alt L1 HIT - Fresh
        L1-->>D: Fresh price
        D-->>U: Return current price

    else L1 MISS
        L1-->>D: Missing
        D->>R: GET stock:price:NASDAQ:AAPL:USD

        alt Redis HIT - Fresh
            R-->>D: Price JSON
            D->>L1: Save TTL 2s
            D-->>U: Return current price

        else Redis HIT - Stale permitted
            R-->>D: Delayed price
            D->>L1: Save stale value
            D-->>U: Return delayed price with warning
            D->>DB: Background refresh
            DB-->>D: Refresh failed
            Note over D: Keep stale only within 60s source-age limit

        else Redis MISS
            R-->>D: Missing
            D->>DB: Read AcceptedMarketPrices

            alt Database available
                DB-->>D: Accepted price
                D->>R: SET JSON EX 75
                D->>L1: Save TTL 2s
                D-->>U: Return price

            else Database unavailable
                DB-->>D: Unavailable
                D-->>U: Price unavailable or permitted stale value
            end
        end
    end
```

În cazul în care L1 sau Redis nu sunt disponibile, aplicația încearcă accesul controlat la sursa durabilă.

Dacă sursa durabilă este indisponibilă, poate fi afișată doar o valoare existentă care respectă limita de 60 de secunde. În caz contrar, utilizatorul vede mesajul „Price temporarily unavailable”.

### 3.2. Cazul 2: Overview

**Munca eliminată de cache:**

Fără cache, fiecare utilizator ar necesita recalcularea rezumatului pieței prin agregarea prețurilor, calcularea variațiilor procentuale, numărarea acțiunilor în creștere și scădere și calcularea volumului total.

Cache-ul păstrează rezultatul agregării pentru a evita repetarea acestor operații.

#### Contractul cache-ului Overview

| Decizie | Valoare |
|---|---|
| Cheie | `market:overview:{market}:{currency}` |
| Valoare | Indice, variație, număr acțiuni în creștere/scădere, volum și timestamp |
| Sursă durabilă | Market Data Store - PublicMarketOverview |
| L1 TTL | 5 secunde |
| Redis TTL | Maximum 150 secunde |
| Fresh | Maximum 30 secunde vechime a sursei |
| Stale permis | Maximum 120 secunde vechime a sursei |
| Expirat | Nu se prezintă ca actual |
| Defectare | Rezultat întârziat cu avertisment sau mesaj de indisponibilitate |

Cheia concretă:

`market:overview:NASDAQ:USD`

Exemplu JSON:

```json
{
  "market": "NASDAQ",
  "currency": "USD",
  "index_value": 18450.25,
  "change_percent": 0.85,
  "advancing_stocks": 1250,
  "declining_stocks": 720,
  "total_volume": 85000000,
  "source_timestamp": "2026-11-04T09:55:00Z",
  "cached_at": "2026-11-04T09:55:05Z"
}
```

**Reguli de actualitate:**

- Datele cu maximum 30 de secunde vechime sunt considerate actuale.
- Datele cu vechime între 30 și 120 de secunde pot fi afișate ca întârziate.
- Datele mai vechi de 120 de secunde nu sunt prezentate ca actuale.
- Redis păstrează rezultatul maximum 150 de secunde, dar aplicația verifică întotdeauna `source_timestamp`.

Dacă datele sunt întârziate, utilizatorul primește un avertisment. Dashboard încearcă actualizarea în fundal.

Cheia și valoarea sunt publice și nu includ ID-uri de utilizatori sau alte informații private.

#### Diagrama de secvență Overview

```mermaid
sequenceDiagram
    actor U as User
    participant D as Dashboard
    participant L1 as Local Cache
    participant R as Redis
    participant DB as Market Data Store

    U->>D: GET /market/overview
    D->>L1: GET market:overview:NASDAQ:USD

    alt L1 HIT - Fresh
        L1-->>D: Overview JSON
        D-->>U: Return overview

    else L1 MISS
        L1-->>D: Missing
        D->>R: GET market:overview:NASDAQ:USD

        alt Redis HIT - Fresh
            R-->>D: Overview JSON
            D->>L1: Save TTL 5s
            D-->>U: Return overview

        else Redis HIT - Stale permitted
            R-->>D: Delayed overview
            D->>L1: Save stale value
            D-->>U: Return delayed overview with warning
            D->>DB: Background refresh
            DB-->>D: Refresh failed
            Note over D: Keep stale only within 120s source-age limit

        else Redis MISS
            R-->>D: Missing
            D->>DB: Read PublicMarketOverview

            alt Database available
                DB-->>D: Overview result
                D->>R: SET JSON EX 150
                D->>L1: Save TTL 5s
                D-->>U: Return overview

            else Database unavailable
                DB-->>D: Unavailable
                D-->>U: Overview unavailable or permitted stale value
            end
        end
    end
```

În cazul unui cache gol, Dashboard reconstruiește rezultatul din Market Data Store.

Dacă sursa durabilă nu răspunde, se poate afișa doar un rezultat existent care respectă limita de 120 de secunde. Dacă nu există un asemenea rezultat, utilizatorul primește mesajul „Market overview temporarily unavailable”.

### 3.3. Reguli de securitate și izolare

- Nu introducem date private în cache-ul public.
- Cheile publice nu conțin identificatori personali.
- Datele private ale utilizatorilor sunt izolate și nu sunt partajate între utilizatori.
- Redis nu este sursa principală de adevăr.
- Cache-ul poate fi șters fără pierderea datelor durabile.
- Citirile Overview, History, Filter și Search pot folosi cache comun numai dacă rezultatul este independent de datele private ale utilizatorului.
- Dacă un rezultat depinde de portofoliul, preferințele sau tranzacțiile unui utilizator, acesta nu poate fi stocat într-un cache public comun.

---

## 4. Warm-up și fallback

### 4.1. Încărcarea inițială a cache-ului

Înainte de deschiderea pieței, încărcăm în Redis doar cheile importante și solicitate frecvent:

- Prețurile acțiunilor populare.
- Acțiunile din indicii principali.
- Overview pentru piețele suportate.
- Agregatele publice solicitate frecvent.

Nu încărcăm toate combinațiile posibile de simboluri, monede și piețe.

După recuperarea Redis, încărcarea se repetă gradual, pornind din sursa durabilă.

Încărcarea este limitată pentru a nu supraîncărca Market Data Store.

### 4.2. Protecția sursei durabile

Pentru a evita suprasolicitarea bazei de date folosim:

- Maximum 100 RPS pentru citirile de rezervă, ca limită operațională propusă.
- Coadă limitată pentru actualizări.
- Deduplicarea cererilor simultane prin mecanismul single-flight.
- Retry cu backoff și jitter.
- Circuit breaker pentru oprirea temporară a cererilor către o sursă indisponibilă.

Cererea single-flight permite ca mai mulți utilizatori care solicită aceeași cheie să împartă o singură interogare către sursa durabilă.

### 4.3. Rezultatul pentru utilizator

| Situație | Rezultat pentru utilizator |
|---|---|
| Warm-up complet | Date disponibile normal |
| Warm-up incomplet | Date disponibile pentru cheile încărcate; pentru restul se încearcă fallback controlat |
| Date stale permise | Date întârziate cu avertisment |
| Date expirate | Nu sunt prezentate ca actuale |
| Redis indisponibil | Fallback controlat către sursa durabilă |
| Capacitate fallback epuizată | HTTP 503 Service Unavailable |
| Sursă durabilă indisponibilă | Mesaj de indisponibilitate dacă nu există date stale permise |

Dacă limita de 100 RPS pentru fallback este atinsă, cererile suplimentare nu sunt trimise către baza de date. Utilizatorul primește HTTP 503 și poate încerca din nou mai târziu.

Nu presupunem o rată de cache hit când stabilim numărul instanțelor Dashboard sau al replicilor de citire.

---

## 5. Implementarea traseului cache-ului Redis prin comenzi

### 5.1. Instalarea și verificarea Redis

Instalarea se realizează conform ghidului oficial:

https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/

Ghid pentru pornirea Redis:

https://redis.io/docs/latest/develop/get-started/

Ghid Redis CLI:

https://redis.io/docs/latest/develop/tools/cli/

După pornirea serverului Redis, verificăm conexiunea:

```bash
redis-cli PING
```

Rezultat:

```text
PONG
```

### 5.2. Cazul 1: Stock Price

**Pasul 1. Verificăm dacă cheia există:**

```bash
redis-cli GET stock:price:NASDAQ:AAPL:USD
```

Rezultat:

```text
(nil)
```

Valoarea nu există în Redis.

**Pasul 2. Citim sursa durabilă:**

Exemplu de interogare SQL:

```sql
SELECT exchange, symbol, price, currency,
       source_timestamp, accepted_at
FROM AcceptedMarketPrices
WHERE exchange = 'NASDAQ'
AND symbol = 'AAPL'
AND currency = 'USD';
```

Rezultatul este folosit pentru reconstruirea cache-ului.

**Pasul 3. Introducem valoarea JSON în Redis:**

```bash
redis-cli SET stock:price:NASDAQ:AAPL:USD '{"exchange":"NASDAQ","symbol":"AAPL","price":225.50,"currency":"USD","source_timestamp":"2026-11-04T09:55:00Z","accepted_at":"2026-11-04T09:55:02Z","cached_at":"2026-11-04T09:55:03Z"}' EX 75
```

Rezultat:

```text
OK
```

Comanda `EX 75` stabilește expirarea cheii după 75 de secunde.

**Pasul 4. Verificăm valoarea salvată:**

```bash
redis-cli GET stock:price:NASDAQ:AAPL:USD
```

Rezultat:

```text
"{\"exchange\":\"NASDAQ\",\"symbol\":\"AAPL\",\"price\":225.50,\"currency\":\"USD\",\"source_timestamp\":\"2026-11-04T09:55:00Z\",\"accepted_at\":\"2026-11-04T09:55:02Z\",\"cached_at\":\"2026-11-04T09:55:03Z\"}"
```

**Pasul 5. Verificăm durata de viață:**

```bash
redis-cli TTL stock:price:NASDAQ:AAPL:USD
```

Rezultat exemplificativ:

```text
(integer) 72
```

Valoarea poate varia în funcție de timpul trecut de la executarea comenzii SET.

### 5.3. Cazul 2: Overview

**Pasul 1. Verificăm dacă cheia există:**

```bash
redis-cli GET market:overview:NASDAQ:USD
```

Rezultat:

```text
(nil)
```

Valoarea nu există în Redis.

**Pasul 2. Citim sursa durabilă:**

Exemplu de interogare SQL:

```sql
SELECT market, currency, index_value,
       change_percent, advancing_stocks,
       declining_stocks, total_volume,
       source_timestamp
FROM PublicMarketOverview
WHERE market = 'NASDAQ'
AND currency = 'USD';
```

Rezultatul interogării este folosit pentru reconstruirea cache-ului.

**Pasul 3. Introducem valoarea JSON în Redis:**

```bash
redis-cli SET market:overview:NASDAQ:USD '{"market":"NASDAQ","currency":"USD","index_value":18450.25,"change_percent":0.85,"advancing_stocks":1250,"declining_stocks":720,"total_volume":85000000,"source_timestamp":"2026-11-04T09:55:00Z","cached_at":"2026-11-04T09:55:05Z"}' EX 150
```

Rezultat:

```text
OK
```

Comanda `EX 150` stabilește expirarea cheii după 150 de secunde.

**Pasul 4. Verificăm valoarea salvată:**

```bash
redis-cli GET market:overview:NASDAQ:USD
```

Rezultat:

```text
"{\"market\":\"NASDAQ\",\"currency\":\"USD\",\"index_value\":18450.25,\"change_percent\":0.85,\"advancing_stocks\":1250,\"declining_stocks\":720,\"total_volume\":85000000,\"source_timestamp\":\"2026-11-04T09:55:00Z\",\"cached_at\":\"2026-11-04T09:55:05Z\"}"
```

**Pasul 5. Verificăm durata de viață:**

```bash
redis-cli TTL market:overview:NASDAQ:USD
```

Rezultat exemplificativ:

```text
(integer) 147
```

Valoarea poate varia în funcție de timpul trecut de la executarea comenzii SET.

### 5.4. Persistența Redis

Alegem Redis fără persistență RDB sau AOF, deoarece Redis este folosit doar ca un cache.

Datele importante sunt păstrate în Market Data Store, nu în Redis.

După repornirea Redis, cache-ul poate fi gol. În acest caz, aplicația reconstruiește valorile prin citirea sursei durabile.

Se execută un warm-up gradual pentru cheile importante, iar cererile suplimentare folosesc mecanismul de fallback controlat.

**De ce TTL nu garantează actualitatea datelor?**

TTL indică timpul rămas până când o cheie expiră din Redis. Acesta nu indică momentul producerii datelor de către furnizor.

De exemplu, o valoare poate avea un TTL de 75 de secunde, dar `source_timestamp` poate indica faptul că prețul este deja întârziat.

De aceea verificăm separat:

- `source_timestamp` – momentul producerii datelor.
- `accepted_at` – momentul acceptării datelor.
- `cached_at` – momentul salvării în cache.

Actualitatea datelor se verifică pe baza timestamp-ului sursei, nu doar pe baza TTL-ului Redis.

---

## 6. Modificări față de laboratoarele 2 și 3

În acest laborator păstrăm cerințele de calitate stabilite în Laboratorul 2 și limita sistemului stabilită în Laboratorul 3.

Modificările sunt următoarele:

| Componentă | Modificare |
|---|---|
| Dashboard | Patru instanțe în loc de una |
| Load Balancer | L7 cu Least Connections |
| Market Data Store | Un Write Leader și trei Read Replicas |
| Database Read Load Balancer | Distribuie citirile publice către replici |
| Stock Price | Cache L1 și Redis |
| Overview | Cache L1 și Redis |
| Date private | Rămân izolate pentru fiecare utilizator |
| Disponibilitate | Warm-up și fallback controlat |
| Consistență | Lider pentru citirile care necesită cea mai recentă valoare |

Limitele de capacitate sunt următoarele:

- Dashboard: 750 RPS după pierderea unei instanțe.
- Market Data Store: 800 RPS după pierderea unei replici de citire.

Aceste valori depășesc ținta de 720 RPS.

Nu modificăm cerințele de calitate sau limita funcțională a sistemului. Adăugăm doar mecanisme de scalare, distribuire a traficului și cache.

---

## 7. Concluzie

Personal Investment Dashboard este scalat pentru 3.000 de utilizatori și 600 RPS, folosind o marjă de capacitate de 20%.

Cele patru instanțe Dashboard pot procesa 750 RPS chiar și după pierderea unei instanțe, depășind ținta de 720 RPS.

Market Data Store utilizează un Write Leader și trei Read Replicas. După defectarea unei replici rămâne o capacitate de 800 RPS pentru citirile publice.

Cache-ul L1 și Redis reduc interogările repetitive pentru Stock Price și Overview. Prin utilizarea strategiilor stale-while-revalidate, warm-up și fallback controlat, sistemul poate gestiona situațiile în care cache-ul sau sursa durabilă devin indisponibile.

Datele importante rămân păstrate în Market Data Store, iar informațiile private ale utilizatorilor nu sunt partajate prin cache-ul public.

Astfel, arhitectura oferă scalabilitate, disponibilitate și performanță mai bună, fără pierderea datelor durabile și fără afișarea informațiilor expirate ca fiind actuale.
