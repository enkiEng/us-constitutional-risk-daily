# Constitutional Risk Dashboard (0-100)

- Generated: 2026-11-29 12:27:21 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **6 / 100** (Baseline Institutional Noise)
- Previous day delta: **-3.0**
- Delta vs 7-day average: **-3.5**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.33 | 1.79 |
| Judicial Independence and Rule of Law | 15 | 0.00 | 0.00 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.43 | 1.41 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 1.10 | 2.75 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Public Funds for Political Promotion | civil_liberties_information | 1.65 (Watch) | ai | 0 | 5 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | keyword | 0 | 0 |
| Election Administration Capture | elections_transfer | 1.30 (Watch) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.30 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Public Funds for Political Promotion
- [Newsweek] NBC Responds to Backlash After Airing Anti-Israel Aid Ad - Newsweek (2026-11-27) - https://news.google.com/rss/articles/CBMilAFBVV95cUxPbXB0Q0ZyenpDQ1Z1ZnpxR3RWaTRISGVtTXl4RUFCa3ItdFJ6UkM5N2dFaDVhRHRZSlcxN2VwUzh6V2RJWk5iODctV0ZNUnd6eklDZ0hxMHhpSWdIXy1kenlRWmltU1ctVTlUYnJiRWEyeVY2aUZJSG0td25hOXFvYURRcFR5cGV1NXVULVVqOWRlX2FG?oc=5
- [Algemeiner.com] ‘Shame on NBC’: Network Sparks Outrage for Airing ‘Indefensible’ Ad Condemning US Military Aid to Israel - Algemeiner.com (2026-11-27) - https://news.google.com/rss/articles/CBMixwFBVV95cUxPUmk3cUhXd3kyYXl2RERVTnFhNFphQ2NLY3N5cExtbWxwaFRMSVYzVDhsOS1nY19Ja3kxTW9ZRlpXOENkdW1lLTJSRzdDSDZSQlFtd2VBYm12UW42Mlo3R1JMbllRbjczYWMwb0l0YzhtSUwwZ3BSMnpaeDFlRWpld2VGcXdFT1dLdXJ2NjJoWWdLMkZkemdQZEhpYVJYVmhVTWExWmt3YjA3aWNnVWxDbjdWbERocTJIaURYZ1JjUWtPVnpHcWk4?oc=5
- [AOL.com] NBC pulls ‘hateful’ anti-Israel advert that aired on Thanksgiving after outcry - AOL.com (2026-11-28) - https://news.google.com/rss/articles/CBMifkFVX3lxTE11U1M5QUJ0Z3NBOElvM1JONFQtYm9DU191aTZ2LU15Sk5kcmpNQ3BvQU5sZ1RaeEFyclVsd1pCLUpmVG12RDZGQ1MyeGZGSC1WWU9tS2dlOTAtdTh2c3E5T1VlQU5QTHJqY1NfV3BwY2JYdHRZb1FzSW1tcTlwUQ?oc=5

### Press Restrictions or Retaliation
- No fresh evidence links in the current lookback window.
### Election Administration Capture
- No fresh evidence links in the current lookback window.
### Legislative Bypass by Executive
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 6 official documents (Federal Register, CourtListener)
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
