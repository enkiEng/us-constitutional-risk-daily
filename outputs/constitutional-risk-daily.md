# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-05 12:27:47 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **20 / 100** (Elevated Strain)
- Previous day delta: **0.0**
- Delta vs 7-day average: **+9.7**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.00 | 5.50 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.65 | 2.27 |
| Executive Constraints and Emergency Powers | 13 | 1.10 | 3.57 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 1.22 | 3.04 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 1.00 | 2.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 3 | 7 |
| Election Administration Capture | elections_transfer | 2.00 (Yellow) | ai | 1 | 3 |
| Targeted Jurisdiction Stripping | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 1 |
| Legislative Oversight Obstruction | federalism_oversight | 2.00 (Yellow) | ai | 1 | 1 |
| Emergency Powers Expansion | executive_constraints | 2.00 (Yellow) | ai | 2 | 0 |
| Politicized Prosecution of Opposition | opposition_pluralism | 1.65 (Watch) | ai | 0 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 1.65 (Watch) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.30 (Watch) | ai | 0 | 1 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 1.30 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-04) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5
- [International Business Times UK] 'Severe Retaliation': CNN, Politico Take Trump Admin Back to Court Over White House, Air Force One Media Ban - International Business Times UK (2026-12-03) - https://news.google.com/rss/articles/CBMiigFBVV95cUxOUnJKLXdoeFFNVnZPckNkTjdFbFlwSG4tQUJORHMwRkx2NHpmeEN0VllsTjVUN25fYWFJNXQyellJLVZrUVhEdjUwZHY0TkdDYTBuR252c055V1EyZ1hIanl4N3Q1dkN4QmR5ZWJBVUNOempTZlhrZXRiWWVIVVVsaW00MjZEOFc1S0E?oc=5
- [NewsBreak: Local News & Alerts] Moscow threatens to retaliate against the United States after immigration agents detain a Russian reporter in an arrest Russia calls ‘outrageous’ - NewsBreak: Local News & Alerts (2026-12-04) - https://news.google.com/rss/articles/CBMirAJBVV95cUxQVDMwbllSa09keFdXUHhaWndsRm5KLWlRVlJZdkw2UmdaUHdjOVlNdXdGUTZxZl82ZS0yMl85MFFLVkc4T3dlVmZ5SXZLcWQtY3VXVnlseFpOWnYyVGM5RUlTZF9xaF9vMHZfSzBxaXd6Nm84Mmc4Tm53cFJoZjN0U0k4N0NITXpQZE14Skd5VFF5Ukk3ZThPNW94X3J1UXlEUXF1QmtaWG1lVWhvaDk5cTB0cHFKN0ptbnowWUx2a1NZWlJPM2tKYkxTY2pSRDhQTEtPWEhQbURRb05HVnhCeVh6eHhvQmdFNUdRbjkxU2gwVXlqZ3A2ZE93UGxsaml3UlpUSjIyZkd6NGp0X25hNDRtSVBkMWZXcWxMS2hqazc5dlBhN3l5alhpNUc?oc=5

### Election Administration Capture
- Assessment: A county recount process excluded results from 2,500 ballots, representing a material failure in neutral election administration. This is a documented procedural irregularity in a legislative race recount that suggests administrative dysfunction or potential capture. However, severity is limited to 2 because: (1) it appears to be a localized county-level issue rather than structural statewide capture; (2) the item provides limited detail on whether the exclusion was deliberate/partisan or procedural error; (3) a recount dispute, while serious, does not rise to level 3 (which requires confirmed high-severity partisan action or defiance of court orders) or level 4 (structural failure). The exclusion of ballots is a real occurrence that undermines neutral administration, but the available information does not establish systematic partisan control of election administration.
- [Colorado Hometown Weekly] Ohio county’s recount of legislative race marred by exclusion of results from 2,500 ballots drags on - Colorado Hometown Weekly (2026-12-04) - https://news.google.com/rss/articles/CBMijwFBVV95cUxPMlhZYzJzTEJJZ1pETUc3emlLOGwyQVo1akE3MDg1bzBGOGU3Wi0xbkdrU19yVDNPYXExclk4WVRiWUgwaVdnemxiMGpZOUVmREtqXzNzRnZGZzVYZ2gxWUZySjRQMVlfTC1uRF9nc3hHQ19tWWhNc3NvWVVGQWhEcHI0Q0x2dFBrcGQ2TldTaw?oc=5

