# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-29 12:28:10 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **9 / 100** (Baseline Institutional Noise)
- Previous day delta: **+1.0**
- Delta vs 7-day average: **+1.3**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.95 | 5.22 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.08 | 0.21 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 2 |
| Election Administration Capture | elections_transfer | 1.95 (Yellow) | ai | 0 | 2 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.25 (Green) | ai | 0 | 2 |

## Evidence Samples

### Judicial Review Foreclosure
- Assessment: A court (Wisconsin Appeals Court) has issued a standing dismissal that forecloses judicial review on a threshold ground. This is a real occurrence matching the signal definition: a court closing the door on review via standing doctrine, leaving the legality of government action unaddressed. The event is confirmed and credible. Severity is 2 (not higher) because this appears to be a single, routine standing dismissal in a state property matter—not a systematic pattern, an abuse, or a structural collapse of review. Standing dismissals occur regularly and this single instance, while relevant to the signal, does not constitute high-severity constitutional failure.
- [Wisconsin Right Now] Appeals Court: Landowner Lacks Standing in State Farmland Zoning Case - Wisconsin Right Now (2026-12-29) - https://news.google.com/rss/articles/CBMikgFBVV95cUxPNU9UR240RGNLa3RkNUljRHFycTFoSVhPekVIYmxFRkFLV2Y2YnNXTFBkS3dPYm9zdFllTzBpUnkzUmhiazBkOEFnVVFoWDI0QXNHUnpvRGlmVEJJVXVuQ1lFb003cEp3YkNPeFRyVkJGLWhrNmYxQ1R6YUlfeHpubGVTUGxCbEl5bWtJcnhBbmNKUQ?oc=5

### Election Administration Capture
- [The Economic Times] Trump's Venezuela takeover: Who is pocketing the spoils of regime change? - The Economic Times (2026-12-29) - https://news.google.com/rss/articles/CBMi7wFBVV95cUxObzdfbEJ4QzZCSDFwUVYteGhZSlZMTS01Ym1teFdnbkI1a3UyZllkcllYYWVNQUNHejIwWS02eEgzUk5TUnlzSGQzQUZJNjlCaE9LYXRMWGluVkluYWVXR2xXQ3c0NloxRkN5RzFqQjB5c0xWZHF5UTRWOUUyRFhpLU5wZGdTQVJSUlZBRmpjSTlIQzhRX0NTMHBGZVlpLS1fY28tak5INTNWdlNtUEhGRmdDZ3dfbVZNX3BDc1NHT2pEY005M0FNcmlPMENoOEdVNDlVQWNmQXEtWFNGZ3lwSTJwTm90VGQyaW1OZ3lnQdIB7wFBVV95cUxObzdfbEJ4QzZCSDFwUVYteGhZSlZMTS01Ym1teFdnbkI1a3UyZllkcllYYWVNQUNHejIwWS02eEgzUk5TUnlzSGQzQUZJNjlCaE9LYXRMWGluVkluYWVXR2xXQ3c0NloxRkN5RzFqQjB5c0xWZHF5UTRWOUUyRFhpLU5wZGdTQVJSUlZBRmpjSTlIQzhRX0NTMHBGZVlpLS1fY28tak5INTNWdlNtUEhGRmdDZ3dfbVZNX3BDc1NHT2pEY005M0FNcmlPMENoOEdVNDlVQWNmQXEtWFNGZ3lwSTJwTm90VGQyaW1OZ3lnQQ?oc=5
- [Hindusthan Samachar English] Joint Parliamentary Committee on One Nation, One Election Gets Six-Month Extension; Report Due on Last Day of Budget Session - Hindusthan Samachar English (2026-12-28) - https://news.google.com/rss/articles/CBMikwFBVV95cUxOVEFxajVKZmFacDFjTDUtS1d6NmFzd0J1MUNrUUtfLTRnS2lCZXRLUVZGdFc3Tm12QlU4dV9SQ1JseHB3bmtYRDd2V1hJakZELUJKaU1zRXZGRjhPUEdrSnY3ZnBIZ2xMdUhLTnFtQlRfUXdaamhKeWVFWVVtc0Z0SjJkd2xLUkNOaTR5WE9rUFljNEk?oc=5

### Press Restrictions or Retaliation
- [Civicus Monitor] India: Authorities arrest protesters and activists, impose travel restrictions and censorship - Civicus Monitor (2026-12-28) - https://news.google.com/rss/articles/CBMixwFBVV95cUxQOXZkd2FuSXR5Rmx4ZGNOeGRGTEZVNS1LRlI2ekZhTUlaaFZGZDZPX0hlZkFxVjgtUkRQSGljWW1vMVZmNnFxeEhqU2QyeWhvS1VXMHF2VTlKS1ZWcEpvU253MXhlaVNTOXozVjU4bURINy1SaTYzLWhzUVdiN21KV2pyQjBXYkgyVTJjdUpwdTAyeWtURnFodEhXVzJMcl9vYTNIbnROZjlpdURGZGItMlBfbEJaTmdjazk4ZC1YYlpoYnR3U1Qw?oc=5
- [Peradaban.id] Courts and Journalists Defend Free Speech Rights in 2026 - Peradaban.id (2026-12-28) - https://news.google.com/rss/articles/CBMidEFVX3lxTE1tWFZrUi01UlJMRGV3MGNxc1F4YTdaQUx3T2lDb0xkdktQakhEQUsxR1Z2dklsUUhBQzBITmd1VFV4UGFLUWlpUFJUbVdpWHJCRHczTWZlZHhXcG94QmFIQ2tPTjZ6czFrUEFrWmVySUVZbWwy?oc=5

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
  - public_funds_political_promotion: HTTP Error 429: Too Many Requests

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
