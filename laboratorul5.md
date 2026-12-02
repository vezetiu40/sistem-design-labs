# Laboratorul 5 - Personal Investment Dashboard: modelul datelor și API-ul

```text
Data model -> endpoints -> source definitions -> OpenAPI -> client flow
```

**Domeniul acestui laborator**

| Intră | Nu intră |
|---|---|
| privirea generală asupra pieței | comenzi (cumpărare / vânzare) |
| acțiunile în tendințe | dețineri |
| filtrare și căutare după nume sau simbol | profit și pierdere |
| detaliile acțiunii și cel mai recent preț acceptat | SSE (actualizări în timp real) |
| istoricul zilnic al prețurilor | partajarea publică |
| Watchlist privat: citire, adăugare, eliminare | |

Din laboratoarele anterioare păstrez: prețurile vin de la un furnizor extern de date de piață,
sunt **întârziate cu 15 minute**, Collector-ul le validează și salvează doar datele
**acceptate**, API-ul citește prin cache local, Redis și replica de citire.

---

## 1. Modelul datelor

### 1.1 Entitățile

| Entitate | Scop | Identitate | Relații | Cine o deține |
|---|---|---|---|---|
| `stock` | o acțiune listată la bursă | `id`; `symbol` e unic | are o `latest_quote`, multe `daily_price`, apare în multe `watchlist_item` | public |
| `latest_quote` | ultimul preț acceptat al acțiunii | `stock_id` | aparține unei `stock` | public, scris doar de Collector |
| `daily_price` | prețurile unei zile de tranzacționare (OHLC) | (`stock_id`, `trade_date`) | aparține unei `stock` | public, scris doar de Collector |
| `watchlist` | Watchlist-ul privat al unui utilizator (unul pe utilizator) | `id`; `owner_user_id` e unic | are multe `watchlist_item` | **utilizatorul** |
| `watchlist_item` | o acțiune din Watchlist | (`watchlist_id`, `stock_id`) | leagă `watchlist` de `stock` | **utilizatorul** |
| `collector_sync_state` | unde a rămas Collector-ul (pentru restart) | `dataset` | - | intern |
| Utilizator (extern) | utilizatorul autentificat | `sub` din token-ul JWT | deține un `watchlist` | Identity Provider - **nu avem tabel local** |

### 1.2 Câmpurile fiecărei entități

**stock**

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| id | identificatorul intern | `5f1c...a01` | obligatoriu |
| symbol | simbolul bursier, majuscule | `AAPL` | obligatoriu, unic |
| name | numele companiei, folosit la căutare | `Apple Inc.` | obligatoriu |
| exchange | bursa | `NASDAQ` | obligatoriu |
| sector | sectorul economic | `Technology` | `null` = „sector necunoscut”, nu apare la filtrul de sector |
| currency | moneda prețurilor | `USD` | obligatoriu |
| description | descriere scurtă | `Apple proiectează și vinde iPhone...` | `null`, UI nu arată nimic |
| active | acțiunea se mai tranzacționează | `true` | implicit `true`; `false` = nu apare în listă și în tendințe |

**latest_quote**

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| stock_id | acțiunea | `5f1c...a01` | obligatoriu |
| price | ultimul preț acceptat | `231.40` | obligatoriu (fără preț nu există rând) |
| previous_close | închiderea zilei anterioare | `228.10` | `null` = nu se poate calcula `change` |
| day_high | maximul zilei | `232.10` | `null` înainte de deschidere |
| day_low | minimul zilei | `227.95` | `null` înainte de deschidere |
| day_volume | volumul zilei | `41250000` | `null` dacă furnizorul nu l-a trimis |
| source_timestamp | ora prețului la sursă | `2026-12-02T15:45:00Z` | obligatoriu |
| accepted_at | când l-a acceptat Collector-ul | `2026-12-02T16:00:04Z` | obligatoriu |
| delay_minutes | întârzierea promisă de furnizor | `15` | implicit `15` |
| provider | furnizorul | `market-data-co` | obligatoriu |

**daily_price**

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| stock_id | acțiunea | `5f1c...a01` | obligatoriu |
| trade_date | ziua de tranzacționare (ora bursei) | `2026-12-01` | obligatoriu |
| open | prețul la deschidere | `228.00` | obligatoriu |
| high | maximul zilei | `229.60` | obligatoriu |
| low | minimul zilei | `226.70` | obligatoriu |
| close | prețul la închidere | `228.10` | obligatoriu |
| volume | volumul zilei | `40200000` | `null` dacă furnizorul nu l-a trimis |
| source_timestamp | ora datelor la sursă | `2026-12-01T21:00:00Z` | obligatoriu |
| accepted_at | când a fost acceptat rândul | `2026-12-01T22:10:00Z` | obligatoriu |

Zilele fără tranzacționare (weekend, sărbători) nu au rând.

**watchlist**

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| id | identificatorul Watchlist-ului | `a7b8...c01` | obligatoriu |
| owner_user_id | proprietarul = `sub` din token | `auth0|64f1...` | obligatoriu, unic, nu vine niciodată din cerere |
| created_at | când a fost creat (la prima adăugare) | `2026-11-20T09:12:00Z` | obligatoriu |

