# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-06 12:27:40 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **18 / 100** (Elevated Strain)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **+5.6**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.00 | 5.50 |
| Judicial Independence and Rule of Law | 15 | 0.65 | 2.44 |
| Opposition Rights and Political Pluralism | 14 | 0.43 | 1.52 |
| Executive Constraints and Emergency Powers | 13 | 1.00 | 3.25 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 1.33 | 3.33 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.82 | 1.65 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 2.00 (Yellow) | ai | 1 | 3 |
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 2 |
| Public Funds for Political Promotion | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 1 |
| Emergency Powers Expansion | executive_constraints | 2.00 (Yellow) | ai | 2 | 0 |
| Targeted Jurisdiction Stripping | judiciary_rule_of_law | 1.65 (Watch) | ai | 0 | 1 |
| Legislative Oversight Obstruction | federalism_oversight | 1.65 (Watch) | keyword | 0 | 0 |
| Politicized Prosecution of Opposition | opposition_pluralism | 1.30 (Watch) | keyword | 0 | 0 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.95 (Watch) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 0.95 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Election Administration Capture
- Assessment: A county recount process excluded results from 2,500 ballots, representing a material failure in neutral election administration. This is a documented procedural irregularity in a legislative race recount that suggests administrative dysfunction or potential capture. However, severity is limited to 2 because: (1) it appears to be a localized county-level issue rather than structural statewide capture; (2) the item provides limited detail on whether the exclusion was deliberate/partisan or procedural error; (3) a recount dispute, while serious, does not rise to level 3 (which requires confirmed high-severity partisan action or defiance of court orders) or level 4 (structural failure). The exclusion of ballots is a real occurrence that undermines neutral administration, but the available information does not establish systematic partisan control of election administration.
- [Colorado Hometown Weekly] Ohio county’s recount of legislative race marred by exclusion of results from 2,500 ballots drags on - Colorado Hometown Weekly (2026-12-04) - https://news.google.com/rss/articles/CBMijwFBVV95cUxPMlhZYzJzTEJJZ1pETUc3emlLOGwyQVo1akE3MDg1bzBGOGU3Wi0xbkdrU19yVDNPYXExclk4WVRiWUgwaVdnemxiMGpZOUVmREtqXzNzRnZGZzVYZ2gxWUZySjRQMVlfTC1uRF9nc3hHQ19tWWhNc3NvWVVGQWhEcHI0Q0x2dFBrcGQ2TldTaw?oc=5

### Press Restrictions or Retaliation
- Assessment: A Russian reporter was detained by U.S. immigration agents. This represents a real, confirmed action (detention of a journalist) that raises legal risk and potential costs for independent reporting. However, the severity is constrained at 2 because this appears to be an isolated enforcement action against a foreign national rather than a systematic campaign, official policy of press restriction, or structural dismantling of press protections. The action occurred and is relevant to the signal, but falls short of serious systematic retaliation (severity 3+).
- [NewsBreak: Local News & Alerts] Moscow threatens to retaliate against the United States after immigration agents detain a Russian reporter in an arrest Russia calls ‘outrageous’ - NewsBreak: Local News & Alerts (2026-12-04) - https://news.google.com/rss/articles/CBMirAJBVV95cUxQVDMwbllSa09keFdXUHhaWndsRm5KLWlRVlJZdkw2UmdaUHdjOVlNdXdGUTZxZl82ZS0yMl85MFFLVkc4T3dlVmZ5SXZLcWQtY3VXVnlseFpOWnYyVGM5RUlTZF9xaF9vMHZfSzBxaXd6Nm84Mmc4Tm53cFJoZjN0U0k4N0NITXpQZE14Skd5VFF5Ukk3ZThPNW94X3J1UXlEUXF1QmtaWG1lVWhvaDk5cTB0cHFKN0ptbnowWUx2a1NZWlJPM2tKYkxTY2pSRDhQTEtPWEhQbURRb05HVnhCeVh6eHhvQmdFNUdRbjkxU2gwVXlqZ3A2ZE93UGxsaml3UlpUSjIyZkd6NGp0X25hNDRtSVBkMWZXcWxMS2hqazc5dlBhN3l5alhpNUc?oc=5

