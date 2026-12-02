# Database Schema & FastAPI Specification

## SQLite Relational Schema

### `dim_counties`
- `county_fips` (`TEXT PRIMARY KEY`) — 5-digit FIPS code (e.g., `"13121"`, `"24510"`)
- `county_name` (`TEXT NOT NULL`)
- `state_abbr` (`TEXT NOT NULL`) — `'GA'` or `'MD'`
- `region_group` (`TEXT NOT NULL`) — `'Metro Atlanta'` or `'Maryland'`
- `total_population` (`INTEGER`)

### `fact_health_outcomes` (CDC PLACES)
- `outcome_id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
- `county_fips` (`TEXT NOT NULL REFERENCES dim_counties(county_fips)`)
- `measure_id` (`TEXT NOT NULL`) — e.g., `'DIABETES'`, `'BPHIGH'`, `'ACCESS2'`, `'CHECKUP'`
- `data_value` (`REAL`) — Age-adjusted prevalence (%)
- `low_confidence_limit` (`REAL`)
- `high_confidence_limit` (`REAL`)
- `year` (`INTEGER NOT NULL`)

### `fact_provider_supply` (HRSA AHRF)
- `supply_id` (`INTEGER PRIMARY KEY AUTOINCREMENT`)
- `county_fips` (`TEXT NOT NULL REFERENCES dim_counties(county_fips)`)
- `primary_care_physicians` (`INTEGER`)
- `pcp_per_100k` (`REAL`)
- `uninsured_pct` (`REAL`)
- `year` (`INTEGER NOT NULL`)

## FastAPI Endpoints
- `GET /health` — Service health check and database connection verification
- `GET /counties?region={Metro Atlanta|Maryland}` — List counties, FIPS codes, states, and populations
- `GET /metrics/{measure_id}?region={optional}` — CDC PLACES prevalence and 95% confidence intervals
- `GET /workforce?region={optional}` — HRSA primary care provider counts and per-100k ratios
- `GET /compare?fips_a={fips}&fips_b={fips}` — Side-by-side health outcomes and provider supply for two counties