### Targeted Jurisdiction Stripping
- Assessment: A federal court (E.D. Pa.) has applied Section 1252(g) of the Immigration and Nationality Act to bar a specific category of plaintiffs (Special Immigrant Juvenile visa holders) from accessing federal court review of removal proceedings. This is a confirmed judicial action narrowing court jurisdiction over a constitutional dispute class—removal cases for a vulnerable population. While this reflects a statutory interpretation rather than a legislative or executive stripping action, it represents a material reduction in judicial review availability for a specific constitutional-adjacent dispute area. The action has verifiably occurred (the court ruling is issued and operative), and Section 1252(g) itself contains jurisdictional preclusions. Severity 2 reflects that this is a confirmed, real jurisdictional limitation affecting a specific group, but it stems from established statutory language interpreted by a single district court, not a novel structural dismantling or multi-branch campaign. The evidence is credible but limited in scope to one court's application of existing law.
- [immigration-analytics.com] E.D. Pa.: Section 1252(g) Bars SIJ Children’s Suit to Halt Removal - immigration-analytics.com (2026-12-03) - https://news.google.com/rss/articles/CBMimwFBVV95cUxOcjZVbTNDa0lISDlac2RzMGx4U25NaVBfaHhPMmsyZDZnZDU2ZWExOExHTGM3M1BWY285VWpBb3J6WVFDZVI5aFZqZHBLQ1JrNWYtUndjWGdMaTUzMndZUkxXa3p2VDQ1RUp1YUZobDFKSDlQQmxlaXRlWHJOZEptX3AxTk9YUEMwRGU3UGxWMG5TYzA2UEk4S1pyaw?oc=5

### Legislative Oversight Obstruction
- Assessment: The item describes Singham groups defying congressional subpoenas issued in connection with a GOP probe. Defiance of a legislative subpoena is a material obstruction of legislative fact-finding and executive accountability. This represents a real, credible stress signal where a specific entity has taken action to block legislative oversight through non-compliance with a lawful investigative demand. However, the severity is 2 rather than 3 because: (1) this appears to be an isolated instance of defiance by a particular group rather than a systematic, structural campaign; (2) the probe itself is described as 'stalling' but there is no indication of government-coordinated obstruction or official defiance of judicial orders compelling compliance; and (3) the item provides limited detail on whether legal remedies for enforcement have been exhausted or invoked. A severity of 3 would require evidence of systematic, coordinated obstruction involving government officials or a confirmed pattern of impunity. This is a real occurrence but a contained, credible single stress indicator.
- [Just The News] Singham groups defy subpoenas as GOP probe into alleged CCP ties stalls before power shift - Just The News (2026-12-03) - https://news.google.com/rss/articles/CBMivwFBVV95cUxOT1pkZFlMLW1YVHczOXB1ZkxsbzgyRnJ2cnltVFVTNXZlQ1haeWE4cFlERVlQUU9DNElxZzdua2dZc2xGRVJ1cGNXYnFlNGdUSklwTU5GdnpteE8wZUdncmVQQVFxa29iXzN3eUZWNS1KYV9aeUJZdnlCLURQbTFmYjFTbGc0emhydDE4ck14ekdXcldOdnhQLWFGdGZOT3c2TS1NOHM0ODVSeWd0Q200UHVvRF8wMW01WUMtYndiRQ?oc=5

### Emergency Powers Expansion
- Assessment: This is an official Federal Register document recording a presidential continuation of an existing declared national emergency. The National Emergencies Act (50 U.S.C. § 1601 et seq.) permits the President to declare and continue national emergencies, which activates broad statutory powers that bypass ordinary legislative process. A continuation is itself a reaffirmation and exercise of emergency authority. However, continuations of previously declared emergencies are routine executive actions authorized by statute and do not represent an unauthorized expansion or structural breach. The severity is moderate (2) because emergency authority is being exercised within its legal framework, but this is a contained, recurring action rather than a novel or defiant bypass of legislative authority.
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to the Global Illicit Drug Trade (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24615/continuation-of-the-national-emergency-with-respect-to-the-global-illicit-drug-trade
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to Serious Human Rights Abuse and Corruption (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24614/continuation-of-the-national-emergency-with-respect-to-serious-human-rights-abuse-and-corruption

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
