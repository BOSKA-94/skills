---
name: flight-search
description: Search for flights using the Ryanair and Wizz Air public APIs via curl. Use when the user wants to find flights, check prices, compare routes, or look up availability on Ryanair or Wizz Air — even if they don't say "API". Handles one-way and round trips, single or multiple departure airports.
---

# Flight Search via Ryanair & Wizz Air APIs

Query both low-cost airlines programmatically to get real-time prices and schedules.

---

## Ryanair API

No authentication required. Stable public endpoint.

### One-way fare search

```bash
curl -s "https://www.ryanair.com/api/farfnd/v4/oneWayFares?\
departureAirportIataCode=KRK\
&outboundDepartureDateFrom=2026-06-25\
&outboundDepartureDateTo=2026-06-28\
&language=en&limit=200&market=en-gb&offset=0&searchMode=ALL" \
  -H "Accept: application/json"
```

Key parameters:
- `departureAirportIataCode` — IATA code of the origin airport
- `outboundDepartureDateFrom` / `outboundDepartureDateTo` — date range (YYYY-MM-DD)
- `limit` — max results (use 200 for full coverage)
- `searchMode=ALL` — returns all destinations, not just cheapest

### Parse with Python

```python
import json, subprocess

def ryanair_fares(dep_iata, date_from, date_to):
    url = (
        f"https://www.ryanair.com/api/farfnd/v4/oneWayFares"
        f"?departureAirportIataCode={dep_iata}"
        f"&outboundDepartureDateFrom={date_from}"
        f"&outboundDepartureDateTo={date_to}"
        f"&language=en&limit=200&market=en-gb&offset=0&searchMode=ALL"
    )
    r = subprocess.run(["curl", "-s", url, "-H", "Accept: application/json"],
                       capture_output=True, text=True)
    return json.loads(r.stdout).get("fares", [])

for f in ryanair_fares("KRK", "2026-06-25", "2026-06-25"):
    ob = f["outbound"]
    print(ob["arrivalAirport"]["iataCode"],
          ob["departureDate"][11:16], "->", ob["arrivalDate"][11:16],
          ob["price"]["value"], ob["price"]["currencyCode"],
          ob["flightNumber"])
```

Response fields per fare:
- `outbound.departureDate` / `arrivalDate` — ISO datetime string
- `outbound.price.value` — price in the **departure airport's local currency**
- `outbound.price.currencyCode` — always read this; do **not** assume PLN. Polish airports return PLN, Italian airports return EUR, Greek airports return EUR, Croatian airports return EUR, etc.
- `outbound.flightNumber` — e.g. `FR7040`
- `outbound.arrivalAirport.iataCode` — destination IATA

### Round-trip return leg

The farfnd API is departure-only — it cannot search *to* a specific airport. To price the return leg (e.g., Zadar → Krakow), call farfnd **from the destination** and filter by the origin IATA code:

```python
def ryanair_return_fares(destination_iata, origin_iata, date_from, date_to):
    """Return flights from a coastal destination back to the origin airport."""
    all_fares = ryanair_fares(destination_iata, date_from, date_to)
    return [
        f for f in all_fares
        if f["outbound"]["arrivalAirport"]["iataCode"] == origin_iata
    ]

# Example: ZAD → KRK on Jul 26
returns = ryanair_return_fares("ZAD", "KRK", "2026-07-26", "2026-07-26")
```

For a round-trip total: sum the outbound price (KRK → ZAD) and the return price (ZAD → KRK). Do **not** re-query KRK for the return date — that gives a second outbound, not a return price.

**Mixed-currency round trips:** the outbound (from a Polish airport) will be in PLN; the return (from a foreign airport) will be in that country's currency (EUR for Italy, Greece, Croatia, Spain, etc.). Always read `price.currencyCode` on each leg and display both currencies separately, or convert to a common currency before summing. Never add PLN and EUR values as if they were the same unit.

---

## Wizz Air API

Requires discovering the current version number first — it changes with releases.

### Step 1: Discover the current API version and initialize a session

The frontend bundle is served from `www.wizzair.com`. The API version is embedded in it.

**Important:** A real server-issued `RequestVerificationToken` cookie is required. A fake/dummy value causes bot protection to intermittently block requests with an empty response body. You must first hit any `be.wizzair.com` endpoint to receive the cookie.

