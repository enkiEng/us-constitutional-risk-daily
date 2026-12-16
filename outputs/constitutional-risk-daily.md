# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-16 12:27:13 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **12 / 100** (Baseline Institutional Noise)
- Previous day delta: **+1.0**
- Delta vs 7-day average: **+1.1**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.00 | 0.00 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.32 | 1.03 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 1.00 | 2.50 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Public Funds for Political Promotion | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 2 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 1 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Legislative Bypass by Executive | executive_constraints | 0.95 (Watch) | ai | 0 | 1 |
| Independent Agency Capture | civil_service_integrity | 0.60 (Green) | ai | 0 | 6 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.60 (Green) | ai | 0 | 1 |

## Evidence Samples

### Public Funds for Political Promotion
- Assessment: News report confirming that an administration aired TV advertisements promoting the officeholder using taxpayer funds. This constitutes spending of appropriated public money on communications that promote the officeholder rather than serve a public-information purpose, which directly matches the signal definition. The report itself treats this as a real occurrence (not hypothetical, opinion, or allegation), though the severity is moderate because this appears to be a discrete action that has been detected and is now subject to public scrutiny and potential legal challenge. No court order has been defied, no structural constitutional breakdown has occurred, but the alleged violation of the 1950s appropriations prohibition on 'publicity or propaganda purposes' is material.
- [ABC News - Breaking News, Latest News and Videos] Administration's pro-Trump TV ad is taxpayer-funded - ABC News - Breaking News, Latest News and Videos (2026-12-15) - https://news.google.com/rss/articles/CBMiqAFBVV95cUxNNEc3UWRPWjdaWkt2Wk9vcklvTkd3LUU0eEFHNnBTNGE1M01jZ1ZsczFwN0o1VjVmMk9rU3kxOUx5M1N2V1MtLVRqNjFfUXJYV0FQeFJSV3pBSEJ1Y2NFV29FMzFGLUxmVGVRa2tVVnhwM3hRYVhzSnFRM2YzUklyR3BjQm4xOUltenU0V2lRSHB2SzJlVmpMLV9lMHdGT2dJU3FBZG5FVVnSAa4BQVVfeXFMT2lPdUJtQ0JKMEs1aVhMMUFfOXFWRmxwZlBsSk9LYjFHX3pMamdNOUV6c1BNZnQwdGtVUzRTMS1IVzJoWjl4c3Z1elZtdWotY2MwazN5UzhQNGk1TGtnSGJhMzI3WUNlY3BlemEzWGlNMkpGNnFjNXZiZU1vQVZ3SFRPYklhZjN1ek4wWUN3ZUt4YUxMcDJpTmhGMjhaVkg4Wm0tMm9CbERyWnVENjNB?oc=5

### Judicial Review Foreclosure
- Assessment: The Ninth Circuit issued a ruling dismissing Arizona's challenge to an IRS action on standing grounds—a threshold jurisdictional barrier that forecloses judicial review without reaching the merits of whether the government action is lawful. This is a concrete instance of judicial review foreclosure via standing doctrine, preventing a plaintiff from testing the legality of government action. The decision is a real appellate ruling, not a proposal or hypothetical. However, this appears to be an isolated case-specific application of standing doctrine rather than a systemic campaign to block review or an unprecedented expansion of threshold barriers; such rulings occur routinely and reflect established jurisprudence. The signal is present but at a moderate and contained level typical of normal judicial gatekeeping.
- [Law360] 9th Circ. Says Ariz. Lacks Standing In Rebate Fight With IRS - Law360 (2026-12-14) - https://news.google.com/rss/articles/CBMiUEFVX3lxTFBwVDFHMktJeEdjYUt0emxQczdNWnhLWExmY1JJemREa29sV1N6UjZiRjcwaERZbFJjZGJHRmpIeTRYSWNtNkhXWUFmVDBaa2NG0gFWQVVfeXFMT29yaXA0VlROVkxtUEN3Q1lJZVNtUWhDQ3RaT1lrdnIyQ0oyRzh1NmFfcE5TU2s3T2UwYlE2UXpQLV9zUzZOV1dMSHpBLVZSNzBkMHBxdHc?oc=5

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Legislative Bypass by Executive
- [Democracy Forward] Federal Government Agrees to Settlement After Legal Challenge to Mass Federal Worker Layoffs and Agency Reorganizations - Democracy Forward (2026-12-14) - https://news.google.com/rss/articles/CBMi_gFBVV95cUxOcld6TkxCQlZWQUdTQ2ZaZGcwVHpKbjN5THlKeEF1bjh1TkdXQ180bDdndllRREN3YjJUbmp5MGNVWEtTVGNQeWdFVlZzSVRMd0h1QllpZDlwLXM4MFlDaWdrdjduUFBuZ0ZjRkE3N3NtN1JCQXRjeW83bVRQT1Y4WEpmeXQtckpjMm5SXy1VOEtZZFFHamRjVEltZXdZbnpHLUhFc2trUjhYZkVmSERsNUV0VU1HSUJVYl9tRF9CVUpoUUFvX1l3Uk1hUFl1X3J1eHYtc1BONVhjYW9KRTM5MGZlLWNRQnBwSXlENG51MUFvWEdkb3JrRjg3YmhSdw?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 10 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 2
- Evidence extraction: AI event extraction
- Confidence: **Medium**
- Fetch errors:
  - election_certification_interference: courtlistener: HTTP Error 401: Unauthorized
  - election_delay_or_cancellation: courtlistener: HTTP Error 401: Unauthorized
  - alternate_elector_scheme: courtlistener: HTTP Error 401: Unauthorized
  - politicized_prosecution_opposition: courtlistener: HTTP Error 401: Unauthorized
  - opposition_ballot_exclusion: courtlistener: HTTP Error 401: Unauthorized
  - court_order_noncompliance: courtlistener: HTTP Error 401: Unauthorized
  - judicial_review_foreclosure: courtlistener: HTTP Error 401: Unauthorized
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized
  - military_domestic_political_use: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
