# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-27 12:27:22 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **10 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **+0.5**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.65 | 9.07 |
| Judicial Independence and Rule of Law | 15 | 0.00 | 0.00 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.32 | 0.79 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 2.65 (Yellow) | ai | 0 | 1 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.95 (Watch) | ai | 0 | 1 |

## Evidence Samples

### Election Administration Capture
- [The News] Inside the 2027 Presidential Battle: Who Wins? - The News (2026-12-27) - https://news.google.com/rss/articles/CBMijwFBVV95cUxPdmpTamNpc1FNWnFnbnFGb2Fic1ZJODBGdEdkOUEzYkc4NldrRUh6QTdhUU53VEEwTjRFSFJ5bnJPZXloMEVTa1hWQ3RnMlJlX3BueHQxTVFUUHdPZ3BoMElQT2JJQmtBZVZVTnNoNGxsMnVaS1NlM3E4ZHppU1dOeDlaT3lzMDUySDIteXY5OA?oc=5

### Press Restrictions or Retaliation
- [Journalism Pakistan] Inside the closure of Al Jazeera's Pakistan bureau - Journalism Pakistan (2026-12-26) - https://news.google.com/rss/articles/CBMijwFBVV95cUxNMHRWZjhUbm8zNm5ienBrbWdKSVRZZFdhaW1LV3JmdW1BWWVHZk5lZDhLS1F1ajQ0dm52RzdYRVRfenpkam44QzhaZ196cjlXa0U2UVlNR1Vna0tkZXphUlhlUXBZS3ZkRndMZWg5NUZjQlI1TjAwYW5sWmVuVk5LeGhITFJ3RDJkUi02bW1fVQ?oc=5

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