**watchlist_item**

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| watchlist_id | Watchlist-ul | `a7b8...c01` | obligatoriu |
| stock_id | acțiunea | `5f1c...a01` | obligatoriu |
| added_at | când a fost adăugată | `2026-11-20T09:12:00Z` | obligatoriu |

**collector_sync_state** (intern)

| Câmp | Sens | Exemplu | Dacă lipsește |
|---|---|---|---|
| dataset | ce sincronizează: `quotes` sau `daily_prices` | `quotes` | obligatoriu |
| last_source_timestamp | ultima `source_timestamp` acceptată | `2026-12-02T15:45:00Z` | `null` = pornește de la început |
| last_trade_date | ultima zi închisă salvată (pentru `daily_prices`) | `2026-12-01` | `null` = descarcă ultimele 365 de zile |
| last_success_at | ultimul ciclu reușit | `2026-12-02T16:00:04Z` | `null` = niciodată |
| last_error | ultima eroare | `provider timeout` | `null` = fără eroare |

### 1.3 Diagrama ER

```mermaid
erDiagram
    USER_EXTERN ||--o| WATCHLIST : "detine"
    WATCHLIST ||--o{ WATCHLIST_ITEM : "contine"
    STOCK ||--o{ WATCHLIST_ITEM : "apare in"
    STOCK ||--o| LATEST_QUOTE : "are pretul curent"
    STOCK ||--o{ DAILY_PRICE : "are istoric"

    USER_EXTERN {
        string sub PK "din JWT, nu e tabel local"
    }
    WATCHLIST {
        uuid id PK
        string owner_user_id UK "proprietar"
        datetime created_at
    }
    WATCHLIST_ITEM {
        uuid watchlist_id PK
        uuid stock_id PK
        datetime added_at
    }
    STOCK {
        uuid id PK
        string symbol UK
        string name
        string exchange
        string sector
        string currency
        string description
        bool active
    }
    LATEST_QUOTE {
        uuid stock_id PK
        decimal price
        decimal previous_close
        decimal day_high
        decimal day_low
        bigint day_volume
        datetime source_timestamp
        datetime accepted_at
        int delay_minutes
        string provider
    }
    DAILY_PRICE {
        uuid stock_id PK
        date trade_date PK
        decimal open
        decimal high
        decimal low
        decimal close
        bigint volume
        datetime source_timestamp
        datetime accepted_at
    }
    COLLECTOR_SYNC_STATE {
        string dataset PK
        datetime last_source_timestamp
        date last_trade_date
        datetime last_success_at
        string last_error
    }
```

**Apartenența datelor:** `watchlist` și `watchlist_item` sunt ale unui singur utilizator și se
citesc sau se modifică doar cu `owner_user_id` luat din token. `stock`, `latest_quote` și
`daily_price` sunt date de piață publice, scrise doar de Collector. `collector_sync_state`
e folosit doar de Collector.

### 1.4 Ce e salvat și ce e calculat

| Câmp API | Salvat sau derivat | Cum se calculează |
|---|---|---|
| `symbol`, `name`, `exchange`, `sector`, `currency`, `active` | salvat | din `stock` |
| `price`, `previousClose`, `dayVolume`, `sourceTimestamp`, `acceptedAt` | salvat | din `latest_quote` |
| `change` | derivat | `price - previousClose` |
| `changePercent` | derivat | `change / previousClose * 100`, rotunjit la 2 zecimale |
| `dataAgeSeconds` | derivat | `now - sourceTimestamp` |
| `stale` | derivat | piața e deschisă și `dataAgeSeconds > 1200` (20 min = 15 min întârziere + 5 min toleranță) |
| `marketStatus` | derivat | `OPEN` între 09:30 și 16:00 ora New York, în zile de tranzacționare |
| `volumeRatio` | derivat | `dayVolume / media volumului din ultimele 20 de rânduri daily_price` |
| `week52High`, `week52Low` | derivat | max / min din `daily_price` în ultimele 52 de săptămâni |
| `advancers`, `decliners`, `unchanged` | derivat | numărul de acțiuni cu `changePercent` > 0, < 0, = 0 |
| `itemCount` | derivat | numărul de rânduri `watchlist_item` ale utilizatorului |
| `inWatchlist` | derivat | există `watchlist_item` pentru utilizatorul din token |
| `rank` | derivat | poziția în lista de tendințe |

### 1.5 Actualitatea datelor și ordonarea

| Date | Marcaj de timp al sursei | Regula de actualitate |
|---|---|---|
| ultimul preț | `source_timestamp` | prețuri întârziate 15 min; `stale = true` dacă piața e deschisă și prețul e mai vechi de 20 min; cu piața închisă se arată ultimul preț, `stale = false` |
| istoric zilnic | `source_timestamp`, `accepted_at` | ziua apare după ce Collector-ul salvează închiderea (după 16:00 ora New York); ziua curentă nu apare |
| privirea generală | `asOf` = cea mai veche `source_timestamp` folosită | recalculată după fiecare ciclu al Collector-ului (1 min) |
| cache | - | cache local 5 s, Redis 30 s, niciodată mai vechi decât regula de mai sus |

**Ordonarea acțiunilor în tendințe:** doar acțiuni `active` cu un preț acceptat în ziua de
tranzacționare curentă, sortate după `volumeRatio` descrescător, apoi `|changePercent|`
descrescător, apoi `symbol` crescător (ca ordinea să fie stabilă). Maximum 50 de acțiuni.

