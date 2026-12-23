# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-23 12:28:19 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **6 / 100** (Baseline Institutional Noise)
- Previous day delta: **-5.0**
- Delta vs 7-day average: **-10.3**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.31 | 1.72 |
| Judicial Independence and Rule of Law | 15 | 0.33 | 1.22 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.32 | 1.03 |
| Civil Service and Agency Independence | 10 | 0.31 | 0.78 |
| Civil Liberties and Information Environment | 10 | 0.63 | 1.58 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 1.30 (Watch) | ai | 0 | 2 |
| Election Administration Capture | elections_transfer | 1.25 (Watch) | ai | 0 | 2 |
| Independent Agency Capture | civil_service_integrity | 1.25 (Watch) | ai | 0 | 1 |
| Legislative Bypass by Executive | executive_constraints | 0.95 (Watch) | ai | 0 | 2 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.95 (Watch) | keyword | 0 | 0 |
| Public Funds for Political Promotion | civil_liberties_information | 0.95 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Judicial Review Foreclosure
- [Forvis Mazars US] Arizona Lacks Standing to Challenge IRS Rebate Position - Forvis Mazars US (2026-12-21) - https://news.google.com/rss/articles/CBMiowFBVV95cUxQZFlZelNEN0RJRW12MFhqYlhwSEsyVzNrdzExQ1NMMWd3WDVpeWdtLUs5NEhpM3pFM05yejlETHVnTHZWeXhPUDBMTktmNThkNERPcGlvSlFxMUw1MERMaWVzRC1JZVdLSHdSNVdxYWFCeGVnTkc4M1RhdmxObWZjMEtXU3lMbi1uWURWOVR1OFc5U2xoV09pM29fNjRPWWN0Rkow?oc=5
- [Big News Network.com] One Toke Over the Line: MMJ Takes CMS's Deleted Marijuana Announcement to Federal Court - Big News Network.com (2026-12-22) - https://news.google.com/rss/articles/CBMiygFBVV95cUxOMlNaMzZoa3BZbm1uamlPQnJQVXBnbG04RnhROWllZWV1bWN6QUJhd0I0Q1I5YXNOb0Q4TU41SU9OYUtxTHo5d0VnVHR2QzVXaUlsSGNrbUExYVl0NnM5RU1Dd25POVhBTnhaX3RzTGlwYXNFYmpUaWJxTkFvX0xwVlBoN3VncDJkZUVfWnpGSjlheXZDQUsyR0hBR0ZLQ0psOHlFalRJa0I3aUNtNFpuX0FsaTExcmRlMEZ6NkhOZWd1V0lQRWxZN3NR?oc=5

### Election Administration Capture
- [NEWS10 ABC] Ohio legislative seat flips to a Democrat after recounts of overlooked ballots - NEWS10 ABC (2026-12-22) - https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeUJMYzhsRFZTYlZkVlJVNkpoclA4cXFxMmd4UjQzcl9HUk90Y3VOUE9COUIwU2hmaHVvcFJGU3h2SXg3cW01eUF6bkVCYmNtY2hSd2JvT21PWlNwRWYzV05ISXJnN2FpUVpBUjEyMWsxR1ladG9rTG84am1PWE5rQS1USElFc19EQWZSWldQUlFRTHJWTUpFcUFPQWJabXRtRmJxOWVWeklrR2k3T09rOTc0V3NUNXYxeElB0gHAAUFVX3lxTFAwM0dtajBPVXFEWmpLOVpVWk9KaHN5REw4eTFwcjdUYm1XVjFJMENxeTVrazFPRkFXWGh3TG9JZlBmbW8waGhHZ2VjUkh0d2JKazNLZ1R5NkV6TTExQUZPbW5QR2pCWkRCaDRCZ1N0alBjeGo5Mld4cTN2OGdyRXhjS0RIRDlWRHYwMnJReXl0bUJmWkZWVEVkOHdKZzZENEdTZ3ZZUG1XVXAzUlFiSEJPbnJSbnkzaTEwM3VBSkRKcA?oc=5
- [The Daily Scrum News] Ohio Legislative Race Is Settled After 2567 Uncounted Early Ballots Are Found and Counted - The Daily Scrum News (2026-12-23) - https://news.google.com/rss/articles/CBMiwgFBVV95cUxQb1BSc0FIdnVlNnNHQ0JFLXZpUk9OcnpMNk5WMGl0bjgyOXQzRE51UFBxcnRrMlRvektYUkN0S0VaaWJyWU04bVJTWmRlRDNjYzBzV2RtN0gzNnJoRmVTaWdnSnhiOUFCTmFvZ0FXTHBQLTh6aVZZb0NBZzFmNVBnMmFJV0FWcUFEQURHLWNWNUhicXdxa2JOd0ZBRXcxOVZnamZqdU8xSXNudXZuMmZ0dG1zb2RKajhlLWllbEVMOFlFUQ?oc=5

### Independent Agency Capture
- [Legal 500] Podcast - The Impact Of The Supreme Court's Decision In Trump V. Slaughter - Legal 500 (2026-12-22) - https://news.google.com/rss/articles/CBMi4AFBVV95cUxQRlBsVVVMQjZZSVFCSkpYaGM0cmtqNEtLUmpDRHpDU2E1TnluLUFpWnJIRmliZ0N4N05UVUNqajhzTGdBcGt2REtLMnlVVDk1SmNpM1pndUxZRFhDamhMQ3BPQm4ybXRZeDJDTV9mTHJjM1VFT2k4Z25yMFNleGdDMGVsVmRxaEJ4Yk9wcl9VZjFiVC1iSktwaklBQjdjaTYwcDJVenZXZDYwRVdPcS1aTjhid2dYeEo4dGZycTg3X0JFdWRXQVI2MDJCTlZpUUlJcWt6S1poczNJeDRBNzRlNQ?oc=5

### Legislative Bypass by Executive
- [Davis Vanguard] Federal Lawsuit over Houston’s ICE Policy Raises Constitutional Questions about Local Police Authority - Davis Vanguard (2026-12-22) - https://news.google.com/rss/articles/CBMidEFVX3lxTE4tWDJsOGU3clBMMFFmYTRobTNQNk0yRm1RaDk1R3lZZ3hEa0NmQ21LY1UyamJsTXZwUVBqYlJMLXgtbTFDeHZKczZYZFc0OFVTS2k2MFUtWVZ0S2RVTjUyTUxqNHNkZ2tKMmFRdl9tZktVcUo3?oc=5
- [UrduPoint] New US Congress Begins as Trump Faces Major Political, Economic and Foreign Policy Challenges - UrduPoint (2026-12-23) - https://news.google.com/rss/articles/CBMiuAFBVV95cUxOeEgwVUFmWUxnZUpvQ095NmJ1WDZocUVuank3QWlackVQZF9iQVNUeUpaV21EWmZIS3ZlMEFDZkRSMEZSU2ttMHQ2M2xPZXZOWlFUaG9Kbm1qVGluNmJFUUVPQTJhbnlIMWhuT3lSUVV1WEpQdDFUTTFUd1NUVDFPUkk3YlhqNUlrWTlXUkF1UjF4RjQwWFVnM3g0aFdrZ2NMaEhFbDlBdEs0STh5akJtRld0TEwyWDZz?oc=5

### Press Restrictions or Retaliation
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
- Primary-source lookups: 22 signals, 8 official documents (Federal Register, CourtListener)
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
