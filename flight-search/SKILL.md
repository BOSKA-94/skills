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
          "PLN", ob["price"]["value"],
          ob["flightNumber"])
```

Response fields per fare:
- `outbound.departureDate` / `arrivalDate` — ISO datetime string
- `outbound.price.value` — price in local currency (PLN for Polish airports)
- `outbound.flightNumber` — e.g. `FR7040`
- `outbound.arrivalAirport.iataCode` — destination IATA

---

## Wizz Air API

Requires discovering the current version number first — it changes with releases.

### Step 1: Discover the current API version

```bash
curl -s "https://wizzair.com/" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" \
  -L | grep -oE '"apiUrl":"https://be\.wizzair\.com/[0-9]+\.[0-9]+\.[0-9]+'
```

This returns something like `"apiUrl":"https://be.wizzair.com/28.10.1`. Extract `28.10.1` as the version.

In Python:
```python
import subprocess, re

def get_wizz_version():
    r = subprocess.run(
        ["curl", "-s", "https://wizzair.com/",
         "-H", "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36",
         "-L"],
        capture_output=True, text=True
    )
    m = re.search(r'be\.wizzair\.com/(\d+\.\d+\.\d+)', r.stdout)
    return m.group(1) if m else None
```

### Step 2: Query the timetable endpoint

`POST https://be.wizzair.com/{VERSION}/Api/search/timetable`

The CSRF token header is required but any non-empty string works — the validation is loose.

```bash
VERSION="28.10.1"  # from Step 1

curl -s -X POST "https://be.wizzair.com/${VERSION}/Api/search/timetable" \
  -H "Content-Type: application/json;charset=UTF-8" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" \
  -H "Origin: https://wizzair.com" \
  -H "x-requestverificationtoken: dummy" \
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

In Python:
```python
import json, subprocess

def wizz_timetable(version, dep, arr, date_from, date_to, adults=1):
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
        "-H", "User-Agent: Mozilla/5.0",
        "-H", "Origin: https://wizzair.com",
        "-H", "x-requestverificationtoken: dummy",
        "-d", payload,
    ], capture_output=True, text=True)
    return json.loads(r.stdout).get("outboundFlights", [])
```

Response fields per flight:
- `departureDate` — ISO date of the day (time is midnight)
- `departureDates` — list of actual departure times for that day
- `price.amount` — fare in currency (PLN for Polish airports)
- `price.currencyCode` — e.g. `PLN`

Note: this endpoint returns one result per day, not per individual flight. Use `departureDates[0]` for the actual departure time.

---

## Typical workflow

1. Query **outbound** flights (all destinations or a specific route) for your departure date
2. Filter results to coastal/relevant destinations using a set of IATA codes
3. Query **return** flights from those destinations back to your home airports
4. Combine into round-trip totals and sort by price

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
COASTAL = {
    'ZAD','SPU','DBV','BRI','RMI','NAP','RHO','HER','CHQ','ATH',
    'JMK','SMI','MLA','PMI','IBZ','AGP','ALC','VLC','BCN','NCE',
    'VAR','LCA','FAO','OLB','AHO','CTA','PMO','CAG','SUF','REG',
    'PSA','GRO','CIA','BGY','VCE','TPS','LMP',
}
```

---

## Skill location and tool compatibility

The SKILL.md format is recognised by multiple AI coding tools. Where you store the file determines whether it is discovered automatically or must be referenced manually.

### Auto-discovery (recommended)

Move the skill to one of the standard global directories and every supported tool will find it without any extra flags:

```bash
mkdir -p ~/.agents/skills/flight-search
mv ~/skills/flight-search/SKILL.md ~/.agents/skills/flight-search/SKILL.md
```

`~/.agents/skills/` is the cross-tool standard and works everywhere. Alternatively use a tool-specific directory:

| Tool | Global auto-discovery path |
|---|---|
| Warp / Oz | `~/.warp/skills/flight-search/SKILL.md` |
| Claude Code | `~/.claude/skills/flight-search/SKILL.md` |
| Cursor | `~/.cursor/skills/flight-search/SKILL.md` |
| GitHub Copilot | `~/.copilot/skills/flight-search/SKILL.md` |
| OpenAI Codex | `~/.codex/skills/flight-search/SKILL.md` |
| Gemini | `~/.gemini/skills/flight-search/SKILL.md` |
| Any of the above | `~/.agents/skills/flight-search/SKILL.md` |

For project-scoped skills (only available inside a specific repo), use the same directory names without `~/`, e.g. `.agents/skills/flight-search/SKILL.md` at the repo root.

### Manual invocation (custom path)

If the skill stays at a custom path (e.g. `~/skills/flight-search/SKILL.md`), reference it explicitly:

**Warp — natural language:**
> "find flights from Warsaw to Bari, use my flight-search skill at `~/skills/flight-search/SKILL.md`"

**Warp — slash command** (only works after auto-discovery; not available for custom paths).

**Oz CLI:**
```bash
oz agent run --skill ~/skills/flight-search/SKILL.md --prompt "find flights from Warsaw to Bari July 23-26"
```

**Claude Code:**
```bash
claude --skill ~/skills/flight-search/SKILL.md "find flights from Warsaw to Bari July 23-26"
```

**Cursor / Copilot / others:** attach or reference the file in the chat context manually — exact method depends on the tool's UI.