---

## 2. Endpoint-urile clientului

### 2.1 Inventarul

| Acțiunea produsului | Metodă și cale cu versiune | Parametri sau corp | Succes | Regulă de acces |
|---|---|---|---|---|
| Privirea generală asupra pieței | `GET /v1/market/overview` | - | 200 `MarketOverview` | public |
| Lista acțiunilor, filtrare, căutare după nume sau simbol | `GET /v1/stocks` | `q`, `sector`, `exchange`, `minPrice`, `maxPrice`, `sort`, `limit`, `cursor` | 200 `StockPage` | public |
| Acțiunile în tendințe | `GET /v1/stocks/trending` | `sector`, `limit`, `cursor` | 200 `TrendingPage` | public |
| Detaliile acțiunii și cel mai recent preț | `GET /v1/stocks/{symbol}` | `symbol` | 200 `StockDetail` | public; cu token apare și `inWatchlist` |
| Istoricul zilnic al prețurilor | `GET /v1/stocks/{symbol}/daily-prices` | `symbol`, `from`, `to` | 200 `DailyPriceHistory` | public |
| Citește Watchlist-ul | `GET /v1/me/watchlist` | `limit`, `cursor` | 200 `WatchlistPage` | Bearer, doar Watchlist-ul meu |
| Adaugă o acțiune | `PUT /v1/me/watchlist/items/{symbol}` | `symbol`, fără corp | 201 (nou) sau 200 (exista) `WatchlistItem` | Bearer, doar Watchlist-ul meu |
| Elimină o acțiune | `DELETE /v1/me/watchlist/items/{symbol}` | `symbol` | 204 | Bearer, doar Watchlist-ul meu |

```mermaid
flowchart LR
    pub([Oricine]) --> a1[GET /v1/market/overview]
    pub --> a2[GET /v1/stocks]
    pub --> a3[GET /v1/stocks/trending]
    pub --> a4[GET /v1/stocks/symbol]
    pub --> a5[GET /v1/stocks/symbol/daily-prices]
    usr([Utilizator cu token]) --> w1[GET /v1/me/watchlist]
    usr --> w2[PUT /v1/me/watchlist/items/symbol]
    usr --> w3[DELETE /v1/me/watchlist/items/symbol]
```

Am ales `PUT` pentru adăugare pentru că acțiunea e identificată de simbol în URL: dacă
clientul repetă cererea (de exemplu după un răspuns pierdut), nu apare un duplicat.

### 2.2 Detaliile fiecărei operații

**`GET /v1/market/overview` - privirea generală**

Fără parametri. Erori: 429, 503.

```json
{
  "marketStatus": "OPEN",
  "asOf": "2026-12-02T15:45:00Z",
  "stale": false,
  "advancers": 312,
  "decliners": 176,
  "unchanged": 12,
  "topGainers": [
    { "symbol": "NVDA", "name": "NVIDIA Corporation", "quote": { "price": 142.85, "changePercent": 5.35, "...": "..." }, "...": "..." },
    { "symbol": "AAPL", "name": "Apple Inc.", "quote": { "price": 231.40, "changePercent": 1.45, "...": "..." }, "...": "..." }
  ],
  "topLosers": [
    { "symbol": "XOM", "name": "Exxon Mobil Corporation", "quote": { "price": 109.30, "changePercent": -2.37, "...": "..." }, "...": "..." },
    { "symbol": "MSFT", "name": "Microsoft Corporation", "quote": { "price": 418.20, "changePercent": -0.84, "...": "..." }, "...": "..." }
  ]
}
```

**`GET /v1/stocks` - lista, filtrarea și căutarea**

| Parametru | Obligatoriu | Implicit | Validare |
|---|---|---|---|
| q | nu | fără căutare | 1-40 caractere; caută la începutul simbolului și oriunde în nume, fără diferență de majuscule |
| sector | nu | toate | max 40 caractere, de ex. `Technology` |
| exchange | nu | toate | `NASDAQ` sau `NYSE` |
| minPrice | nu | fără limită | număr >= 0 |
| maxPrice | nu | fără limită | număr >= 0 și >= `minPrice` |
| sort | nu | `symbol` | `symbol`, `changePercent`, `-changePercent` |
| limit | nu | 20 | 1-100 |
| cursor | nu | prima pagină | valoarea `nextCursor` primită |

Ordonare: după `sort`, apoi mereu `symbol`. Doar acțiuni `active`. Erori: 400, 429.

Pagină filtrată (`GET /v1/stocks?sector=Technology&q=a&limit=2`):

```json
{
  "items": [
    {
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "currency": "USD",
      "quote": {
        "price": 231.40,
        "previousClose": 228.10,
        "change": 3.30,
        "changePercent": 1.45,
        "dayVolume": 41250000,
        "sourceTimestamp": "2026-12-02T15:45:00Z",
        "acceptedAt": "2026-12-02T16:00:04Z",
        "delayMinutes": 15,
        "dataAgeSeconds": 905,
        "stale": false
      }
    },
    {
      "symbol": "MSFT",
      "name": "Microsoft Corporation",
      "exchange": "NASDAQ",
      "sector": "Technology",
      "currency": "USD",
      "quote": {
        "price": 418.20,
        "previousClose": 421.75,
        "change": -3.55,
        "changePercent": -0.84,
        "dayVolume": 18300000,
        "sourceTimestamp": "2026-12-02T15:45:00Z",
        "acceptedAt": "2026-12-02T16:00:04Z",
        "delayMinutes": 15,
        "dataAgeSeconds": 905,
        "stale": false
      }
    }
  ],
  "limit": 2,
  "nextCursor": "eyJzeW1ib2wiOiJNU0ZUIn0"
}
```

