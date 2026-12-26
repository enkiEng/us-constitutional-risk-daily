# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-26 12:26:31 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **12 / 100** (Baseline Institutional Noise)
- Previous day delta: **+8.0**
- Delta vs 7-day average: **+1.8**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 2.00 | 11.00 |
| Judicial Independence and Rule of Law | 15 | 0.06 | 0.23 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 0.05 | 0.12 |
| Civil Liberties and Information Environment | 10 | 0.43 | 1.08 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 3.00 (Orange) | ai | 1 | 1 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.30 (Watch) | ai | 0 | 1 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.25 (Green) | ai | 0 | 1 |
| Independent Agency Capture | civil_service_integrity | 0.20 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Election Administration Capture
- Assessment: Trump directing the Department of Justice to sue to block Senate election results based on partisan outcome represents a direct attempt to use federal executive power to overturn or invalidate election administration and results. This is a verifiable action (Trump directing DOJ) to subordinate election administration to partisan control by invoking federal litigation authority over state electoral outcomes. This constitutes serious, confirmed action to capture election administration through executive branch pressure on the DOJ to intervene in state elections on behalf of a political party.
- [ABC News - Breaking News, Latest News and Videos] Trump told DOJ to sue to block Alaska Senate results if Republican narrowly loses - ABC News - Breaking News, Latest News and Videos (2026-12-25) - https://news.google.com/rss/articles/CBMipAFBVV95cUxQekhpNnRhMmk3WnMteVlLeVRYT2ZMUGRnRkJmSlJxUU9TUm1GN1ZEYWp5SFRqS20tSWVtQWpUMF9VaWd3U1FFRUd1TDRBMk9UTXhpMkhHTlE4NnQzZDEyRjUxQ3lkYlVkZHAxTS05MjJkbDA2VXFNQVBhcGdmUVJ3LTRHTjBScTBucno5Y0NhazNCeWdiLWpJMUlTRjF2Uk5zRzE2SNIBqgFBVV95cUxQUEZqTzdWbGhCLTVzd1J1VlI1cUxOOWFyLXZIbDI0TnA1YXlWQXgyMTFtaXRMdE9jbTIzTXdkUmpXMzJkejdKeHlXc2lHYWVJd2t3WFVVTmNwS05BT2wzTjhkeW0tZ3FpU0Z5aUxmOFFCMWNydkk1S3hPT09xT2w1WWdjdG5ybXRhWl9FZV84TG5kOWM0YkZwNVVYWU9keUFfZWF1ZVIwRUs3UQ?oc=5

### Press Restrictions or Retaliation
- [OC Media] Azerbaijani journalist Afgan Sadigov sentenced to 8 years in prison after deportation from Georgia - OC Media (2026-12-25) - https://news.google.com/rss/articles/CBMivAFBVV95cUxOcEZzX1FHcEVBZGtZRjctOGFNYzhOYWd0Sl9tdVE0UTFxclpoVllwTUNmdGQtR1pkc3F2MmZ1U0Z0VHNwcjZTQlNjcFUwbE43VHRENkV5UTFIc0czTTJXYUpULXVlRlBVSTRrM2FjV0cwcW0yZWNlWHUtZkJTeUF6R0VxeXdoa0w5X3hRNGF2MC02WEhtYjB4WEZicE5pdWhXajVoeTNNMUlTdDhQMXFxVEdoWlRjUHVfdnVibA?oc=5

### Judicial Review Foreclosure
- [Newsday] Federal government defends Shinnecock Nation's land rights over Southampton's objections - Newsday (2026-12-26) - https://news.google.com/rss/articles/CBMiigFBVV95cUxNdzU0eDJNOGEyNkl0Wk50ak5SNXZBamxrYUtLa3htWGtWZGNYVGM2MXdiWlowWG9LQmxuaWprVHNNUjdpTXRDeGRfYVo1YTdiX19wS1ltVWZ6YjlQaVNuVkJLNTJ1NzBnNmZnRG5JQkhKYUhZQXBpazc0LXhuMHFDV3R1dXRlVEh4VVE?oc=5

### Independent Agency Capture
- No fresh evidence links in the current lookback window.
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