### Public Funds for Political Promotion
- Assessment: News report confirming that an administration aired TV advertisements promoting the officeholder using taxpayer funds. This constitutes spending of appropriated public money on communications that promote the officeholder rather than serve a public-information purpose, which directly matches the signal definition. The report itself treats this as a real occurrence (not hypothetical, opinion, or allegation), though the severity is moderate because this appears to be a discrete action that has been detected and is now subject to public scrutiny and potential legal challenge. No court order has been defied, no structural constitutional breakdown has occurred, but the alleged violation of the 1950s appropriations prohibition on 'publicity or propaganda purposes' is material.
- [ABC News - Breaking News, Latest News and Videos] Administration's pro-Trump TV ad is taxpayer-funded - ABC News - Breaking News, Latest News and Videos (2026-12-04) - https://news.google.com/rss/articles/CBMiqAFBVV95cUxNNEc3UWRPWjdaWkt2Wk9vcklvTkd3LUU0eEFHNnBTNGE1M01jZ1ZsczFwN0o1VjVmMk9rU3kxOUx5M1N2V1MtLVRqNjFfUXJYV0FQeFJSV3pBSEJ1Y2NFV29FMzFGLUxmVGVRa2tVVnhwM3hRYVhzSnFRM2YzUklyR3BjQm4xOUltenU0V2lRSHB2SzJlVmpMLV9lMHdGT2dJU3FBZG5FVVnSAa4BQVVfeXFMT2lPdUJtQ0JKMEs1aVhMMUFfOXFWRmxwZlBsSk9LYjFHX3pMamdNOUV6c1BNZnQwdGtVUzRTMS1IVzJoWjl4c3Z1elZtdWotY2MwazN5UzhQNGk1TGtnSGJhMzI3WUNlY3BlemEzWGlNMkpGNnFjNXZiZU1vQVZ3SFRPYklhZjN1ek4wWUN3ZUt4YUxMcDJpTmhGMjhaVkg4Wm0tMm9CbERyWnVENjNB?oc=5

### Emergency Powers Expansion
- Assessment: This is an official Federal Register document recording a presidential continuation of an existing declared national emergency. The National Emergencies Act (50 U.S.C. § 1601 et seq.) permits the President to declare and continue national emergencies, which activates broad statutory powers that bypass ordinary legislative process. A continuation is itself a reaffirmation and exercise of emergency authority. However, continuations of previously declared emergencies are routine executive actions authorized by statute and do not represent an unauthorized expansion or structural breach. The severity is moderate (2) because emergency authority is being exercised within its legal framework, but this is a contained, recurring action rather than a novel or defiant bypass of legislative authority.
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to the Global Illicit Drug Trade (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24615/continuation-of-the-national-emergency-with-respect-to-the-global-illicit-drug-trade
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to Serious Human Rights Abuse and Corruption (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24614/continuation-of-the-national-emergency-with-respect-to-serious-human-rights-abuse-and-corruption

### Targeted Jurisdiction Stripping
- [immigration-analytics.com] Supreme Court: Travel Ban Proclamation Upheld Under Section 1182(f) - immigration-analytics.com (2026-12-06) - https://news.google.com/rss/articles/CBMikAFBVV95cUxOMk1iRkV1a1V3dllUeXlqLXJGelRld2pjaWhMRGVqbmxtOVh3VENQN09YWXZZVUxRNlNKTGl5RWxFT1NSMFRBekJBN191aWNzTXAwTVlfWHJUVVhiY1JuWEFFd2FEZko5Y0RWOVMyd2xZRzRsbGh3ZmQ1OUotUUZnbVRNUUZrTm1ycWZ6VlJpbno?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 8 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 2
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