Rezultat gol (`GET /v1/stocks?q=zzzz`):

```json
{ "items": [], "limit": 20, "nextCursor": null }
```

**`GET /v1/stocks/trending` - acțiunile în tendințe**

| Parametru | Obligatoriu | Implicit | Validare |
|---|---|---|---|
| sector | nu | toate | max 40 caractere |
| limit | nu | 10 | 1-50 |
| cursor | nu | prima pagină | `nextCursor` |

Ordonarea e cea din §1.5. Erori: 400, 429.

```json
{
  "items": [
    { "rank": 1, "symbol": "NVDA", "name": "NVIDIA Corporation", "exchange": "NASDAQ", "sector": "Technology",
      "currency": "USD", "volumeRatio": 1.84,
      "quote": { "price": 142.85, "previousClose": 135.60, "change": 7.25, "changePercent": 5.35, "dayVolume": 298400000,
                 "sourceTimestamp": "2026-12-02T15:45:00Z", "acceptedAt": "2026-12-02T16:00:04Z",
                 "delayMinutes": 15, "dataAgeSeconds": 905, "stale": false } },
    { "rank": 2, "symbol": "AAPL", "name": "Apple Inc.", "exchange": "NASDAQ", "sector": "Technology",
      "currency": "USD", "volumeRatio": 1.37,
      "quote": { "price": 231.40, "previousClose": 228.10, "change": 3.30, "changePercent": 1.45, "dayVolume": 41250000,
                 "sourceTimestamp": "2026-12-02T15:45:00Z", "acceptedAt": "2026-12-02T16:00:04Z",
                 "delayMinutes": 15, "dataAgeSeconds": 905, "stale": false } }
  ],
  "limit": 2,
  "nextCursor": "eyJyYW5rIjoyfQ",
  "asOf": "2026-12-02T15:45:00Z"
}
```

Listă goală (înainte de deschiderea bursei, nu există încă prețuri pentru ziua curentă):

```json
{ "items": [], "limit": 10, "nextCursor": null, "asOf": null }
```

**`GET /v1/stocks/{symbol}` - detaliile acțiunii**

| Parametru | Obligatoriu | Implicit | Validare |
|---|---|---|---|
| symbol | da | - | `^[A-Z][A-Z0-9.]{0,9}$`, de ex. `AAPL`, `BRK.B` |
| Authorization | nu | - | dacă e trimis, trebuie să fie valid; atunci apare `inWatchlist` |

