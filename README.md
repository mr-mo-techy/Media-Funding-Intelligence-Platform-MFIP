# Media-Funding-Intelligence-Platform-MFIP
A business intelligence platform that helps independent media organizations, journalists, and grant managers discover, filter, and prioritize funding opportunities — built as a structured BA-to-BI project, from problem definition through a validated data model to a working dashboard.  Live: athconsulting.lovable.app/mfip
Why this project

Independent media organizations spend hours a week manually checking donor websites for open grants, fellowships, and financing, with no centralized way to compare deadlines, themes, or donor activity. MFIP replaces that manual search with a single filterable dashboard.

This repo is deliberately built the way a real product/BA team would work: business problem → requirements → real data → validated data model → wireframes → dashboard, in that order, rather than opening a page builder on day one.

What's in this repo

FileWhat it isMFIP_Portfolio_Documentation.mdExecutive summary, business problem, data methodology, recommendations, technical architecture, user guideMFIP_Data_Dictionary_and_Schema.mdFull field-level schema: 5 tables + 2 junction tablesMFIP_Sample_Dataset.xlsx40 real funding opportunities, pulled live from GFMD (gfmd.info) on 2026-07-02, plus a Validation Notes sheet documenting exactly how the real data changed the schemamfip_seed_data.jsonThe same validated dataset, shaped for direct use as frontend seed dataMFIP_Wireframes.htmlHigh-fidelity wireframes for all 5 dashboard pages, annotated with the specific data-validation findings each layout decision responds toMFIP_Loveable_Prompt_Pack.mdThe exact, sequenced prompts used to build the live dashboardMFIP_Charter_Metrics_and_KPI_Dictionary.mdEvery KPI on the dashboard, with its formula, data source, and known caveats

Data model

5 core tables (Donors, Opportunities, Themes, Countries, Pipeline) plus 2 junction tables (Opportunity_Themes, Opportunity_Countries) for many-to-many relationships. Full definitions in the data dictionary above.

Note on scope: the Opportunity_Countries junction exists in the schema but isn't populated in this MVP — the real source data (GFMD) publishes at the region level, not country level, and forcing country-level tags onto region-level data would have meant inventing precision that isn't actually there. This is documented in the Validation Notes sheet, not hidden.

Data sources


GFMD — structured funding listings aggregator; primary source for this MVP's 40 opportunities
MDIF — media investment fund; included as a donor profile with no listed opportunities, since it offers rolling debt/equity financing rather than open calls
IMS — media development implementer; included as a donor profile with no listed opportunities, since it funds via partnership rather than public calls


Honest limitations (v1)


57% of the sample dataset has no fixed deadline (Ongoing/rolling applications) — the dashboard is built to represent this explicitly rather than force a fake date.
55% of the sample dataset has no clean numeric funding amount — raw text is shown instead of an invented number.
The Pipeline/application-tracking page currently ships with clearly-flagged simulated data; Win Rate has no real numerator/denominator yet.
Single data source (GFMD) for actual opportunity records; MDIF and IMS are represented as donor profiles only, pending future ingestion work.


Roadmap (v2+)


Scheduled data refreshes from GFMD and additional sources
Automated deadline alerts
AI-generated funding summaries
Predictive trend analysis
Country-level geographic tagging (manual research, opportunity-by-opportunity)


Stack & AI tooling

Built in Loveable, as a new route on an existing site, reusing the site's existing design system rather than introducing a second one, via a fixed sequence of prompts (MFIP_Loveable_Prompt_Pack.md), run one page at a time.

Claude (Anthropic) was used throughout the analytical phases of this project: reviewing the initial project roadmap, pulling and validating the 40 real GFMD records against the planned schema, surfacing the data-model gaps documented in the Validation Notes sheet, drafting the wireframes, and writing the sequenced Loveable prompt pack. All schema decisions, cuts, and interpretations were reviewed and made by the project owner — Claude was used to move faster through validation, documentation, and prompt-writing, not as a substitute for those calls.

Data cleaning and schema validation done in Python/pandas and Excel.


Built by Muhammad S. Dalhatu as a portfolio project demonstrating end-to-end BA/BI workflow: problem definition, real-data schema validation, wireframing, and implementation.
