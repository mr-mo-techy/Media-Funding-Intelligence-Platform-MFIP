# Media Funding Intelligence Platform (MFIP)
## Data Dictionary & Database Schema

Grounded in the actual field structures observed on your three source sites:

- **GFMD (gfmd.info/fundings)** — a structured funding *listings* aggregator. Each opportunity has clean fields: Organisation, Region, Status, Deadline, Type, Theme, Funding Size (range text), Eligibility (free text), Target Region, Application Language, description, and an apply link.
- **MDIF (mdif.org)** — a donor, not a listings page. MDIF provides debt and equity financing rather than grants, applied for on a rolling basis rather than against a listed opportunity with a deadline.
- **IMS / mediasupport.org** — a donor/implementer with no public opportunity-listing page at all. Funding happens through partnerships, not open calls.

This mix is exactly why the schema needs a **Donors** table independent of **Opportunities** — some real sources give you donor profile data with zero associated opportunities, and the model has to hold that gracefully rather than assuming every donor has listed calls.

---

## 1. Entity-Relationship Overview

```
Donors (1) ────< (many) Opportunities >──── (many) Themes
   │                     │        \
   │                     │         \──< (many) Opportunity_Countries >──── (1) Countries
   │                     │
   │                     └──< (many) Pipeline
   │
   └──< (many) Donor_Countries >──── (1) Countries
```