Erori: 400 (simbol invalid, de ex. `aapl`), 404 (`STOCK_NOT_FOUND`), 429.

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "exchange": "NASDAQ",
  "sector": "Technology",
  "currency": "USD",
  "description": "Apple proiectează și vinde iPhone, Mac și servicii digitale.",
  "active": true,
  "quote": {
    "price": 231.40,
    "previousClose": 228.10,
    "change": 3.30,
    "changePercent": 1.45,
    "dayVolume": 41250000,
    "sourceTimestamp": "2026-12-02T15:45:00Z",
    "acceptedAt": "2026-12-02T16:00:04Z",
    "delayMinutes": 15,
    "dataAgeSeconds": 905,
    "stale": false
  },
  "dayHigh": 232.10,
  "dayLow": 227.95,
  "week52High": 237.49,
  "week52Low": 164.08,
  "inWatchlist": false
}
```

**`GET /v1/stocks/{symbol}/daily-prices` - istoricul zilnic**

| Parametru | Obligatoriu | Implicit | Validare |
|---|---|---|---|
| symbol | da | - | ca mai sus |
| from | nu | azi - 30 zile | dată, `from <= to` |
| to | nu | ultima zi închisă | dată, max 365 de zile după `from` |

Zile ordonate crescător după `tradeDate`. Erori: 400, 404, 429.

```json
{
  "symbol": "AAPL",
  "currency": "USD",
  "from": "2026-11-25",
  "to": "2026-12-01",
  "items": [
    { "tradeDate": "2026-11-25", "open": 225.10, "high": 227.30, "low": 224.50, "close": 226.80, "volume": 38900000 },
    { "tradeDate": "2026-11-26", "open": 226.90, "high": 229.00, "low": 226.10, "close": 228.40, "volume": 35100000 },
    { "tradeDate": "2026-11-28", "open": 228.50, "high": 229.10, "low": 227.20, "close": 227.90, "volume": 21400000 },
    { "tradeDate": "2026-12-01", "open": 228.00, "high": 229.60, "low": 226.70, "close": 228.10, "volume": 40200000 }
  ]
}
```

(27 noiembrie lipsește pentru că bursa a fost închisă.)

**`GET /v1/me/watchlist` - citește Watchlist-ul**

| Parametru | Obligatoriu | Implicit | Validare |
|---|---|---|---|
| Authorization | da | - | `Bearer <JWT>` |
| limit | nu | 20 | 1-100 |
| cursor | nu | prima pagină | `nextCursor` |

Serverul citește doar Watchlist-ul cu `owner_user_id = sub` din token. Ordonare: `addedAt`
descrescător, apoi `symbol`. Erori: 400, 401, 429.

```json
{
  "items": [
    { "stock": { "symbol": "AAPL", "name": "Apple Inc.", "quote": { "price": 231.40, "changePercent": 1.45, "...": "..." }, "...": "..." },
      "addedAt": "2026-11-20T09:12:00Z" },
    { "stock": { "symbol": "NVDA", "name": "NVIDIA Corporation", "quote": { "price": 142.85, "changePercent": 5.35, "...": "..." }, "...": "..." },
      "addedAt": "2026-11-28T14:30:00Z" }
  ],
  "limit": 20,
  "nextCursor": null,
  "itemCount": 2,
  "maxItems": 50
}
```

Watchlist gol (utilizator nou, încă nu există rândul `watchlist`):

```json
{ "items": [], "limit": 20, "nextCursor": null, "itemCount": 0, "maxItems": 50 }
```

**`PUT /v1/me/watchlist/items/{symbol}` - adaugă o acțiune**

| Intrare | Obligatoriu | Validare |
|---|---|---|
| Authorization | da | `Bearer <JWT>` |
| symbol (cale) | da | ca mai sus; acțiunea trebuie să existe și să fie `active` |
| corp | nu există | - |

Clientul nu trimite `ownerUserId` sau `addedAt` - le pune serverul. Dacă utilizatorul nu are
încă Watchlist, serverul îl creează. Răspuns `201` dacă a fost adăugată acum, `200` dacă era
deja (fără duplicat). Erori: 400, 401, 404, 409 (`WATCHLIST_FULL`, maxim 50), 429.

```json
{
  "stock": {
    "symbol": "AAPL",
    "name": "Apple Inc.",
    "exchange": "NASDAQ",
    "sector": "Technology",
    "currency": "USD",
    "quote": { "price": 231.40, "changePercent": 1.45, "...": "..." }
  },
  "addedAt": "2026-12-02T16:05:10Z"
}
```

**`DELETE /v1/me/watchlist/items/{symbol}` - elimină o acțiune**

Serverul șterge doar din Watchlist-ul utilizatorului din token. Răspuns `204` fără corp, și
dacă acțiunea nu era în listă (cererea se poate repeta în siguranță). Erori: 400, 401,
404 (simbolul nu există deloc), 429.

### 2.3 Coduri de stare și structura erorii

| Cod | Când | `error.code` |
|---|---|---|
| 200 | citire reușită; acțiunea era deja în Watchlist | - |
| 201 | acțiune adăugată în Watchlist | - |
| 204 | acțiune eliminată | - |
| 400 | date de intrare invalide: simbol cu litere mici, `limit` 500, `from > to`, `minPrice > maxPrice` | `VALIDATION_ERROR` |
| 401 | lipsește token-ul sau nu e valid | `UNAUTHENTICATED` |
| 404 | simbolul nu există | `STOCK_NOT_FOUND` |
| 409 | Watchlist plin (50) | `WATCHLIST_FULL` |
| 429 | prea multe cereri | `RATE_LIMITED` |
| 503 | baza de date sau cache-ul nu sunt disponibile | `TRY_AGAIN` |

O singură structură pentru toate erorile:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Unul sau mai mulți parametri nu sunt valizi.",
    "details": [ { "field": "limit", "issue": "trebuie să fie între 1 și 100" } ],
    "requestId": "req_01JEXK7Q9M"
  }
}
```

### 2.4 Politicile comune ale API-ului

| Politică | Regula |
|---|---|
| Locul versiunii | în cale: `/v1/...` |
| Schimbare compatibilă | adăugarea unui câmp opțional nou în răspuns, de ex. `marketCap` în `StockDetail`; clienții vechi îl ignoră |
| Schimbare incompatibilă | redenumirea `changePercent` în `pctChange` sau schimbarea lui `price` din număr în text; se face doar în `/v2`, iar `/v1` mai rămâne 6 luni |
| Autentificare | OpenID Connect; clientul trimite `Authorization: Bearer <JWT>`; serverul verifică semnătura cu cheile JWKS, `exp`, `iss`, `aud`; `sub` = id-ul utilizatorului |
| Proprietarul | se ia doar din token, niciodată din URL sau corp; fiecare citire și modificare a Watchlist-ului filtrează după `owner_user_id` |
| Paginare | cursor opac; `limit` implicit 20, max 100 (tendințe: implicit 10, max 50); `nextCursor: null` = ultima pagină; ordonarea se termină mereu cu `symbol`, ca să fie stabilă |
| Limite de frecvență | public: 60 cereri/min per IP; cu token: 120 cereri/min per utilizator; modificările Watchlist-ului: 30/min |
| Cum tratează clientul `429` | citește header-ul `Retry-After`, așteaptă atâtea secunde și reîncearcă de maximum 3 ori; `PUT` și `DELETE` se pot repeta în siguranță; între timp UI arată „Prea multe cereri, încercăm din nou...” |

