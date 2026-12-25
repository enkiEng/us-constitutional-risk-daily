# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-25 12:27:31 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **4 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-8.1**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.14 | 0.76 |
| Judicial Independence and Rule of Law | 15 | 0.15 | 0.56 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.08 | 0.27 |
| Civil Service and Agency Independence | 10 | 0.14 | 0.34 |
| Civil Liberties and Information Environment | 10 | 0.65 | 1.62 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | ai | 0 | 2 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.60 (Green) | keyword | 0 | 0 |
| Election Administration Capture | elections_transfer | 0.55 (Green) | keyword | 0 | 0 |
| Independent Agency Capture | civil_service_integrity | 0.55 (Green) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 0.25 (Green) | ai | 0 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Press Restrictions or Retaliation
- [OC Media] Azerbaijani journalist Afgan Sadigov sentenced to 8 years in prison after deportation from Georgia - OC Media (2026-12-25) - https://news.google.com/rss/articles/CBMivAFBVV95cUxOcEZzX1FHcEVBZGtZRjctOGFNYzhOYWd0Sl9tdVE0UTFxclpoVllwTUNmdGQtR1pkc3F2MmZ1U0Z0VHNwcjZTQlNjcFUwbE43VHRENkV5UTFIc0czTTJXYUpULXVlRlBVSTRrM2FjV0cwcW0yZWNlWHUtZkJTeUF6R0VxeXdoa0w5X3hRNGF2MC02WEhtYjB4WEZicE5pdWhXajVoeTNNMUlTdDhQMXFxVEdoWlRjUHVfdnVibA?oc=5
- [Scoop - New Zealand News] USA: Five Wins In 2026 That Defied The Press Freedom Decline - Scoop - New Zealand News (2026-12-23) - https://news.google.com/rss/articles/CBMirgFBVV95cUxNWGUyelFvZHFSb0ZOdERFR204QU4zc1JFREdRZFBnUjhlUTJaZjVqWFdYQ0VtRXhiNFZ5WUFKQjhQZnhiNDJCbDZLLUIyOTZac2h1b3VWWGlxenp6QUJBUXMzNWNPSVUyOS1vSTBBYWIxYkJjVUF3elJIWEhiTkx4Zllla1M2NEUzejRDNE1CZjUweFliVE9ibmZkaE9uMkZFYkNiSmpGNmlUYXhJVGc?oc=5

### Judicial Review Foreclosure
- No fresh evidence links in the current lookback window.
### Election Administration Capture
- No fresh evidence links in the current lookback window.
### Independent Agency Capture
- No fresh evidence links in the current lookback window.
### Legislative Bypass by Executive
- [Arise News] Appeal Court CTC: ADC Leadership Sacked But Atiku’s Candidacy Not Nullified - Arise News (2026-12-24) - https://news.google.com/rss/articles/CBMimwFBVV95cUxQcnRhdHE1UklHaXdpVE1MNDlIRGhoYVFHTGdHUm94cGlKcklQS1FtTXpvcHdpUG91anJTS3hkY09KT2g4QU5fWTVqN3R5MWs3NVl1bTM0ellBbGZBZkQtSXVabUNVejZ6eHNIcHgyWHBKR3VqTUtzSVhmd3NFWHNFUHMtUWw4VWxqM0pnSnczaGw5LXhCdWF4U2ExYw?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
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
  - military_domestic_political_use: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
