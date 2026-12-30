# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-30 12:29:01 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **7 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-0.9**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.60 | 3.30 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.00 | 0.00 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 2 |
| Election Administration Capture | elections_transfer | 1.60 (Watch) | ai | 0 | 2 |

## Evidence Samples

### Judicial Review Foreclosure
- Assessment: A court (Wisconsin Appeals Court) has issued a standing dismissal that forecloses judicial review on a threshold ground. This is a real occurrence matching the signal definition: a court closing the door on review via standing doctrine, leaving the legality of government action unaddressed. The event is confirmed and credible. Severity is 2 (not higher) because this appears to be a single, routine standing dismissal in a state property matter—not a systematic pattern, an abuse, or a structural collapse of review. Standing dismissals occur regularly and this single instance, while relevant to the signal, does not constitute high-severity constitutional failure.
- [Wisconsin Right Now] Appeals Court: Landowner Lacks Standing in State Farmland Zoning Case - Wisconsin Right Now (2026-12-29) - https://news.google.com/rss/articles/CBMikgFBVV95cUxPNU9UR240RGNLa3RkNUljRHFycTFoSVhPekVIYmxFRkFLV2Y2YnNXTFBkS3dPYm9zdFllTzBpUnkzUmhiazBkOEFnVVFoWDI0QXNHUnpvRGlmVEJJVXVuQ1lFb003cEp3YkNPeFRyVkJGLWhrNmYxQ1R6YUlfeHpubGVTUGxCbEl5bWtJcnhBbmNKUQ?oc=5

### Election Administration Capture
- [The Economic Times] Trump's Venezuela takeover: Who is pocketing the spoils of regime change? - The Economic Times (2026-12-29) - https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbkFmM2hSQzZ4d3I3RTRxbmFqajdoS1o0Z24wMDB0Tno4QjE2S21MczNpd2hWMVBiSE96c0ZRX0JTWHN3MUl5TE82SzlBN204ODk0enY1LTNJRDZwc1ZaTXh5Wm8yblRXU204ZU42b0JVRnpibGZQQ2FBQlAxMjEtbkZqUkMxbHMybTNneGI1Y2hqYU9QZ1FVMHVkdkN1V0tZRzZXVENuZXNrU1JNcTRmRWt4QS1DRXk0dHN1MDdMVkplS2tVQzJabC1nZWItS3FiMW9fRW9wdTZFeFJKSnAyRG5pYldtSDhKZHfSAe8BQVVfeXFMTm83X2xCeEM2QkgxcFFWLXhoWUpWTE0tNWJtbXhXZ25CNWt1MmZZZHJZWGFlTUFDR3oyMFktNnhIM1JOU1J5c0hkM0FGSTY5QmhPS2F0TFhpblZJbmFlV0dsV0N3NDZaMUZDeUcxakIweXNMVmRxeVE0VjlFMkRYaS1OcGRnU0FSUlJWQUZqY0k5SEM4UV9DUzBwRmVZaS0tX2NvLWpOSDUzVnZTbVBIRkZnQ2d3X21WTV9wQ3NTR09qRGNNOTNBTXJpTzBDaDhHVTQ5VUFjZkFxLVhTRmd5cEkycE5vdFRkMmltTmd5Z0E?oc=5
- [Blueprint Newspapers] Motor park takeover: Osun lawmakers urge Tinubu, NASS to call IGP Disu to order - Blueprint Newspapers (2026-12-29) - https://news.google.com/rss/articles/CBMioAFBVV95cUxOY29rY19nSmRkUno5eUpHNTdaWWdTTmxmZE1LV2lBUW5LWThKR04zWHNTOXFOTTRCN3FZOGpyOXZzcV9OOXowdnptZEc1dUdJTk5zMkZZbU1kYy1MbE9rUFNySFl1MXk4WEFDRE1md2FQNkFldlNwbzlYRE5PbnlMdXFiSGhGVU0zY19ubi1PazBTenA4enpXbUFzWjVfVGox?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 22
- Query feeds failed: 3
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
  - independent_agency_capture: HTTP Error 429: Too Many Requests
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