### 2.5 Integrările serverului cu Collector-ul (nu sunt endpoint-uri pentru client)

```mermaid
flowchart LR
    provider[[Furnizor de date de piață]] -- "cotații întârziate 15 min" --> collector[Collector]
    collector -- "validează și salvează<br/>doar datele acceptate" --> db[(PostgreSQL primar)]
    collector -- "salvează progresul" --> state[(collector_sync_state)]
    collector -- "golește cheile vechi" --> redis[(Redis)]
    db -- "replicare" --> replica[(Replică de citire)]
    api[API] --> replica
    api --> redis
```

| Integrare | Cine apelează | Ce face |
|---|---|---|
| Cotații | Collector → furnizor `GET /quotes?symbols=...&since=<last_source_timestamp>`, la fiecare minut cât piața e deschisă | acceptă un preț doar dacă `price > 0`, `source_timestamp` nu e în viitor și e mai nou decât cel salvat; scrie `latest_quote`, apoi mută `last_source_timestamp` |
| Prețuri zilnice | Collector → furnizor `GET /eod?date=<zi>`, după închiderea bursei | acceptă rândul doar dacă `low <= open, close <= high`; scrie `daily_price` și `last_trade_date` |
| Restart | Collector-ul pornește din nou | citește `collector_sync_state` și continuă de la `last_source_timestamp` / `last_trade_date`; scrierile sunt „upsert”, deci repetarea unui ciclu nu strică datele |
| Cache | Collector după fiecare ciclu | șterge din Redis cheile pentru tendințe, privirea generală și simbolurile schimbate |

Copiile din cache (memoria locală a instanțelor și Redis) nu au endpoint-uri pentru client.

---

## 3. OpenAPI

Am folosit **FastAPI** (Python). Definițiile din cod corespund inventarului de mai sus. Logica
nu este implementată: fiecare funcție e marcată cu `# NEIMPLEMENTAT` și întoarce `501`.

```mermaid
flowchart LR
    m[Modele Pydantic<br/>app/models.py] --> r[Rute FastAPI<br/>app/main.py]
    e[Exemple JSON<br/>app/examples.py] --> r
    r --> g[export_openapi.py]
    g --> y[openapi.yaml<br/>openapi.json]
    y --> s[Swagger UI /docs]
```

| Fișier | Ce conține |
|---|---|
| `app/models.py` | modelele cererilor și răspunsurilor; snake_case în Python, camelCase în JSON |
| `app/examples.py` | exemplele JSON: pagină filtrată, liste goale, erori |
| `app/main.py` | rutele, validarea, autentificarea Bearer, structura erorii, 400 în loc de 422 |
| `export_openapi.py` | scriptul care scrie `openapi.yaml` și `openapi.json` |
| `requirements.txt` | dependențele |

### 3.1 Dependențele (`requirements.txt`)

```text
fastapi==0.115.14
pydantic==2.13.5
uvicorn==0.39.0
PyYAML==6.0.3
```

### 3.2 Modelele (`app/models.py`, extras)

```python
from pydantic import BaseModel, ConfigDict, Field
from pydantic.alias_generators import to_camel

class ApiModel(BaseModel):
    # în Python scriem snake_case, în JSON iese camelCase
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

class Quote(ApiModel):
    price: float                                   # ultimul preț acceptat (întârziat 15 min)
    previous_close: Optional[float] = None
    change: Optional[float] = None                 # DERIVAT
    change_percent: Optional[float] = None         # DERIVAT
    day_volume: Optional[int] = None
    source_timestamp: datetime
    accepted_at: datetime
    delay_minutes: int
    data_age_seconds: int                          # DERIVAT
    stale: bool                                    # DERIVAT

class StockSummary(ApiModel):
    symbol: str
    name: str
    exchange: str
    sector: Optional[str] = None
    currency: str
    quote: Optional[Quote] = None                  # null = încă niciun preț acceptat

class StockPage(ApiModel):
    items: List[StockSummary]
    limit: int
    next_cursor: Optional[str] = None              # null = ultima pagină

class WatchlistItem(ApiModel):
    stock: StockSummary
    added_at: datetime

class ErrorResponse(ApiModel):
    error: ErrorBody                               # code, message, details, requestId
```

### 3.3 Erorile și autentificarea (`app/main.py`, extras)

```python
@app.exception_handler(RequestValidationError)
async def validation_handler(_, exc):
    # FastAPI întoarce implicit 422; noi folosim 400, cum cere laboratorul
    details = [{"field": ".".join(map(str, e["loc"][1:])), "issue": e["msg"]} for e in exc.errors()]
    return error_json(400, "VALIDATION_ERROR", "Unul sau mai mulți parametri nu sunt valizi.", details)

bearer = HTTPBearer(auto_error=False)

def current_user_id(creds = Depends(bearer)) -> str:
    """Proprietarul datelor private se ia DOAR din token."""
    if creds is None:
        raise ApiError(401, "UNAUTHENTICATED", "Lipsește token-ul sau nu este valid.")
    # NEIMPLEMENTAT: verificarea JWT cu JWKS (semnătură, exp, iss, aud) și citirea `sub`
    not_implemented()
```

### 3.4 Rutele (`app/main.py`, extras)