```bash
# Get version from the frontend
VERSION=$(curl -sL "https://www.wizzair.com/" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" \
  | grep -oE 'be\.wizzair\.com/[0-9]+\.[0-9]+\.[0-9]+' | head -1 | cut -d/ -f2)

# Initialize session — gets RequestVerificationToken + ASP.NET_SessionId cookies
curl -s "https://be.wizzair.com/${VERSION}/Api/asset/MapData?languageCode=en-gb" \
  -c /tmp/wizz_session.txt \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 KHTML, like Gecko Chrome/124.0.0.0 Safari/537.36" \
  -H "Origin: https://www.wizzair.com" \
  -H "Referer: https://www.wizzair.com/" \
  -o /dev/null

TOKEN=$(grep RequestVerificationToken /tmp/wizz_session.txt | awk '{print $NF}')
```

In Python:
```python
import subprocess, re

WIZZ_COOKIE_FILE = "/tmp/wizz_session.txt"

def get_wizz_version_and_session():
    r = subprocess.run(
        ["curl", "-s", "https://www.wizzair.com/",
         "-H", "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36",
         "-L"],
        capture_output=True, text=True
    )
    m = re.search(r'be\.wizzair\.com/(\d+\.\d+\.\d+)', r.stdout)
    version = m.group(1) if m else None
    if not version:
        return None, None
    # Initialize session to get real CSRF token
    subprocess.run([
        "curl", "-s",
        f"https://be.wizzair.com/{version}/Api/asset/MapData?languageCode=en-gb",
        "-c", WIZZ_COOKIE_FILE,
        "-H", "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 KHTML, like Gecko Chrome/124.0.0.0 Safari/537.36",
        "-H", "Origin: https://www.wizzair.com",
        "-H", "Referer: https://www.wizzair.com/",
        "-o", "/dev/null",
    ], capture_output=True, text=True)
    token = None
    with open(WIZZ_COOKIE_FILE) as f:
        for line in f:
            if "RequestVerificationToken" in line:
                token = line.strip().split()[-1]
                break
    return version, token
```

### Step 2: Query the timetable endpoint

`POST https://be.wizzair.com/{VERSION}/Api/search/timetable`

Pass the cookie file AND the real token as the `x-requestverificationtoken` header.

```bash
curl -s -X POST "https://be.wizzair.com/${VERSION}/Api/search/timetable" \
  -H "Content-Type: application/json;charset=UTF-8" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 KHTML, like Gecko Chrome/124.0.0.0 Safari/537.36" \
  -H "Origin: https://www.wizzair.com" \
  -H "Referer: https://www.wizzair.com/en-gb/flights/search" \
  -H "x-requestverificationtoken: ${TOKEN}" \
  -b /tmp/wizz_session.txt \
  -d '{
    "flightList": [
      {"departureStation": "KRK", "arrivalStation": "RHO",
       "from": "2026-06-25", "to": "2026-06-28"}
    ],
    "priceType": "regular",
    "adultCount": 1,
    "childCount": 0,
    "infantCount": 0
  }'
```

**Error handling:**
- `{"validationCodes":["InvalidMarket"]}` with HTTP 400 — Wizz Air doesn't operate this route. Not a session or auth problem; just skip it.
- Empty response body — rate-limited or bot-blocked. Reduce request frequency or refresh the session.

In Python:
```python
import json, subprocess

def wizz_timetable(version, token, dep, arr, date_from, date_to, adults=1):
    payload = json.dumps({
        "flightList": [{"departureStation": dep, "arrivalStation": arr,
                        "from": date_from, "to": date_to}],
        "priceType": "regular",
        "adultCount": adults,
        "childCount": 0,
        "infantCount": 0,
    })
    r = subprocess.run([
        "curl", "-s", "-X", "POST",
        f"https://be.wizzair.com/{version}/Api/search/timetable",
        "-H", "Content-Type: application/json;charset=UTF-8",
        "-H", "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 KHTML, like Gecko Chrome/124.0.0.0 Safari/537.36",
        "-H", "Origin: https://www.wizzair.com",
        "-H", "Referer: https://www.wizzair.com/en-gb/flights/search",
        "-H", f"x-requestverificationtoken: {token}",
        "-b", WIZZ_COOKIE_FILE,
        "-d", payload,
    ], capture_output=True, text=True)
    try:
        data = json.loads(r.stdout)
        if "validationCodes" in data:  # route doesn't exist — not an error
            return []
        return data.get("outboundFlights", [])
    except Exception:
        return []  # empty body = rate limited, silently skip
```

