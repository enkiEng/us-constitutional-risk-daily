# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-19 12:25:20 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **20 / 100** (Elevated Strain)
- Previous day delta: **-4.0**
- Delta vs 7-day average: **+5.1**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.65 | 9.07 |
| Judicial Independence and Rule of Law | 15 | 0.65 | 2.44 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.00 | 0.00 |
| Civil Service and Agency Independence | 10 | 1.65 | 4.12 |
| Civil Liberties and Information Environment | 10 | 1.33 | 3.33 |
| Security Sector Neutrality | 8 | 0.47 | 0.95 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 2.65 (Yellow) | ai | 3 | 7 |
| Independent Agency Capture | civil_service_integrity | 2.65 (Yellow) | keyword | 0 | 0 |
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 3 |
| Public Funds for Political Promotion | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 3 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 1.65 (Watch) | keyword | 0 | 0 |
| Civil Service Purge / Schedule F | civil_service_integrity | 0.95 (Watch) | keyword | 0 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 0.95 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Election Administration Capture
- Assessment: A state election official (LaRose) has issued an order removing a county elections board, apparently due to failure to count ballots properly. This is a verifiable action by a partisan-elected official that affects election administration. However, the action appears to be corrective (ballots left uncounted) rather than evidence of systematic capture to partisan control per se. It is a contained, credible action but not yet a structural takeover. Severity 2: real action by an official affecting election administration, but isolated and potentially justified by operational failure.
- [Mercer County Outlook] LaRose Orders Lucas County Elections Board Out After 2,567 Ballots Left Uncounted - Mercer County Outlook (2026-12-18) - https://news.google.com/rss/articles/CBMiwgFBVV95cUxPdm1kUGhWT0ZvNFR4XzlsQmNxemU1MC0wZFJnVGM1SkJqNG53ampfbW1LejBMcW9lRnlxZms5VHZ6UjhGOUR0UWM4Vjhhd0dfcUhuX2U2cWt4TmlaZXNJNVRPMHMwMFNRVDNxZzVDX01FdzBSUzgtbkVzZGdLR1pOTm80Y2taVWNTVlcxQWsyYlMtWFNBNUJISlYxLXQ1bVZhajhJcHY0bHE1ZlNIc2NiRjg4Q2FNUkdvYmk1WVY3VjRHdw?oc=5
- [WTVG] First Lucas County elections board member removed ahead of Friday resignation deadline - WTVG (2026-12-17) - https://news.google.com/rss/articles/CBMiuAFBVV95cUxNaE5WSWNoX2JybXJ4bWo5bWlObzZWWVpoWXRKMEZCUDhFSUlndGpuR3hMbDRMM2VXS1IxZ0tjc25PbmIxZ0ViMjQ5MHRvZlYwSHVxNjc0U1M5dWY3d1paWDRNTFM2STZEb1VuT3l0TkRyQjhjZzB5djl2R2JwMjNOTzk2dGpWYTRWdENERjZnMGh4cjh5MlFnNHhlbEN4Y05YeHgxNlktVm52RTVFazJhcnF2WFpuSWZO?oc=5
- [ABC News - Breaking News, Latest News and Videos] Trump director of election security sparked Georgia office raid, affidavit says - ABC News - Breaking News, Latest News and Videos (2026-12-18) - https://news.google.com/rss/articles/CBMiqgFBVV95cUxQWFNyVlNGblFCd3ZfSEo5RGl2Z1htZGh0eGhxRkJBeGFGU2JKUG5haW5VYlM5RDBXTEV0Y2R0WVdzQTh3MU5lcFgyXzJ4aXJjcm1xcjE2Vzh0T3NzWVl6ck96eDF2MW1lREd1TFZ5Rl9MT2JVcFdyelFwOUJhbGMwWWg3VGZzSi1OYlRrQXUzaVk1YUJWelJjXzJfVmV1dFExRm1hYzNteDFwZ9IBrwFBVV95cUxNU0ljTjFlZmY5cExkci1ETmZKU2d5bm5lZ2NFVTBNUjM2RmdGVHhlNi1EMDFQYzl2Y2FtbXpGY3JDSlZmejZYWGpfenBlaHdQSFJqNENPNWhCWFVJTk0wUW15V3FwTjlFLWpUR3BacEF6U2theFBDdHUwNDZac0NzN3JyR1pEcG9pWU5WTVh6MmxDVHpzT2JJQ0FLNlR3Q25nWjhYcHdKT05mSk5xaDEw?oc=5