```python
SYMBOL = Path(pattern=r"^[A-Z][A-Z0-9.]{0,9}$", description="Simbolul bursier, de ex. AAPL")

@app.get("/v1/stocks", response_model=StockPage, tags=["Acțiuni"],
         responses={200: ok(StockPage, {"Pagină filtrată (Technology, q=a)": ex.STOCKS_FILTERED_PAGE,
                                        "Listă goală": ex.EMPTY_PAGE}),
                    **E400, **E429})
def list_stocks(
    q: Optional[str] = Query(None, min_length=1, max_length=40),
    sector: Optional[str] = Query(None, max_length=40),
    exchange: Optional[str] = Query(None, pattern=r"^(NASDAQ|NYSE)$"),
    min_price: Optional[float] = Query(None, alias="minPrice", ge=0),
    max_price: Optional[float] = Query(None, alias="maxPrice", ge=0),
    sort: StockSort = Query(StockSort.symbol),
    limit: int = Query(20, ge=1, le=100),
    cursor: Optional[str] = Query(None),
):
    # NEIMPLEMENTAT: citește din replica de citire; minPrice > maxPrice dă 400
    not_implemented()


@app.get("/v1/stocks/{symbol}/daily-prices", response_model=DailyPriceHistory, tags=["Acțiuni"])
def get_daily_prices(symbol: str = SYMBOL,
                     from_date: Optional[date] = Query(None, alias="from"),
                     to_date: Optional[date] = Query(None, alias="to")):
    # NEIMPLEMENTAT: citește din daily_price; interval > 365 zile dă 400
    not_implemented()


@app.put("/v1/me/watchlist/items/{symbol}", response_model=WatchlistItem, status_code=201,
         tags=["Watchlist"], responses={200: ..., 400: ..., 401: ..., 404: ..., 409: ..., 429: ...})
def add_to_watchlist(symbol: str = SYMBOL, user_id: str = Depends(current_user_id)):
    # NEIMPLEMENTAT: INSERT ... ON CONFLICT (watchlist_id, stock_id) DO NOTHING
    not_implemented()


@app.delete("/v1/me/watchlist/items/{symbol}", status_code=204, tags=["Watchlist"])
def remove_from_watchlist(symbol: str = SYMBOL, user_id: str = Depends(current_user_id)):
    # NEIMPLEMENTAT: DELETE ... WHERE owner_user_id = :user_id AND stock_id = :stock_id
    not_implemented()
```

La fel sunt definite `GET /v1/market/overview`, `GET /v1/stocks/trending`,
`GET /v1/stocks/{symbol}` și `GET /v1/me/watchlist`.

### 3.5 Generarea (`export_openapi.py`)

```python
import json, yaml
from app.main import app

schema = app.openapi()
json.dump(schema, open("openapi.json", "w", encoding="utf-8"), ensure_ascii=False, indent=2)
yaml.safe_dump(schema, open("openapi.yaml", "w", encoding="utf-8"), allow_unicode=True, sort_keys=False)
```

**Comenzile:**

```bash
pip install -r requirements.txt
```

```bash
python export_openapi.py
```

Rezultat: `OK: 7 căi scrise în openapi.yaml și openapi.json` (7 căi, 8 operații, pentru că
`PUT` și `DELETE` folosesc aceeași cale).

Pentru vizualizare:

```bash
uvicorn app.main:app --reload
```

Apoi se deschide `http://localhost:8000/docs`. Fișierul `openapi.yaml` se poate deschide și în
https://editor.swagger.io/.

### 3.6 Extras din `openapi.yaml` generat

```yaml
openapi: 3.1.0
info:
  title: Personal Investment Dashboard API
  version: 1.0.0
paths:
  /v1/stocks:
    get:
      tags: [Acțiuni]
      summary: 'Lista acțiunilor: căutare după nume sau simbol și filtrare'
      parameters:
      - name: q
        in: query
        required: false
        schema: {anyOf: [{type: string, minLength: 1, maxLength: 40}, {type: 'null'}]}
      - name: limit
        in: query
        required: false
        schema: {type: integer, maximum: 100, minimum: 1, default: 20}
      responses:
        '200':
          content:
            application/json:
              schema: {$ref: '#/components/schemas/StockPage'}
              examples:
                Pagină filtrată (Technology, q=a): {...}
                Listă goală:
                  value: {items: [], limit: 20, nextCursor: null}
        '400':
          description: Date de intrare invalide
          content:
            application/json:
              schema: {$ref: '#/components/schemas/ErrorResponse'}
  /v1/me/watchlist/items/{symbol}:
    put:
      tags: [Watchlist]
      security:
      - HTTPBearer: []
      parameters:
      - name: symbol
        in: path
        required: true
        schema: {type: string, pattern: '^[A-Z][A-Z0-9.]{0,9}$'}
components:
  securitySchemes:
    HTTPBearer: {type: http, scheme: bearer}
```

### 3.7 Verificarea în Swagger UI

Lista operațiilor (corespunde cu inventarul din §2.1; cele 4 operații cu lacăt acceptă Bearer):

![Swagger - lista endpoint-urilor](swagger-endpoints.jpg)

Exemplul „Pagină filtrată” la `GET /v1/stocks`:

![Swagger - pagină filtrată](swagger-filtered-page.jpg)

