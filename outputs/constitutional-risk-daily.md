# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-31 12:28:23 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **4 / 100** (Baseline Institutional Noise)
- Previous day delta: **-3.0**
- Delta vs 7-day average: **-3.5**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.31 | 1.72 |
| Judicial Independence and Rule of Law | 15 | 0.65 | 2.44 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.00 | 0.00 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 1.65 (Watch) | keyword | 0 | 0 |
| Election Administration Capture | elections_transfer | 1.25 (Watch) | ai | 0 | 3 |

## Evidence Samples

### Judicial Review Foreclosure
- No fresh evidence links in the current lookback window.
### Election Administration Capture
- [ABC News - Breaking News, Latest News and Videos] Trump says chief of staff Susie Wiles out, Stephen Miller will replace her - ABC News - Breaking News, Latest News and Videos (2026-12-31) - https://news.google.com/rss/articles/CBMilwFBVV95cUxPSklWQnMzMXZUdEF1RTVXNTZaaktHSUtvU0lIaXhVUEpPQ0taSzhPUWk4YW96M1dOQXBRUDlrSXYxRENSNnlndzNYWWR5dTFJc3FBN09ubXF1c3c3b2Q3R1hOM3Q3X3NkV09fUC1JSXJkSDJ2a1JyNkp3OVRkRWNkUnUzRGFEcThkRGlUNTRUQklNVDI2ekZJ0gGcAUFVX3lxTE5VVVZkTUVnS2p1VTBkTTJCOW5ieUsweU5xNWNGcDR5cE05MVhJQ1NrSnVveDExbXllWllQOHdCRWJjM1lvNVZMTWd3TFo3ZTEzMmcxTWlVcWZyaEZCem1FTVNuVjBOMG0yUVlWSGpac25YU1l4Q0cyQTRIY2ItTWdFSG44elQwX09xS2JsOWdsVzRfLUZsMHNHV3Ryaw?oc=5
- [The Detroit News] How Trump seized Maduro and remade Venezuela into a vassal state - The Detroit News (2026-12-30) - https://news.google.com/rss/articles/CBMixgFBVV95cUxPTmFlVU53aDB1eWQyRGdoMjdrY0tVbzQwRHJCNUk4aXZkRU5FY2hhWkdxUmlSeUN5eFhYX0NJdTVsWkFKX3BlZFpNSWdKX2tadWhiNkZnUVZmQ09HcFN2V1ZTUHduXzNGVm84VzNmZVl6ZGVxRkJZbEMzWm5fNFpMNWx5MTRIenp6amNpa1RvRE55OU5fS0g4NEVsMDB4djRfbWVGb3Q1YWJlT3FRYTY0OWtJZlh4cTZtMVRsSUdVNHIxM29lcVE?oc=5
- [Blueprint Newspapers] Motor park takeover: Osun lawmakers urge Tinubu, NASS to call IGP Disu to order - Blueprint Newspapers (2026-12-29) - https://news.google.com/rss/articles/CBMioAFBVV95cUxOY29rY19nSmRkUno5eUpHNTdaWWdTTmxmZE1LV2lBUW5LWThKR04zWHNTOXFOTTRCN3FZOGpyOXZzcV9OOXowdnptZEc1dUdJTk5zMkZZbU1kYy1MbE9rUFNySFl1MXk4WEFDRE1md2FQNkFldlNwbzlYRE5PbnlMdXFiSGhGVU0zY19ubi1PazBTenA4enpXbUFzWjVfVGox?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
- Primary-source lookups: 22 signals, 7 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 0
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
  - press_restrictions: HTTP Error 429: Too Many Requests

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
