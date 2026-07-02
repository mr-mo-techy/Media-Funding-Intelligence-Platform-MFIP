# MFIP — Loveable Prompt Pack
### Integration target: athconsulting.lovable.app (new `/mfip` route, existing design system)

## How to use this

Run these prompts **in order, one at a time**, in the same Loveable project as your existing site — not a new project. Wait for each to finish and render before starting the next (Phase 9 guidance: don't try to build all five pages in one shot). After each prompt, look at the actual render before moving on; if Loveable drifted from your existing header/footer/type, correct it before compounding the drift into the next page.

Every prompt below tells Loveable to **read its own existing codebase for design tokens rather than accepting new ones from me** — I can't see your rendered site or its Tailwind config from here, so guessing hex codes would risk fighting your real design system instead of matching it. Loveable, unlike me, has direct access to your project's actual files.

Attach `mfip_seed_data.json` (in the same output folder as this file) when you run **Prompt 1**. It contains the validated 40-opportunity / 21-donor / 13-theme dataset, already shaped to match the schema — including the `themes` array joined per opportunity, and the `has_public_listings` / raw amount / deadline-type fields the wireframes depend on.

---

## Prompt 0 — Setup & Navigation

```
Before making any changes, inspect this project's existing design system: color tokens (check tailwind.config and any CSS variables), typography (font families and scale), spacing units, button/card component styles, and header/footer/nav components. Summarize what you find before proceeding.

Then:
1. Create a new route at /mfip.
2. Add a new navigation item labeled "Media Funding Intelligence Platform" (or a shorter label if the existing nav is space-constrained — match the nav's existing label length convention) to the site's existing header/nav component, linking to /mfip.
3. Create a layout wrapper for the /mfip route that reuses the site's existing header and footer components exactly as they appear elsewhere on the site — do not create new versions of these.
4. Stop here and show me the empty /mfip page with nav updated, before building any content. I want to confirm the route and nav integration work before we add pages.

Do not invent new colors, fonts, or component styles. Every visual choice on /mfip should trace back to something already in this codebase.
```

**Check before continuing:** the nav link should appear in the same position/style as the site's other nav items, and clicking it should land on a page using the real header/footer, not placeholders.

---

## Prompt 1 — Executive Overview (Page 1 of 5)

```
We're building "MFIP" (Media Funding Intelligence Platform) as a subsection of /mfip. This is page 1 of 5: the Executive Overview / landing page for this section.

Import the attached mfip_seed_data.json as static seed data (donors, themes, opportunities arrays — opportunities already include a "themes" array of theme names, and a "has_public_listings" flag lives on each donor). Model this as local state/data for now, not a live database — we'll wire up persistence later.

Build this page using the existing site's design tokens (colors, type, spacing, card/button styles) — same rule as before, reuse what's already in the codebase.

Layout, top to bottom:
1. Page header: "Media Funding Intelligence Platform" with a one-line subhead: "Discover, analyze, and prioritize independent media funding opportunities."
2. A row of 5 KPI cards:
   - Active Opportunities: count of all opportunities in the dataset
   - Closing This Month: count where deadline_type = "Fixed" AND deadline_date falls in the current calendar month. Opportunities with deadline_type = "Ongoing" must NOT be counted here — show them as excluded, not as zero.
   - New This Week: count where date_added is within the last 7 days
   - Total Donors: distinct donor_id count
   - Regions Covered: distinct non-null target_region count. Label this "Regions Covered," not "Countries Covered" — this dataset only has region-level geography, not country-level, so don't imply more precision than the data has.
3. A horizontal bar chart: opportunity count by target_region, sorted descending, including a "Not specified" bar for null regions. Do not build a map — there's no country-level data to plot on one.
4. A donut or bar chart: opportunity count by theme, using the joined themes array (an opportunity can count toward multiple themes).
5. An "Upcoming Deadlines" table showing only Fixed-deadline opportunities, sorted soonest first, columns: title, donor name, deadline date. Ongoing opportunities should not appear in this table at all — they belong on the Explorer page, not here.
6. A short auto-generated text insights panel (2-3 sentences) summarizing the current dataset in plain language — e.g. how many opportunities are Global vs regional, which donor(s) have the most listings.

Every KPI and chart must be computed from the seed data, not hardcoded numbers.
```

---

## Prompt 2 — Opportunities Explorer (Page 2 of 5)

```
Page 2 of 5 for the /mfip section: the Opportunities Explorer. This is the main browse/search/filter page.

Layout: a left filter sidebar (roughly 220px) and a results table/list on the right.

Filter sidebar, top to bottom:
1. Region — checkbox list, one per distinct target_region value present in the data, each showing its count, defaulting to all checked.
2. Theme — checkbox list of the 13 controlled themes, each showing its count, defaulting to all checked.
3. Deadline type — a 3-way toggle: "Either" (default) / "Fixed only" / "Ongoing only". Do NOT build a date-range slider for this — the majority of opportunities have no fixed date, and a date range would silently hide them.
4. Amount — two checkboxes: "Has stated amount" and "Amount not specified", both checked by default. Do not build a numeric min/max slider — most records don't have a clean numeric amount to filter on (many are "N/A", per-round totals, or narrative text).

Results area:
1. A search box (searches opportunity title and donor name) and a sort dropdown (default: Deadline ascending, Fixed-deadline items first, then Ongoing items).
2. A results table with columns: Opportunity Title, Donor, Theme (as small tag chips, can show multiple), Deadline, Amount.
   - Deadline column: show the actual date for Fixed opportunities in a badge styled distinctly from status/success colors already in the design system; show "Ongoing" as a differently-colored badge for Ongoing opportunities.
   - Amount column: show the numeric range (e.g. "$1,000–$20,000") when amount_min/amount_max are present; otherwise show the amount_raw_text value (e.g. "€400,000 per round", "Funding covers hard reporting costs"). Never show a blank cell or a fabricated number — if amount_raw_text is also empty, show "Not specified" in muted/italic style.
   - Donor column: if the donor_name is "Not stated on source listing", show it as a flagged/muted badge rather than styling it like a normal donor name.
3. Clicking a row expands or navigates to show: full description, eligibility text (if present), application language (if present), and a link to the source_url labeled "View original listing."

Filters should combine with AND logic and update the results table live. Show a result count ("Showing X of 40 opportunities").
```

---

## Prompt 3 — Donor Intelligence (Page 3 of 5)

```
Page 3 of 5 for /mfip: Donor Intelligence.

Build a responsive grid of donor cards (3 per row on desktop), one per donor in the dataset. Each card shows:
- Donor name and donor_type as a small label (values include Grantmaker, Foundation, Government Agency, Academic Institution, Investment Fund, Multilateral, Implementing Organization, Unknown)
- hq_country if present
- A status badge: "Publishes open calls" (styled with a positive/active color) if has_public_listings is true, or "No public listings" (styled as neutral/informational, not as an error or warning state) if false
- Opportunities count for that donor (this will legitimately be 0 for donors like MDIF and IMS — render that as a normal, valid state, not an empty/broken-looking one)
- If opportunities count > 0: most common theme among their opportunities, and whether their typical deadline pattern is Fixed or Ongoing
- If notes field is present (e.g. explaining MDIF's rolling financing model or IMS's partnership-based funding), show it as small muted text at the bottom of the card

Add a search/filter bar above the grid: search by donor name, and a donor_type filter dropdown.

Clicking a card should filter the Explorer page's results to that donor, or expand to show all of that donor's opportunities inline — your choice, pick whichever fits the existing site's interaction patterns better.
```

---

## Prompt 4 — Pipeline Tracker (Page 4 of 5)

```
Page 4 of 5 for /mfip: Pipeline Tracker. This is a personal workspace page — the only one on /mfip with user-specific rather than shared data.

Important: since we don't have real user application/outcome data yet, seed this page with 3-5 example pipeline entries that are clearly and persistently marked as simulated — not real applications. Every pipeline card must display a visible "Simulated" badge, and this cannot be toggled off from this page (it should reflect an is_simulated flag on the underlying data).

Build:
1. A prominent banner at the top of the page, using the design system's informational/notice styling (not an error/warning style — this isn't a problem, it's a disclosure): "This pipeline is seeded with example data for demonstration. Win Rate and outcome tracking will reflect real numbers once real applications are logged."
2. A 5-column kanban board: Saved / In Progress / Submitted / Won / Rejected. Populate Saved, In Progress, and Submitted with the example entries; leave Won and Rejected empty with a clear empty-state message like "Nothing here yet" rather than a blank column.
3. A Win Rate KPI card below the board: formula is Won / Submitted. If there are zero Won and zero Rejected entries, display "—" (an em dash) rather than "0%" — 0% implies a measured failure rate, and "no data yet" is a different fact from "you've lost every application."
4. Cards should be draggable between columns if that fits the existing site's interaction patterns (check for existing drag-and-drop components before building a new one); if not, a status dropdown on each card is fine.
```

---

## Prompt 5 — Data Health & Coverage (Page 5 of 5)

```
Page 5 of 5 for /mfip: Data Health & Coverage. This page doesn't exist in typical funding dashboards — it exists here to be transparent about what this dataset can and can't reliably tell you, rather than letting gaps show up as confusing blanks on the other four pages.

Build:
1. Page header: "Data Health & Coverage" with a one-line explanation of its purpose: understanding what's complete versus estimated in this dataset.
2. Three side-by-side completeness panels, each with a simple two-segment horizontal bar and counts:
   - Deadline Completeness: Fixed vs Ongoing, computed from the actual seed data
   - Amount Completeness: Has numeric amount vs Raw text only/Not specified, computed from the actual seed data
   - Donor Attribution: Named donor vs "Not stated on source listing", computed from the actual seed data
3. A "Source Coverage" table listing each source (GFMD, MDIF, IMS), how many opportunities each contributed directly, whether they exist as a donor-only profile with no listings, and a one-line description of their funding model. Use the notes already present in the donor seed data for this.
4. All numbers on this page must be computed live from the seed dataset, not hardcoded — if the dataset changes later, this page should update automatically.

Style this page a notch more subdued than the others (it's a reference/appendix page, not a primary destination) but still using only the existing design system's tokens.
```

---

## After all 5 pages are built

- Click through the nav flow end to end: home → MFIP link → each of the 5 pages, and back. Confirm header/footer consistency didn't drift across prompts.
- Spot-check 3-4 rows in the Explorer against `mfip_seed_data.json` directly to confirm no filter is silently dropping Ongoing or amount-less rows — those are exactly the rows most likely to disappear if a filter was built with a numeric-only or date-only assumption.
- Once this reads clean, the next roadmap step is Phase 10 (portfolio assets) — executive summary, KPI dictionary writeup, case study, GitHub README, LinkedIn post — all of which we've already got the source material for from the earlier deliverables in this project.
