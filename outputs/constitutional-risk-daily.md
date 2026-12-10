# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-10 12:36:25 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **13 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-4.0**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.24 | 1.31 |
| Judicial Independence and Rule of Law | 15 | 0.39 | 1.45 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 1.33 | 4.33 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.63 | 1.58 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.12 | 0.25 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Legislative Bypass by Executive | executive_constraints | 2.00 (Yellow) | ai | 1 | 3 |
| Emergency Powers Expansion | executive_constraints | 2.00 (Yellow) | ai | 2 | 0 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Judge Intimidation Campaign | judiciary_rule_of_law | 1.30 (Watch) | ai | 0 | 6 |
| Public Funds for Political Promotion | civil_liberties_information | 0.95 (Watch) | ai | 0 | 3 |
| Election Administration Capture | elections_transfer | 0.95 (Watch) | ai | 0 | 2 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.95 (Watch) | ai | 0 | 2 |
| Targeted Jurisdiction Stripping | judiciary_rule_of_law | 0.25 (Green) | keyword | 0 | 0 |
| Legislative Oversight Obstruction | federalism_oversight | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Legislative Bypass by Executive
- Assessment: Rand Paul's statement alleges that the Trump Administration is conducting military operations (Iran war) without congressional authorization, asserting unconstitutional executive action in war powers. This represents a credible claim of executive action bypassing statutory/constitutional requirement for congressional war authorization. However, the item is a senator's public assertion rather than a court ruling or independent confirmation of ongoing hostile military operations. The signal is real and matches the bypass category, but severity is 2 (credible but contested allegation) rather than 3 (confirmed structural defiance), as confirmation would require independent verification of active operations and official administration acknowledgment or court finding of constitutional violation.
- [NewsBreak: Local News & Alerts] Rand Paul Says Trump Administration Is Conducting Iran War Without Required Congressional Authorization as He Defends Congress’s Constitutional War Powers — “The Administration Is Acting in an Unconstitutional Fashion” - NewsBreak: Local News & Alerts (2026-12-09) - https://news.google.com/rss/articles/CBMijgNBVV95cUxNNjZnODR0eVZVVWRkMGNEZ3dOLUxfWGtvYXRNbk5YTFhHMFF0LTBPRkxGRmFPNjVNR2FPZU14TWljRmRZT0x3ZEZPUjRFWWZTNl9WMjNSM3VoSWFWOHN3X1QybHU0dmZCRVlPekJzX3dPaFZzTTZFUmd6dUhQbzBGYjdxa0FfbEZNakMxVzQ2QjhONGZsZHY3S3hSZ3hPbEYtZnV4ZU8xc05STS1RdENjRUVoLUJhaUh2OTVwN21DQmtzaDk4aG04OTlfRjFJWFhJZVQ5ODNUcEM3dzk5TldfV19jM0U2b3c5VXNZNmx2YU85bWFyZTUtMkhkZGtXajB6Nk01d0p5UFlGMV9mc2txbTZqeUtkUzNsTGR3Y05EZjlvYWxHRDFkMmtiOTVmejh0ODMtOHo2T3gxREQyMUl6bHduWC1zMzdOY3E3VWpDWEJHVnNkWjZoODlZSVJ1QmhGVGtHSUJSbEJCM3hzeTN3eTRiZmp6R2Y3bmlYQkY5LWxHZnA3T0gxNVZwMDhoZw?oc=5

### Emergency Powers Expansion
- Assessment: This is an official Federal Register document recording a presidential continuation of an existing declared national emergency. The National Emergencies Act (50 U.S.C. § 1601 et seq.) permits the President to declare and continue national emergencies, which activates broad statutory powers that bypass ordinary legislative process. A continuation is itself a reaffirmation and exercise of emergency authority. However, continuations of previously declared emergencies are routine executive actions authorized by statute and do not represent an unauthorized expansion or structural breach. The severity is moderate (2) because emergency authority is being exercised within its legal framework, but this is a contained, recurring action rather than a novel or defiant bypass of legislative authority.
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to the Global Illicit Drug Trade (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24615/continuation-of-the-national-emergency-with-respect-to-the-global-illicit-drug-trade
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to Serious Human Rights Abuse and Corruption (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24614/continuation-of-the-national-emergency-with-respect-to-serious-human-rights-abuse-and-corruption

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Judge Intimidation Campaign
- [조선일보] Editorial: Lee Jae Myung Administration Dragged K-Judiciary to Latin American Level - 조선일보 (2026-12-09) - https://news.google.com/rss/articles/CBMihwFBVV95cUxPeGEwc0E3amoxRFBrU240MTAzWG5Bc1JTTzh3blF3OVBiYUY5ZzUyd3haZHV5VTVPY21UdlZiVUU3cXpwbW1GbnBoNzBmbExiYnFEVTZSS1JnY0JQS25BX05hUDJIWnU2X0c3djdCbWlqZ1NHWFF4SF9iNENwQjlCNjZkWElsTnM?oc=5
- [RTL Today] South Korea lawmakers impeach chief justice in historic first - RTL Today (2026-12-10) - https://news.google.com/rss/articles/CBMipwFBVV95cUxOSkdoMXU0ZmxsN1RuQUxXaGNJVjFrank1MU85MUhiakpEZV9yb25VVlVVSzI1T3Z3UU9venl2Q2g3VW1oeFNGMGhNelVFWFgyejY2SjItdGNsWTEwLU1yYjZQNnhyekxqdVBTUzJOOXZfVXR4dWZaa05TbnZyb0hGTnk1UFNBRGhCcmNYQ2pqSzZHdk5oWWNsUEh6d0lsQkFwcnhRY2dnMA?oc=5
- [NST Online] South Korea lawmakers impeach chief justice in historic first - NST Online (2026-12-10) - https://news.google.com/rss/articles/CBMiswFBVV95cUxPMHByWlJnZk1ianlmQnRWWm0tZ0RoU1lFY3BVaGhHc3pUcUVyMGpMUjFSbnhLV01COUJENXRuVGpPVlpUMlZPNWE1T0RoWkpfaGtidGlvVHNpNlMyS2ZiRUh2Q3VIbE1raV9MamRZVUpiRXhfdHRrZmRzbEpqX1ZaVlI3N09uRTJsRndvOHZMS3p6WWRfaHZIaGRmbk0tamlmOXNxQ0pFZ2d0Z1pwLVBFdVRyY9IBswFBVV95cUxPMHByWlJnZk1ianlmQnRWWm0tZ0RoU1lFY3BVaGhHc3pUcUVyMGpMUjFSbnhLV01COUJENXRuVGpPVlpUMlZPNWE1T0RoWkpfaGtidGlvVHNpNlMyS2ZiRUh2Q3VIbE1raV9MamRZVUpiRXhfdHRrZmRzbEpqX1ZaVlI3N09uRTJsRndvOHZMS3p6WWRfaHZIaGRmbk0tamlmOXNxQ0pFZ2d0Z1pwLVBFdVRyYw?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 11 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 4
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
