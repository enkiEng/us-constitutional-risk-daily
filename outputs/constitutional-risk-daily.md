# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-01 12:39:33 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **3 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-4.8**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.15 | 0.82 |
| Judicial Independence and Rule of Law | 15 | 0.00 | 0.00 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.20 | 0.65 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.63 | 1.58 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Public Funds for Political Promotion | civil_liberties_information | 0.95 (Watch) | ai | 0 | 3 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.95 (Watch) | ai | 0 | 1 |
| Legislative Bypass by Executive | executive_constraints | 0.60 (Green) | ai | 0 | 1 |
| Election Administration Capture | elections_transfer | 0.60 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Public Funds for Political Promotion
- [The Forward] Why the controversial NBC ad was not antisemitic - The Forward (2026-11-30) - https://news.google.com/rss/articles/CBMiekFVX3lxTE01VmdkbkhvLVMxQ2dzeVlvUTVoaFhPVTA0ci0wMmxibkNZUU1NLTBUdzhWTk9zb0hJSnBtSFJDbDdzb0FEekFuQzJRel9wTGNjS3dJcHJIb0l6ekdpamlsWFlSSld6LW0yTjZoSE9rLXBMdlgwZkItYkhR?oc=5
- [Why Evolution Is True] Another anti-Israel ad, this one broadcast by NBC - Why Evolution Is True (2026-11-30) - https://news.google.com/rss/articles/CBMilgFBVV95cUxPUkgwUXk3bnFIOXFXSnh1aGlVZFdCVVJ0VHJlMm8wYWJpV0NZQVM3NUktRjFMZ2RtdERKTXB4NG5ZWk5FZWFkRGltWkU2UFV1N19fbDhtQ256RnVxMXpVVThEVDNwUG1ZMXhyaU43OFFHVFNBSmxZR0ZuYm1NQTZQb0JTcDk4T1B5NGlFVHBZTHM3VzJSSXc?oc=5
- [Israel365 News] Poll: Just 30% of Americans Now Call Israel an Ally, Down 10 Points Since March - Israel365 News (2026-11-30) - https://news.google.com/rss/articles/CBMirwFBVV95cUxNNUhWazN0WVpfTWxGdGZiLWxMeDVtZjJlSzNqZGZXZzVWcHVVenZXQWUzTjdqcHQzRC10bkhleVlObzVWanNMNXMxRG44TzN1U2QzcGxtaTBzU0hSNHp3MHlEUnZqUDA1dFNnOGZGM1hCWG5QaHJ0Y2Rqc3RTWFdiTlZCTDFRTVhVN2JMMXlCd3pZTVIzM2l2M0xoc0h0RDFUVy1SR1lTNkhuSVk5UU1J?oc=5

### Press Restrictions or Retaliation
- [Columbia Journalism Review] ‘This Voice Will Not Be Silenced’ - Columbia Journalism Review (2026-11-30) - https://news.google.com/rss/articles/CBMisAFBVV95cUxOUkN5dFRESEdzQmlVRlVhWUVCVlpJUEtUMjRsdzJIUkUzbFJLV1ZFdVBLV21wRFAyeEVxcXhDVi14dDZ4Zm1peGZtaUw5QVRFNm1VZzliNTNPOEUyekFyZnBDSEtKQ3A2NlN0Mm16Y090b19VSDRsT3FNVzZiMFdkei1wMVJjQ25GQmZwNlZkaFhVLS1iQWlpNzRkM2dDb2NEaWIzNElUUVk4UkowdXpfaA?oc=5

### Legislative Bypass by Executive
- [SCOTUSblog] The major questions doctrine’s mistaken premise - SCOTUSblog (2026-11-30) - https://news.google.com/rss/articles/CBMiigFBVV95cUxNaG1kd04tWV9uckRqRGFFVWUwamFtVnAtMkhRMmZMZDU5NFAxUERqUXdVd2NNdmFkblVTdnFyVm4wbE9ZM3BBa2FlSWtRejN0OEZiSElLZWVSU0c4N096NWlybU9RSEd4bXVvdXJGTlctWE5GUVhOZTFmbWRJMXJsd1NCSEF5QzRBNEE?oc=5

### Election Administration Capture
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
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
  - jurisdiction_stripping_targeted: HTTP Error 429: Too Many Requests
  - judicial_review_foreclosure: HTTP Error 429: Too Many Requests
  - judicial_review_foreclosure: courtlistener: HTTP Error 401: Unauthorized
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
