# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-24 12:28:05 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **6 / 100** (Baseline Institutional Noise)
- Previous day delta: **0.0**
- Delta vs 7-day average: **-8.8**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.23 | 1.24 |
| Judicial Independence and Rule of Law | 15 | 0.24 | 0.89 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.20 | 0.65 |
| Civil Service and Agency Independence | 10 | 0.23 | 0.56 |
| Civil Liberties and Information Environment | 10 | 1.00 | 2.50 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 2 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.95 (Watch) | ai | 0 | 1 |
| Election Administration Capture | elections_transfer | 0.90 (Watch) | ai | 0 | 5 |
| Independent Agency Capture | civil_service_integrity | 0.90 (Watch) | ai | 0 | 2 |
| Legislative Bypass by Executive | executive_constraints | 0.60 (Green) | ai | 0 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 0.60 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-23) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5

### Judicial Review Foreclosure
- [Big News Network.com] One Toke Over the Line: MMJ Takes CMS's Deleted Marijuana Announcement to Federal Court - Big News Network.com (2026-12-22) - https://news.google.com/rss/articles/CBMiygFBVV95cUxOMlNaMzZoa3BZbm1uamlPQnJQVXBnbG04RnhROWllZWV1bWN6QUJhd0I0Q1I5YXNOb0Q4TU41SU9OYUtxTHo5d0VnVHR2QzVXaUlsSGNrbUExYVl0NnM5RU1Dd25POVhBTnhaX3RzTGlwYXNFYmpUaWJxTkFvX0xwVlBoN3VncDJkZUVfWnpGSjlheXZDQUsyR0hBR0ZLQ0psOHlFalRJa0I3aUNtNFpuX0FsaTExcmRlMEZ6NkhOZWd1V0lQRWxZN3NR?oc=5

### Election Administration Capture
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-23) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5
- [NEWS10 ABC] Ohio legislative seat flips to a Democrat after recounts of overlooked ballots - NEWS10 ABC (2026-12-22) - https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeUJMYzhsRFZTYlZkVlJVNkpoclA4cXFxMmd4UjQzcl9HUk90Y3VOUE9COUIwU2hmaHVvcFJGU3h2SXg3cW01eUF6bkVCYmNtY2hSd2JvT21PWlNwRWYzV05ISXJnN2FpUVpBUjEyMWsxR1ladG9rTG84am1PWE5rQS1USElFc19EQWZSWldQUlFRTHJWTUpFcUFPQWJabXRtRmJxOWVWeklrR2k3T09rOTc0V3NUNXYxeElB0gHAAUFVX3lxTFAwM0dtajBPVXFEWmpLOVpVWk9KaHN5REw4eTFwcjdUYm1XVjFJMENxeTVrazFPRkFXWGh3TG9JZlBmbW8waGhHZ2VjUkh0d2JKazNLZ1R5NkV6TTExQUZPbW5QR2pCWkRCaDRCZ1N0alBjeGo5Mld4cTN2OGdyRXhjS0RIRDlWRHYwMnJReXl0bUJmWkZWVEVkOHdKZzZENEdTZ3ZZUG1XVXAzUlFiSEJPbnJSbnkzaTEwM3VBSkRKcA?oc=5
- [NewsBreak: Local News & Alerts] Republican Finally Admits Defeat Seven Weeks After Election Day - NewsBreak: Local News & Alerts (2026-12-23) - https://news.google.com/rss/articles/CBMiwgFBVV95cUxPSmxULTJUQUZjNWZxVjRNVGg4VTJGTXBFMm5qUlV5aG1qWVVKREtoTUV5MFFMdWJUMUdSR1JyWXdYdnU3YVc0aDkyeWRnSWNIWmhjSzFUQ3BLLUFyN3VrWTJGRkt1VldOWWVxTlEtZzVRMk8wVHlBMWNQNWllYUh5WHdTQmV1Vm0zX3diTWlYUzBxTnE4TGdTbE5aVHRtX1hOWGFiZFI1Mnl4Nld5ZFdxaXI5VHNPWWdweE5VX0JmZURFdw?oc=5

### Independent Agency Capture
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-23) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5
- [Legal 500] Podcast - The Impact Of The Supreme Court's Decision In Trump V. Slaughter - Legal 500 (2026-12-22) - https://news.google.com/rss/articles/CBMi4AFBVV95cUxQRlBsVVVMQjZZSVFCSkpYaGM0cmtqNEtLUmpDRHpDU2E1TnluLUFpWnJIRmliZ0N4N05UVUNqajhzTGdBcGt2REtLMnlVVDk1SmNpM1pndUxZRFhDamhMQ3BPQm4ybXRZeDJDTV9mTHJjM1VFT2k4Z25yMFNleGdDMGVsVmRxaEJ4Yk9wcl9VZjFiVC1iSktwaklBQjdjaTYwcDJVenZXZDYwRVdPcS1aTjhid2dYeEo4dGZycTg3X0JFdWRXQVI2MDJCTlZpUUlJcWt6S1poczNJeDRBNzRlNQ?oc=5

### Legislative Bypass by Executive
- [UrduPoint] New US Congress Begins as Trump Faces Major Political, Economic and Foreign Policy Challenges - UrduPoint (2026-12-23) - https://news.google.com/rss/articles/CBMiuAFBVV95cUxOeEgwVUFmWUxnZUpvQ095NmJ1WDZocUVuank3QWlackVQZF9iQVNUeUpaV21EWmZIS3ZlMEFDZkRSMEZSU2ttMHQ2M2xPZXZOWlFUaG9Kbm1qVGluNmJFUUVPQTJhbnlIMWhuT3lSUVV1WEpQdDFUTTFUd1NUVDFPUkk3YlhqNUlrWTlXUkF1UjF4RjQwWFVnM3g0aFdrZ2NMaEhFbDlBdEs0STh5akJtRld0TEwyWDZz?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
- Primary-source lookups: 22 signals, 7 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 0
- Evidence extraction: AI event extraction
- Confidence: **Medium**
- Fetch errors:
  - election_certification_interference: HTTP Error 429: Too Many Requests
  - election_certification_interference: courtlistener: HTTP Error 401: Unauthorized
  - election_delay_or_cancellation: courtlistener: HTTP Error 401: Unauthorized
  - alternate_elector_scheme: courtlistener: HTTP Error 401: Unauthorized
  - politicized_prosecution_opposition: courtlistener: HTTP Error 401: Unauthorized
  - opposition_ballot_exclusion: courtlistener: HTTP Error 401: Unauthorized
  - court_order_noncompliance: courtlistener: HTTP Error 401: Unauthorized
  - judicial_review_foreclosure: courtlistener: HTTP Error 401: Unauthorized
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
