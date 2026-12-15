# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-15 12:35:42 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **11 / 100** (Baseline Institutional Noise)
- Previous day delta: **+3.0**
- Delta vs 7-day average: **-0.5**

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
| Executive Constraints and Emergency Powers | 13 | 0.52 | 1.68 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.32 | 0.79 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 1 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.30 (Watch) | ai | 0 | 3 |
| Independent Agency Capture | civil_service_integrity | 0.95 (Watch) | ai | 0 | 4 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.95 (Watch) | ai | 0 | 3 |
| Emergency Powers Expansion | executive_constraints | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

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
- [WKZO] Trump White House plots to run out clock on Democratic investigations, sources say - WKZO (2026-12-14) - https://news.google.com/rss/articles/CBMirwFBVV95cUxNN2NuNDNTT3Vfa3ZtdTZ3OHlKaWJ0b1ItZDZzTkhLdUxpQWZfVWFsSzU0bXJ0M2EtN1JMdWNDNlhZQ0hSQ2FfUG9tOUhiOXU0RE1pTEx0Z0RkRElvdEhqTV9LNXZKd3ZFUVNQdkR3ZGVyb2pyMkxDLVRFTE5HOXNZYTItanhqZ05HWGo3a0FaWUhBZ1hTVURfX2ozemh1UmN2b29NdVRXY0pHTGxuTjVR?oc=5
- [The Straits Times] Trump White House plans to stall Democratic probes until his term ends, sources say - The Straits Times (2026-12-14) - https://news.google.com/rss/articles/CBMi2gFBVV95cUxPX1F5bGJBUGJWeHdqcTBaZDJtSDlOU0l2SFZWV1Y4SG5TV192YmtNbU1TQkxaNmFCNEcxaEVxdXlYcmJocXQ0ZGZuUWpkNE1EaWM3eHhsQlFqc0FkQ08yUm9MNThKdlpnSG1BTUhnc2VHVzA2eVlCcWJ6eE9aYkdaekRYOFBNcFliMW5wbzQ1a1Q2SGxNZTJaenNiLUN3bWF0THlDRElfZlFCQ2JpM19FcTNMT2RXZnZBQXI2OUF1bnJZTk9ZLTNhTlVWUS1IMmxVd01IcHlLTmdHUQ?oc=5
- [FedSmith.com] Politics Or Constitutional Law? Federal Union Challenges FSIP Appointments - FedSmith.com (2026-12-14) - https://news.google.com/rss/articles/CBMie0FVX3lxTE96amZIZXVwaWJ5M2RLdWNreTBVSTRFVmg2aWFST1pRQW9GdzdPQ0dzMXFuNWdQNDNjYzdFcXlRcXFRUEhwdE5SdHVPMXhydS0xWGJHM1lrZE01SmxXV1ZqbS1Xbzk4ZW5LN3AxbjlBakNtME11WFkzVkJKZw?oc=5

### Independent Agency Capture
- [Government Executive] ‘Creativity’ needed to restore independent agencies post-Trump, experts argue - Government Executive (2026-12-14) - https://news.google.com/rss/articles/CBMimAFBVV95cUxPRG52MU5zLWtZQ2N1MnFmelp2SG94d3R5MHJOUG9OME5IRllQOWVhNlFjUkQ0NGZyM2VLNGJzYkR4VGdKOEdYWC16TG1TakQxdlo0RVZacW95bTRibEFZZnVPMmkwSzczSTl3d2ktUmYyd1dVRVdqanFfLUZSaWpFcmZMdkdLWTZmVlEyNF9PUDFNS1pxbTRUYQ?oc=5
- [Los Angeles Times] White House says there is no active criminal investigation of the Fed's Lisa Cook on day of hearing - Los Angeles Times (2026-12-14) - https://news.google.com/rss/articles/CBMi4gFBVV95cUxQVWxSaWRyMzN5c0ltVHhIZGI0NENKZU5ncWV4clc1ZHJqQTVxS2lTMVdFNEc3d3NwQl9fb216NEFCZHdKTEtyYWZsRlpmWF9lRjhJSnNPbDRsRHZwUlVDVFlKbHZLSkNuSU11WWwzTkJkemJvSHI2NHdLMHFjaHY3SEhISmo1TFlqY2xYOHFTSXlSY2FUM2VXaUYtVmNaVmJaMXNkZUFQSk1OVzRIbE93bnlZS3RoQWR5NmQtdWk1WlFOalg0Tmw5OTV4NHNyRDNnOEdxdzNDMC1peUJrdzMtN1B3?oc=5
- [WMTW] White House says there is no criminal investigation of the Fed's Cook before hearing - WMTW (2026-12-14) - https://news.google.com/rss/articles/CBMiekFVX3lxTFBvaHVYa3dCcnNwdWJxR2kzWFdIb2lMcko2OTAxMjVJdlI5X21hYzRsVnJENGNhaWpIZFA5aUlCMW5HNjMzRE53aENKVFpGamQzd2dIZlA4aGNqYUhyWFRYb0dnODF3bkhGSUtqSVdiR3hXSlFWQzdpRGln?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 24
- Query feeds failed: 1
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
  - inspector_general_retaliation: HTTP Error 429: Too Many Requests
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