- One **Donor** can have many **Opportunities** (or zero, e.g. IMS).
- One **Opportunity** belongs to exactly one **Donor**.
- One **Opportunity** can span multiple **Countries** (GFMD's "Global" / multi-region opportunities) → junction table.
- One **Opportunity** can have multiple **Themes** (an AI + investigative journalism grant, for example) → junction table.
- **Pipeline** tracks a user's relationship to an Opportunity (saved, applied, won) and is the only user-specific table.

---

## 2. Table: `Donors`

| Field | Type | Required | Definition | Example |
|---|---|---|---|---|
| `donor_id` | INT (PK) | Yes | Surrogate key | 1 |
| `donor_name` | VARCHAR(150) | Yes | Standardized organization name — this is the field Phase 4 cleaning exists to protect | Media Development Investment Fund |
| `donor_short_name` | VARCHAR(30) | No | Common acronym, for compact chart labels | MDIF |
| `donor_type` | ENUM | Yes | See note below | Investment Fund |
| `hq_country` | VARCHAR(80) | No | Where the donor is headquartered (not where it funds) | United States |
| `website_url` | VARCHAR(255) | Yes | Root domain | https://www.mdif.org/ |
| `has_public_listings` | BOOLEAN | Yes | Whether this donor publishes opportunities with deadlines, or funds via relationship/rolling application (IMS = false, GFMD-listed donors = true) | false |
| `date_added` | DATE | Yes | When this donor was added to your dataset | 2026-06-10 |
| `notes` | TEXT | No | Free text — e.g. "Funds via partnership, no open call; monitor News page for RFPs" | — |

**`donor_type` ENUM values:** `Grantmaker`, `Investment Fund`, `Foundation`, `Government Agency`, `Multilateral`, `Implementing Organization` — this replaces a single "Grant" assumption. MDIF's debt/equity model and GFMD's pure-grant listings are structurally different funding relationships, and collapsing them into one type would make `Amount` and `Funding Type` in the Opportunities table misleading.

---

## 3. Table: `Opportunities`

| Field | Type | Required | Definition | Example (from GFMD) |
|---|---|---|---|---|
| `opportunity_id` | INT (PK) | Yes | Surrogate key | 1042 |
| `donor_id` | INT (FK → Donors) | Yes | Links to funding organization | 7 |
| `opportunity_title` | VARCHAR(200) | Yes | As published by the source | Original reporting on artificial intelligence and its impacts grant |
| `funding_type` | ENUM | Yes | `Grant`, `Fellowship`, `Award/Prize`, `Scholarship`, `Tender`, `Equity Investment`, `Debt Financing`, `Mentoring`, `Training` | Grant |
| `amount_min` | DECIMAL(12,2) | No | Lower bound of funding size, normalized to numeric | 1000.00 |
| `amount_max` | DECIMAL(12,2) | No | Upper bound | 20000.00 |
| `amount_currency` | VARCHAR(3) | No | ISO currency code — GFMD mixes USD, EUR, GBP | USD |
| `amount_raw_text` | VARCHAR(100) | No | Original text as published — kept because some sources give totals ("€300,000 available in total") not per-award amounts, and collapsing that into min/max silently loses meaning | $1,000–$20,000 |
| `deadline_type` | ENUM | Yes | `Fixed`, `Ongoing`, `Rolling` — GFMD lists real "Ongoing" deadlines that a plain DATE field can't represent | Fixed |
| `deadline_date` | DATE | Conditional | Required if `deadline_type = 'Fixed'`; NULL otherwise | 2026-07-12 |
| `date_posted` | DATE | No | When the donor published it (distinct from when you added it) | — |
| `date_added` | DATE | Yes | When logged into your dataset | 2026-07-02 |
| `status` | ENUM | Yes | `Open`, `Closed`, `Upcoming` — recommend deriving this from `deadline_date` rather than trusting source-reported status, which goes stale | Open |
| `target_region` | VARCHAR(100) | Yes | GFMD's own region taxonomy (e.g. "Global (working in 2 or more regions)") | Global |
| `eligibility_text` | TEXT | No | Free text as published — too varied to normalize into fields without losing meaning | Cross-border teams of journalists/news outlets... |
| `application_language` | VARCHAR(50) | No | Language the application must be submitted in | English |
| `description` | TEXT | No | Summary/abstract | As artificial intelligence grows more influential... |
| `apply_url` | VARCHAR(255) | No | Direct application link (often a third-party form, e.g. Airtable) | — |
| `source_url` | VARCHAR(255) | Yes | The listing page you sourced this from — critical for auditability | https://gfmd.info/fundings/... |
| `source_site` | VARCHAR(50) | Yes | Which of your source sites this came from | GFMD |

**Why `amount_raw_text` exists alongside `amount_min`/`amount_max`:** your three sources already show why. GFMD gives per-award ranges ("$1,000–$20,000"), sometimes a program total ("€300,000 available in total" — not per-recipient), and sometimes nothing ("N/A"). MDIF doesn't publish amounts at all; financing terms are negotiated per deal. If you only store the normalized numeric fields, you lose the distinction between "you could get up to $20k" and "there's $300k split across an unknown number of awardees" — which is exactly the kind of ambiguity a real BI analyst is expected to flag, not silently resolve.

---

## 4. Table: `Themes`

| Field | Type | Required | Definition |
|---|---|---|---|
| `theme_id` | INT (PK) | Yes | Surrogate key |
| `theme_name` | VARCHAR(80) | Yes | Controlled vocabulary — use GFMD's existing taxonomy as your seed list (Artificial Intelligence (AI), Investigative journalism, Media literacy, Freedom of expression, Mis- and Disinformation, Gender equality in media, Environmental journalism, etc.) rather than inventing your own |

**Why controlled, not free text:** the "Most Common Theme" KPI from the dictionary is meaningless if themes are entered as free text — you'll get "AI," "Artificial Intelligence," and "A.I. journalism" as three separate values. Seeding this table directly from GFMD's own filter taxonomy avoids that problem from day one.

## 5. Table: `Opportunity_Themes` (junction)

| Field | Type | Required |
|---|---|---|
| `opportunity_id` | INT (FK → Opportunities) | Yes |
| `theme_id` | INT (FK → Themes) | Yes |

Composite PK on both fields. Needed because a single opportunity can carry multiple themes (the Tarbell AI grant above is tagged only "Artificial Intelligence," but others on GFMD carry 2–3 theme tags).

---

## 6. Table: `Countries`

| Field | Type | Required | Definition |
|---|---|---|---|
| `country_id` | INT (PK) | Yes | Surrogate key |
| `country_name` | VARCHAR(80) | Yes | Standardized (ISO-based) name |
| `iso_code` | CHAR(2) | Yes | ISO 3166-1 alpha-2, needed if you want a map visual in Phase 7 |
| `region` | VARCHAR(50) | Yes | Standardized region — map GFMD's region labels (e.g. "Sub-Saharan Africa," "Latin America and the Caribbean") to this field consistently |

## 7. Table: `Opportunity_Countries` (junction)

| Field | Type | Required |
|---|---|---|
| `opportunity_id` | INT (FK → Opportunities) | Yes |
| `country_id` | INT (FK → Countries) | Yes |

**Handling "Global":** don't create a fake country row called "Global." Instead, leave this junction table empty for global opportunities and rely on `Opportunities.target_region` to carry that meaning. A map visual should treat "no country rows" as "applies globally," not as missing data — worth a one-line note in your dashboard's insights panel so it doesn't read as a data gap.

---

## 8. Table: `Pipeline`

| Field | Type | Required | Definition |
|---|---|---|---|
| `pipeline_id` | INT (PK) | Yes | Surrogate key |
| `user_id` | INT | Yes | Placeholder for a future auth layer — hardcode to a single demo user ID for the portfolio MVP |
| `opportunity_id` | INT (FK → Opportunities) | Yes | |
| `pipeline_status` | ENUM | Yes | `Saved`, `In Progress`, `Submitted`, `Won`, `Rejected` |
| `status_updated_date` | DATE | Yes | |
| `is_simulated` | BOOLEAN | Yes | **Flag every row here as TRUE for the MVP.** This is the honesty mechanism for the Win Rate KPI flagged earlier — it lets you build the feature and the chart without quietly presenting synthetic outcomes as real donor-reported results. |

---

## 9. Field-Naming & Type Conventions

- Snake_case for all field names, consistent across tables.
- Every table gets a surrogate integer PK (`*_id`), even where a natural key like `donor_name` looks unique — names get re-cleaned later and a natural key breaks referential integrity when that happens.
- Dates as `DATE` type, never stored as text — this is what makes `Days Until Deadline` and `Closing Soon` computable rather than something you're squinting at manually.
- Money split into `amount_min` / `amount_max` / `amount_currency` / `amount_raw_text` as above — resist the urge to collapse to one `amount` field.

---

## 10. What This Adds Up To

Five tables (`Donors`, `Opportunities`, `Themes`, `Countries`, `Pipeline`) plus two junctions (`Opportunity_Themes`, `Opportunity_Countries`) — a proper star-schema-adjacent structure rather than one flat spreadsheet. This is the version of "think like a Business Analyst" from Phase 5 made concrete: it holds real donor asymmetry (GFMD listings vs. MDIF's rolling financing vs. IMS's no-listings-at-all model) without forcing every source into the same shape.

---

## Suggested Next Step

Next in the roadmap: **high-fidelity wireframes** for the five dashboard pages, built against this exact schema so every KPI and filter on the wireframe maps to a real field rather than an aspirational one. I can also do a **sample dataset (30–50 rows)** pulled from GFMD's actual current listings first, if you'd rather validate the schema against real data before wireframing — that would catch any field gaps early. Which would you like next?