Exemplul „Listă goală” și eroarea `400` cu structura `ErrorResponse`:

![Swagger - listă goală și eroare](swagger-empty-and-error.jpg)

| Ce am verificat | Rezultat |
|---|---|
| toate cele 8 operații din inventar apar în Swagger | da |
| câmpurile API sunt camelCase (`changePercent`, `nextCursor`, `sourceTimestamp`) | da |
| `PUT /v1/me/watchlist/items/{symbol}` nu primește `ownerUserId` sau `addedAt` | da, nu are corp |
| endpoint-urile Watchlist au lacăt (Bearer) | da |
| `GET /v1/stocks` are „Pagină filtrată” și „Listă goală” | da |
| erorile au exemplul `ErrorResponse` și codul 400 | da, după corectarea 1 |
| `nextCursor: null` apare în lista goală | da, după corectarea 2 |
| `429` are header-ul `Retry-After` | da |

**Nepotriviri găsite și corectate în sursă, apoi am regenerat:**

1. FastAPI adaugă automat un răspuns `422 Validation Error` la fiecare operație. Laboratorul
   cere `400`, așa că am schimbat handler-ul de validare și am scos acel 422 din OpenAPI.
2. FastAPI scoate valorile `null` din exemple, așa că în Swagger lista goală apărea fără
   `nextCursor`. Am pus exemplele înapoi exact cum sunt definite în `examples.py`.

---

## 4. Fluxul clientului

```text
Open trending Stocks -> open one Stock for more market data -> add it to Watchlist
```

URL de bază: `https://api.dashboard.example`. Token-ul se obține la login de la Identity
Provider și se trimite ca `Authorization: Bearer eyJhbGciOi...`.

```mermaid
sequenceDiagram
    actor U as Utilizator
    participant App as Aplicația
    participant API as Dashboard API

    U->>App: deschide ecranul Tendințe
    App->>API: 1. GET /v1/stocks/trending?limit=10
    API-->>App: 200 lista în tendințe
    U->>App: apasă pe AAPL
    App->>API: 2. GET /v1/stocks/AAPL cu Bearer
    App->>API: 3. GET /v1/stocks/AAPL/daily-prices?from=2026-11-02&to=2026-12-01
    API-->>App: 200 detalii și 200 istoric
    U->>App: apasă Adaugă în Watchlist
    App->>API: 4. PUT /v1/me/watchlist/items/AAPL cu Bearer
    API-->>App: 201 elementul adăugat
```

**Endpoint-urile, în ordinea apelurilor**

| # | Cerere | Autentificare | Răspuns |
|---|---|---|---|
| 1 | `GET https://api.dashboard.example/v1/stocks/trending?limit=10` | nu | `200`, lista din §2.2 (tendințe) |
| 2 | `GET https://api.dashboard.example/v1/stocks/AAPL` | Bearer (opțional, pentru `inWatchlist`) | `200`, detaliile din §2.2, cu `quote` și `inWatchlist: false` |
| 3 | `GET https://api.dashboard.example/v1/stocks/AAPL/daily-prices?from=2026-11-02&to=2026-12-01` | nu | `200`, istoricul din §2.2, pentru grafic |
| 4 | `PUT https://api.dashboard.example/v1/me/watchlist/items/AAPL` | Bearer (obligatoriu) | `201`, elementul din §2.2; dacă era deja, `200` |

Cererile 2 și 3 sunt datele de piață pentru ecranul de detalii și se trimit în paralel. După
pasul 4, aplicația schimbă butonul în „În Watchlist” fără o cerere nouă. `GET /v1/me/watchlist`
se apelează doar când utilizatorul deschide ecranul Watchlist.

Exemplu de cerere completă pentru pasul 4:

```http
PUT /v1/me/watchlist/items/AAPL HTTP/1.1
Host: api.dashboard.example
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{ "stock": { "symbol": "AAPL", "name": "Apple Inc.", "quote": { "price": 231.40, "changePercent": 1.45 } },
  "addedAt": "2026-12-02T16:05:10Z" }
```

**Ce afișează UI-ul**

| Ecran | La încărcare | La succes | Listă goală | Când cererea eșuează |
|---|---|---|---|---|
| Tendințe | 5 rânduri gri (skeleton) | simbol, nume, preț, `changePercent` verde / roșu, eticheta „întârziat 15 min”; dacă `stale`, „date vechi” | „Încă nu sunt acțiuni în tendințe azi. Bursa se deschide la 09:30 (New York).” | „Nu am putut încărca lista” + „Încearcă din nou”; la 429 așteaptă `Retry-After` |
| Detalii acțiune | skeleton pentru preț și grafic | preț, schimbare, maxim / minim zi și 52 săptămâni, „actualizat la 15:45”, grafic pe zile | graficul fără puncte: „Nu există istoric pentru perioada aleasă” | 404: „Acțiunea nu există”; altă eroare: mesaj + „Încearcă din nou”; dacă doar istoricul eșuează, prețul rămâne și graficul arată eroarea |
| Adaugă în Watchlist | butonul devine spinner și e dezactivat | butonul devine „În Watchlist ✓” | - | 401: trimite la login; 409: „Watchlist-ul are deja 50 de acțiuni”; rețea căzută: reîncearcă același `PUT` (e sigur) |