Response fields per flight:
- `departureDate` — ISO date of the day (time is midnight)
- `departureDates` — list of actual departure times for that day
- `price.amount` — fare in currency (PLN for Polish airports)
- `price.currencyCode` — e.g. `PLN`

Note: this endpoint returns one result per day, not per individual flight. Use `departureDates[0]` for the actual departure time.

---

## Ryanair schedules API

The `farfnd` API returns **only the cheapest flight per route per day** — it silently skips other flights on the same route if they cost more. To discover all flights on a specific route, use the schedules API first (no prices), then cross-reference with `farfnd` for the price.

```bash
# All flights on a route for a given month (times in local timezone, no prices)
curl -s "https://services-api.ryanair.com/timtbl/3/schedules/KRK/BRI/years/2026/months/7"
```

In Python:
```python
import subprocess, json

def ryanair_schedules(orig, dest, year, month):
    url = f"https://services-api.ryanair.com/timtbl/3/schedules/{orig}/{dest}/years/{year}/months/{month}"
    r = subprocess.run(["curl", "-s", url, "-H", "Accept: application/json"],
                       capture_output=True, text=True)
    try:
        data = json.loads(r.stdout)
        result = {}
        for day_entry in data.get("days", []):
            day = day_entry["day"]
            result[day] = [
                (f["departureTime"], f["arrivalTime"], f.get("flightNumber", "?"))
                for f in day_entry.get("flights", [])
            ]
        return result
    except: return {}
```

**Important note on times:** the schedules API returns **local times**; the `farfnd` API returns **UTC**. For Polish airports in summer (UTC+2), subtract 2 hours to compare: schedules 08:00 local = farfnd ~06:00.

The `farfnd` price applies to whichever schedule flight it matches. Prices for other flights on the same day are not accessible via API without a browser session — direct the user to the Ryanair website for those.

---

## Presenting results

Always show **all available flights**, not just the cheapest one per airport. Use the schedules API to find which flights exist, `farfnd` for prices, and note when a flight's price requires website verification.

Highlight the best option clearly (e.g. ⭐ or **bold**), but keep all options visible so the user can make an informed choice based on timing preferences, not just price.

---

## Typical workflow

1. Use **schedules API** to get all flight times on the target route and date
2. Use **farfnd API** to get the cheapest fare (matches the cheapest flight in the schedule)
3. For other flights in the schedule, note they exist but prices need website verification
4. For Wizz Air, query the timetable endpoint directly per route
5. Present all flights grouped by departure airport, highlight best value
6. For round trips: query the return leg FROM the destination (see "Round-trip return leg" above), combine with outbound, and show pairings sorted by total

---

## Multi-origin shared destination workflow

When travellers depart from **different cities** (e.g., one from Warsaw, friends from Krakow) and want to meet at the same coastal destination:

1. **Query each origin separately** using farfnd for the outbound date(s).
2. **Intersect the destination sets** — only keep destinations that have a flight from *every* origin.
3. **Query return legs FROM each shared destination** back to each origin (using `ryanair_return_fares` above). A destination is only usable if returns exist for *all* origins.
4. **Compute combined cost** per destination: sum all per-person round-trip prices (outbound + return for each traveller).
5. **Sort by combined total** and present one row per destination.

```python
krk_out = outbound_by_dest("KRK", out_start, out_end)   # {dest: {date: fare}}
wmi_out = outbound_by_dest("WMI", out_start, out_end)
shared  = set(krk_out) & set(wmi_out)

krk_ret = returns_from_dests(shared, "KRK", ret_start, ret_end)  # query from each dest→KRK
wmi_ret = returns_from_dests(shared, "WMI", ret_start, ret_end)
valid   = shared & set(krk_ret) & set(wmi_ret)

for dest in sorted(valid):
    combined = best_out(krk_out, dest) + best_out(wmi_out, dest) \
             + best_ret(krk_ret, dest) + best_ret(wmi_ret, dest)
    print(dest, combined)
```

### Flexible mode: avoid combination explosion

With ±1 day and two origins you get up to 3 × 3 × 3 × 3 = 81 date combinations per destination, producing hundreds of rows. Reduce before presenting:
- **Group by destination** and keep only the single cheapest date combination.
- Apply time-of-day preferences (evening/morning) as a tiebreaker, not a filter.
- Present one row per destination in the final table.

