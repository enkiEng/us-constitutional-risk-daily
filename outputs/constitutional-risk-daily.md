# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-08 12:29:31 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **16 / 100** (Elevated Strain)
- Previous day delta: **-3.0**
- Delta vs 7-day average: **-0.3**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.65 | 3.57 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.20 | 0.70 |
| Executive Constraints and Emergency Powers | 13 | 1.22 | 3.95 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 1.10 | 2.75 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.47 | 0.95 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judge Intimidation Campaign | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 3 |
| Emergency Powers Expansion | executive_constraints | 2.00 (Yellow) | ai | 2 | 0 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | ai | 0 | 2 |
| Election Administration Capture | elections_transfer | 1.65 (Watch) | ai | 0 | 1 |
| Legislative Bypass by Executive | executive_constraints | 1.65 (Watch) | keyword | 0 | 0 |
| Public Funds for Political Promotion | civil_liberties_information | 1.65 (Watch) | keyword | 0 | 0 |
| Targeted Jurisdiction Stripping | judiciary_rule_of_law | 0.95 (Watch) | ai | 0 | 1 |
| Legislative Oversight Obstruction | federalism_oversight | 0.95 (Watch) | keyword | 0 | 0 |
| Politicized Prosecution of Opposition | opposition_pluralism | 0.60 (Green) | keyword | 0 | 0 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.25 (Green) | ai | 0 | 1 |

## Evidence Samples

### Judge Intimidation Campaign
- Assessment: This reports an allegation by an attorney that Trump and Hegseth engaged in 'direct action to silence troops' by arresting and charging an active-duty officer for publicly calling for the president's impeachment. A military judge ordered the officer's release, suggesting the charge may have lacked merit. This is evidence of an actual action (arrest and charge) taken against someone for a ruling/statement critical of the administration, fitting the judge-intimidation signal (intimidation of judicial actors via government power). The underlying action—arrest for speech critical of the administration—is confirmed. However, the credibility of the 'direct action' motive attribution depends on the attorney's allegation; the fact pattern itself (arrest of service member for political speech, followed by judicial release order) is real and constitutes pressure on judicial independence through arrest. Severity 2 reflects a real but contained action with some evidentiary uncertainty about intent.
- [NewsBreak: Local News & Alerts] Attorney accuses Donald Trump and Pete Hegseth of ‘direct action to silence troops’ as military judge orders release of active-duty officer arrested and charged after publicly calling for the president’s impeachment - NewsBreak: Local News & Alerts (2026-12-06) - https://news.google.com/rss/articles/CBMiigNBVV95cUxObENkczBtRHBYbnRra1Vzbmd5MzR2ZVB1bGhPRC0zRHJXWklvSnNYdG1XcEdsU2ZQQmw3Uk0yX2tIS0tWMElkeWZlVVBUZGZBSS1CSzczWEM5bldVdFBwdkw2RkpoWFAtTzlBNWJhaUIwNEVhcEpPS0RPS014VVk1TE1KdklSc2oweHI5X21QazlNU2hGeFgtODkwc1lGdVFQRUNPeGxsVkp4MlhVaGdxUWVlY2ZCbjg0SC1INkIwdWsyRlAxdndObVVxcU9aeTJSazlxQldnQjlBQnV5ZjV2Yml2ZHEyZGJ3c0FFaUs2UWVEanRabFFkWkV2a3FaSEo5cWFCZ3hQQ0RaNE04UWdMLXVaUzZMZnBIWi1BanZUZlNFRjFwVzFFQjRldWo0UE8xbS15OFlTSWEtUlVQV195UkNNaTBaeDFRclZtTjllVWttdmM5d3B4ZmR3ODdPNEo5Z29UeWdxOE14blFWNnJSb3lobmtFalJ3enZsMElCUGk3TVZKNmtjcXJn?oc=5

### Emergency Powers Expansion
- Assessment: This is an official Federal Register document recording a presidential continuation of an existing declared national emergency. The National Emergencies Act (50 U.S.C. § 1601 et seq.) permits the President to declare and continue national emergencies, which activates broad statutory powers that bypass ordinary legislative process. A continuation is itself a reaffirmation and exercise of emergency authority. However, continuations of previously declared emergencies are routine executive actions authorized by statute and do not represent an unauthorized expansion or structural breach. The severity is moderate (2) because emergency authority is being exercised within its legal framework, but this is a contained, recurring action rather than a novel or defiant bypass of legislative authority.
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to the Global Illicit Drug Trade (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24615/continuation-of-the-national-emergency-with-respect-to-the-global-illicit-drug-trade
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to Serious Human Rights Abuse and Corruption (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24614/continuation-of-the-national-emergency-with-respect-to-serious-human-rights-abuse-and-corruption

### Press Restrictions or Retaliation
- [Alaska Native News] US Detains Russian State TV Correspondent in Virginia; Moscow Threatens Retaliation - Alaska Native News (2026-12-07) - https://news.google.com/rss/articles/CBMivAFBVV95cUxOSFU5NW9rYnVkYnpxcXcyMUEwbUdJYmJraEQzYlNTbU1QYTU4SkEtZWxWN2kyYkJlcTZ6TGNGNnpXOHZ6Yl9pbEY5NURHMzk1dk52ZTlHSlkwbWh2Z0FwaW90bjJMcHU1LWlJMFMwZDBzSFk5QmRZLVBSWWNPUnFhbE8yOUFLVEtwRFVia0NrbEd6MFdCQUV5ZEFvcVg5akJMRXh3N0lIekFUWThnQ0QwaDlzOS1LQWJ6OTVKeA?oc=5
- [Journalism Pakistan] Five questions about aid for slain journalists' families - Journalism Pakistan (2026-12-08) - https://news.google.com/rss/articles/CBMilAFBVV95cUxNeEV6N2dPeElsRGRkU3h6ZUhGTXFRZnZaT1l5Z25uR0tBVkZUbHZoSGJySWhoNjFGZU1oOGR1RjAxX1NWVHVOQm9BdUlnODlDRVpFbjZGZmQ2UFJQRndzVXBtLXBKX0ZxaGFIaEs2V3d1TXNTcVI5U25sVGYxRUoxN2FkMlYyYkVYMlBNdTd4ZUxXMmJV?oc=5

### Election Administration Capture
- [New Jersey Globe] State acknowledges limitations in tracking removal of noncitizen voters - New Jersey Globe (2026-12-07) - https://news.google.com/rss/articles/CBMirgFBVV95cUxQY0Z2OGU0MlFlWlRPdXpyWTgxdDdWempKOHN2Rko0Q3FTXzNLRUREZkdPWmlpbV94SmxIc2RIaV9VU2toU0lySGxCVEFIZThfWXFZbTZ3Tm9MMWJYOWhJNTVHWmVPbzNHMFVnVDNna2dxRkpJSE5qSVZJNnlQSl9yVnRiRVFidjJaRmdOOUk2VXpfcnppRjEtLURUcDdpa04zLW5DVHBwWVdBdktlWkE?oc=5

### Legislative Bypass by Executive
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
- Primary-source lookups: 22 signals, 9 official documents (Federal Register, CourtListener)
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
  - legislative_bypass_executive: HTTP Error 429: Too Many Requests
  - civil_service_purge_schedule_f: HTTP Error 429: Too Many Requests
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