### Independent Agency Capture
- No fresh evidence links in the current lookback window.
### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-18) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5

### Public Funds for Political Promotion
- Assessment: Article reports that Trump has spent millions on taxpayer-funded promotional ads and is defending the practice. This constitutes a real, documented occurrence of public funds being used for communications promoting an officeholder, which directly matches the signal definition. The defense offered ('For the country') does not negate that the action has occurred. Severity is 2 (repeated or credible stress signal, real but contained action) rather than higher because the report describes a single administration's campaign rather than a structural constitutional breakdown. The event is confirmed as occurring, not hypothetical or opinion.
- [ABC7 Los Angeles] Trump defends spending millions on taxpayer-funded promotional ads: 'For the country' - ABC7 Los Angeles (2026-12-18) - https://news.google.com/rss/articles/CBMixwhBVV95cUxPT3M5RlhjU3NPdVhsN1pjbUJwck5hYUd3M0hXYjdNRnllN2VnUEdVelYwc0swakExRUctZGZPMjVUSndQRGZoOXZaVFNLaEFBN0ZVSVZGNzc2ZWl6Y0hBVkFJeDV3a2JiZEhVb3llZ1RuaEQ5cDl2MDdmTHBYNDJUSmFGN3B5X2ZSY0RqVTZUM01EVWdFLVFoQ3pkTUFQTzByYzNuZ0pPNnd0S3VrS3JuV05jcFZLclJlUHF2c2FPYmgyM2FtSnBsaUU2UVB2TGNJcW9tdWpUWF9Zc3lRRHNIRVZoM3c3bW9uT21lbTRDMTZQQ1RvdVJ5M3VCVlNiTTlQUmdLYUYxRWFwWklTNjFTNmx3QkI4WEtEUi1JUTRxX2pobWgxd3lPRV9ldXdpakZBY3dNY256QWFRbnB4ckQyMTNWU3pLRS1xOVBlOEdJcnYyRVU0QUpsMW5vS1RWWWpER2VrODR4NkZfZjFWM1Y3bE04N0hGLVNYZ3Qtd2NnVDdIY0l3WHNpWktYb1ltZnZ5TVpTMWNubUxTeWdPWkFibEZyYXFGdUdtRjBIS2JSTGE1U0hHMEJrME5QeG41ekFpMFpqUjNxdFJBbmZlSFRSdVJWeVdFbFFleENUNmhTeWFEUWpUaW9lLTZkV3dleU43Z1U4YlN4SWwzSHBNR2paaEl3SWcwQVJULWdOYTZZQnBhXzJNTzViZmE0TjMyZEtMVHJkMWlMcEFWeWs4SWNTUFJ4RkthR0x2a1dHMG96OFNjbVJheElQVlpIaHJXeGJ3ZzU2Tl9hYlVYUmo1Tk5YSGdsY1l0QTU0RjJtOV8wQ1E5Y2w1TjFDX0dTUHpFZ2c2RWE1NXc4Z25PR09PWl9zeE83UXQ1YXBlelZsLW0wSG9Ic3JpYVBvcnBnazZBV1l2anRmSUcwblNDSW83VUtXaXRmSjFCVDZCdnFPRWtIS21FeDQxMFNtYVRwWERBZHRxdTU5RXlvdDdsTmgyVzRKckgtdkFTSHFiZzM0clFYaWVvbngyZVBwTFltZWswZnYtNlNBT1FwZEtvS0JNdFBtMVZIaGVCUDdSVTdZcjZTeFNEUnlnV1o1bG9hcnRoU2lnZVc4Wkd4UTNiaXItRGM5X3YzTFZKRFVydzl2UzNPS3U5YkZxQWtySTM4a0dTczh4czMxbExmemxzVkxVVDJSU2VyVXhpMGRuMFB0RjNHOFptdFI3MTk3T1I5UjMtZnFqSmdjMWZ5YmxWb0ZwVW0zQ0dGdkQ1TThwNVAya3FiZUtBcW9ETV84aWVqcGtibW45RWJkbURQR3ZQSjhGUjl6M3k4TmRhQUtZOU5OZnI3UzBrQndYNi1XSU9pTDZScWRkNzhfRFFlQ0F5REFwLVhwTUprdzFwT3dSelcycTRTX3pFLUZ0T3Rwam0xb1FMMFN3OXN1cmZtazA4NG9SRWZDQU9ZdW0xaDg?oc=5

### Judicial Review Foreclosure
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
