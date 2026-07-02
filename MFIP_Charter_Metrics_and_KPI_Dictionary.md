# Media Funding Intelligence Platform (MFIP)
## Success Metrics (Revised) & KPI Dictionary

---

## Part 1 — Revised Success Metrics

The original charter listed goals ("reduce funding search time," "improve visibility") without baselines or targets. Below is a defensible version — each metric states a current-state assumption, a target, and how it would be measured. Baselines are stated as assumptions since this is a portfolio project without live user data; flag them as such in your Data Methodology doc so reviewers see you know the difference between an assumed baseline and a measured one.

| Metric | Baseline (assumed) | Target | How Measured |
|---|---|---|---|
| Funding search time per week | ~3–4 hrs, spread across multiple donor sites | <1 hr/week using MFIP | Self-reported estimate in a mock user testing script, or time-to-first-relevant-result in a usability walkthrough |
| Visibility into donor activity | No centralized record of donor posting patterns | 100% of tracked donors have posting history visible on Donor page | Count of donors with ≥1 opportunity logged with a "Date Posted" field |
| Deadline awareness | Deadlines discovered ad hoc, often close to due date | 100% of open opportunities flagged 14+ days before deadline via "Closing Soon" logic | Automated field: `Deadline - Today() <= 14` |
| Opportunity-to-org matching | No filtering by theme/region/eligibility | User can filter to a relevant subset in ≤3 clicks | Wireframe/interaction walkthrough (click count from landing to filtered result) |

**Why this matters for the charter:** a metric without a baseline is a wish, not a KPI. Stating "assumed baseline" openly is more credible in an interview than presenting an invented number as if it were measured — it shows you understand the difference.

---

## Part 2 — KPI Dictionary

Each entry below follows: **Name → Definition → Formula → Data Source → Refresh Cadence → Notes/Caveats.**

### Executive KPIs

**Active Opportunities**
- Definition: Count of funding opportunities currently open for application.
- Formula: `COUNT(Status = "Open")`
- Source: Opportunities table
- Refresh: On dataset update
- Caveat: "Open" must be defined precisely — does it mean deadline hasn't passed, or donor has explicitly marked it open? Recommend deriving from deadline date rather than trusting a manually-entered status field, since manual status will go stale.

**Closing This Month**
- Definition: Open opportunities with a deadline falling within the current calendar month.
- Formula: `COUNT(Status = "Open" AND MONTH(Deadline) = MONTH(Today()) AND YEAR(Deadline) = YEAR(Today()))`
- Source: Opportunities table
- Refresh: Daily or on dataset update
- Caveat: Exclude rolling/no-deadline opportunities explicitly rather than letting them fall out silently — otherwise this number is quietly wrong for any donor with an open-ended call.

**New This Week**
- Definition: Opportunities added to the dataset in the last 7 days.
- Formula: `COUNT(Date Posted >= Today() - 7)`
- Source: Opportunities table
- Refresh: On dataset update
- Caveat: "Date Posted" (when the donor published it) vs. "Date Added" (when you logged it) are different fields — pick one and be consistent, or track both.

**Total Donors**
- Definition: Count of distinct donor organizations represented in the dataset.
- Formula: `COUNT(DISTINCT Donor)`
- Source: Donors table
- Refresh: On dataset update
- Caveat: Requires donor name standardization first (Phase 4 cleaning) — "MDIF" vs "Media Development Investment Fund" will double-count otherwise.

**Countries Covered**
- Definition: Count of distinct countries with at least one eligible opportunity.
- Formula: `COUNT(DISTINCT Country)`
- Source: Opportunities table
- Refresh: On dataset update
- Caveat: Multi-country/global opportunities need a defined convention (e.g., a "Global" region tag) so they don't get force-fit into one country.

### Donor KPIs

**Opportunities per Donor**
- Definition: Average number of funding opportunities offered per donor.
- Formula: `COUNT(Opportunities) / COUNT(DISTINCT Donor)`
- Source: Opportunities + Donors tables
- Refresh: On dataset update
- Caveat: Sensitive to a few high-volume donors; consider showing median alongside mean, or a distribution rather than a single average.

**Average Deadline (Days Open)**
- Definition: Average number of days between posting date and deadline, indicating typical application window length.
- Formula: `AVG(Deadline - Date Posted)`
- Source: Opportunities table
- Refresh: On dataset update
- Caveat: Only meaningful for opportunities with both dates populated — exclude nulls rather than treating them as zero.

**Most Common Theme**
- Definition: The funding theme (e.g., AI, Investigative Journalism, Press Freedom) appearing most frequently across all opportunities.
- Formula: `MODE(Theme)`
- Source: Opportunities table (joined to Themes)
- Refresh: On dataset update
- Caveat: Requires a controlled theme taxonomy up front (Phase 4/5) — free-text themes will fragment the count and this KPI will be meaningless without it.

### Pipeline KPIs

**Saved Opportunities**
- Definition: Count of opportunities a user has bookmarked/saved for review.
- Formula: `COUNT(Pipeline.Status = "Saved")`
- Source: Pipeline table (user-specific)
- Refresh: Real-time / on user action
- Caveat: Requires a Pipeline table with user-level state, which is a v1.5 feature if your MVP has no auth/session layer — flag as "designed for, not yet implemented" if you're not building login for the portfolio version.

**Submitted Applications**
- Definition: Count of opportunities a user has marked as "Applied."
- Formula: `COUNT(Pipeline.Status = "Submitted")`
- Source: Pipeline table (user-specific)
- Refresh: Real-time / on user action
- Caveat: Same dependency as above — no real submission data exists in a publicly-sourced dataset.

**Win Rate** *(recommend deferring or explicitly simulating — see note below)*
- Definition: Percentage of submitted applications resulting in awarded funding.
- Formula: `COUNT(Pipeline.Status = "Won") / COUNT(Pipeline.Status = "Submitted")`
- Source: Pipeline table (user-specific)
- Refresh: On status update
- Caveat: **This is the one KPI in the original list I'd flag as a risk for your MVP.** A manually-sourced public dataset has no real outcome data — you have no ground truth for "won" vs "lost." Two honest options: (1) cut it from the v1 dashboard and reintroduce it once you simulate a realistic pipeline dataset with clearly-labeled synthetic outcomes, documented as such in your methodology; or (2) keep it but state explicitly in the case study that pipeline/outcome data is illustrative/simulated, not real donor-reported results. Presenting it as real without that caveat is the kind of thing that unravels under one follow-up question in an interview.

---

## Suggested Next Step

If you want to keep moving through the roadmap in order, the next deliverable would be the **Data Dictionary & Database Schema** — formalizing field types, keys, and relationships across the Donors / Opportunities / Countries / Themes / Pipeline tables referenced above. Say the word and I'll build that out next.