---

## Date flexibility rules

Three modes, triggered only as described — never expand dates unless explicitly asked.

### Mode 1: Default
Search **exact dates only**.

### Mode 2: Flexible dates
Triggered when the user says "flexible dates" or similar. Default window is **±1 day**. If the user specifies a number (e.g. "flexible 2 days" or "flexible 3 days"), use that as N and expand by **±N days**.

Apply time-of-day preferences when presenting results:

For the **outbound** flight:
- Days before the target → **prefer evening departures** (more time at home before leaving)
- Exact day → any time
- Days after the target → **prefer morning departures** (less time lost at the destination)

For the **return** flight:
- Days before the target → **prefer evening departures** (maximises time at the destination)
- Exact day → any time
- Days after the target → **prefer morning departures** (get home earlier)

Label results clearly by offset, e.g. `Jul 22 (-1)`, `Jul 23 (exact)`, `Jul 24 (+1)`.

### Mode 3: Flexible range
Triggered when the user provides a date range without pinning specific days (e.g. "sometime between Jul 20–30"). No offset constraints — search the full range and surface the best combinations by price. No time-of-day preferences required; just sort by price and present all options.

---

## Warsaw airport note

Warsaw has two airports used by low-cost carriers:
- **WMI** — Warsaw Modlin — **Ryanair only**
- **WAW** — Warsaw Chopin — **Wizz Air only** (+ a small number of Ryanair routes)

Critical: **never query Wizz Air with WMI** — the API does not recognise that code and silently returns WAW data, producing duplicate results. Always use:
- Ryanair → query WMI (and optionally WAW)
- Wizz Air → query WAW only

---

## Common coastal destination IATA codes

| Sea | Airport | City |
|---|---|---|
| Adriatic | ZAD | Zadar, Croatia |
| Adriatic | SPU | Split, Croatia |
| Adriatic | DBV | Dubrovnik, Croatia |
| Adriatic | BRI | Bari, Italy |
| Adriatic | RMI | Rimini, Italy |
| Tyrrhenian | NAP | Naples, Italy |
| Aegean | RHO | Rhodes, Greece |
| Aegean | HER | Heraklion, Crete |
| Aegean | CHQ | Chania, Crete |
| Aegean | ATH | Athens, Greece |
| Aegean | JMK | Mykonos, Greece |
| Aegean | SMI | Samos, Greece |
| Mediterranean | MLA | Malta |
| Mediterranean | PMI | Palma, Mallorca |
| Mediterranean | IBZ | Ibiza |
| Mediterranean | AGP | Malaga, Spain |
| Mediterranean | ALC | Alicante, Spain |
| Mediterranean | VLC | Valencia, Spain |
| Mediterranean | BCN | Barcelona, Spain |
| Mediterranean | NCE | Nice, France |
| Black Sea | VAR | Varna, Bulgaria |
| Caspian/East Med | LCA | Larnaca, Cyprus |
| Atlantic | FAO | Faro, Portugal |
| Sardinia | OLB | Olbia |
| Sardinia | AHO | Alghero |
| Sicily | CTA | Catania |
| Sicily | PMO | Palermo |

Use this set to filter Ryanair results:
```python
# Airports directly on the coast or on a sea island — genuine beach destinations
COASTAL_DIRECT = {
    'ZAD','SPU','DBV','BRI','RMI','NAP','RHO','HER','CHQ','ATH',
    'JMK','SMI','MLA','PMI','IBZ','AGP','ALC','VLC','BCN','NCE',
    'VAR','LCA','FAO','OLB','AHO','CTA','PMO','CAG','SUF','REG',
    'TPS','LMP',
}

# Gateway hubs near the coast — NOT beach destinations themselves
# BGY = Milan Bergamo (inland), CIA = Rome Ciampino (30 km from sea),
# PSA = Pisa, GRO = Girona, VCE = Venice (mainland terminal)
COASTAL_GATEWAY = {'PSA', 'GRO', 'CIA', 'BGY', 'VCE'}

# Combined — use for broad filtering, but flag GATEWAY airports in output
COASTAL = COASTAL_DIRECT | COASTAL_GATEWAY
```

---

## Skill usage and tool compatibility

See the [repository README](../README.md) for setup instructions, auto-discovery paths, invocation examples, and how to use skills directly from GitHub.
