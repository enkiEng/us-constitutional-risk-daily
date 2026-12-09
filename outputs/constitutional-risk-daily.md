# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-09 12:35:21 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **15 / 100** (Elevated Strain)
- Previous day delta: **-1.0**
- Delta vs 7-day average: **-2.4**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.33 | 1.79 |
| Judicial Independence and Rule of Law | 15 | 0.65 | 2.44 |
| Opposition Rights and Political Pluralism | 14 | 0.08 | 0.29 |
| Executive Constraints and Emergency Powers | 13 | 1.10 | 3.57 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.87 | 2.17 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.30 | 0.60 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 1 |
| Emergency Powers Expansion | executive_constraints | 2.00 (Yellow) | ai | 2 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Judge Intimidation Campaign | judiciary_rule_of_law | 1.65 (Watch) | ai | 0 | 2 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.30 (Watch) | ai | 0 | 3 |
| Legislative Bypass by Executive | executive_constraints | 1.30 (Watch) | ai | 0 | 2 |
| Election Administration Capture | elections_transfer | 1.30 (Watch) | ai | 0 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 1.30 (Watch) | ai | 0 | 1 |
| Targeted Jurisdiction Stripping | judiciary_rule_of_law | 0.60 (Green) | ai | 0 | 1 |
| Legislative Oversight Obstruction | federalism_oversight | 0.60 (Green) | keyword | 0 | 0 |
| Politicized Prosecution of Opposition | opposition_pluralism | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Emergency Powers Expansion
- Assessment: This is an official Federal Register document recording a presidential continuation of an existing declared national emergency. The National Emergencies Act (50 U.S.C. § 1601 et seq.) permits the President to declare and continue national emergencies, which activates broad statutory powers that bypass ordinary legislative process. A continuation is itself a reaffirmation and exercise of emergency authority. However, continuations of previously declared emergencies are routine executive actions authorized by statute and do not represent an unauthorized expansion or structural breach. The severity is moderate (2) because emergency authority is being exercised within its legal framework, but this is a contained, recurring action rather than a novel or defiant bypass of legislative authority.
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to the Global Illicit Drug Trade (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24615/continuation-of-the-national-emergency-with-respect-to-the-global-illicit-drug-trade
- [federalregister.gov] **[official record]** Continuation of the National Emergency With Respect to Serious Human Rights Abuse and Corruption (2026-12-03) - https://www.federalregister.gov/documents/2026/12/03/2026-24614/continuation-of-the-national-emergency-with-respect-to-serious-human-rights-abuse-and-corruption

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Judge Intimidation Campaign
- [The Straits Times] South Korea’s ruling party moves to impeach chief justice - The Straits Times (2026-12-09) - https://news.google.com/rss/articles/CBMiogFBVV95cUxPRHZCMWN3bmpBcmdxNHNwZmRoQXJET2g2N0FpekxOV2h1VTdUcnpkRGR0eGVQR2pFZGJpanZiZjkwNXFuN09fX2tWUDkwNmU1dkVCTWVsdnJVSUpTVWppVnpxU2hCNHdmVHlUTXNNUTFJbVdBLVM5ZHRTaWh1ckh4RXBLYzZaNnVDcnhpcW1oY1J1Rlp3d1pfZ25CVVptZ0lMX0E?oc=5
- [Seoul Economic Daily] PPP, Reform Party Issue Joint Statement Against Chief Justice Impeachment - Seoul Economic Daily (2026-12-09) - https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNFUEJ2MVd4SjdVbnBfazJDcjllNFowR1B5dmFoZ0dYVEl2d3JscVhNNFlPZGVWRW9YY25YeWJTdzEtZXBBZjQ1NjZjclVDWThIM0JnRXl2blotbEg0RllrV0p6WjIySjZ2VzdLWllHTmtwMVVaSDE4TWstdVRQX1pUdWF1YWpJYWt2SHF1SnRyODVGdDJnSmhNbw?oc=5

### Press Restrictions or Retaliation
- [Amwaj.media] Alleged abduction of outspoken journalist sparks backlash in Iraqi Kurdistan - Amwaj.media (2026-12-09) - https://news.google.com/rss/articles/CBMiswFBVV95cUxPZTBNY3RIcjEtb0hNVnAxM2ZTRFBQSWczNFFfLUFtMXNtLVRLNXNaaUlBZk1tclplUFl5bnlIdjl3SmtzOGJ2X3poY1RVazBZVzFEMm80SVJmSHVGV2V1cXNBWFBWS2g0RlA4ZXd3dXMwUEYyUm9xQ1RCeWVLaDRibDJMUzEzdVJVM0lYamZRbnkwYnZMZDR0ZVdoYWZpS1liMlhvZDItSVFWcDhjR0tTU2JvUQ?oc=5
- [Alaska Native News] US Detains Russian State TV Correspondent in Virginia; Moscow Threatens Retaliation - Alaska Native News (2026-12-07) - https://news.google.com/rss/articles/CBMivAFBVV95cUxOSFU5NW9rYnVkYnpxcXcyMUEwbUdJYmJraEQzYlNTbU1QYTU4SkEtZWxWN2kyYkJlcTZ6TGNGNnpXOHZ6Yl9pbEY5NURHMzk1dk52ZTlHSlkwbWh2Z0FwaW90bjJMcHU1LWlJMFMwZDBzSFk5QmRZLVBSWWNPUnFhbE8yOUFLVEtwRFVia0NrbEd6MFdCQUV5ZEFvcVg5akJMRXh3N0lIekFUWThnQ0QwaDlzOS1LQWJ6OTVKeA?oc=5
- [Journalism Pakistan] Five questions about aid for slain journalists' families - Journalism Pakistan (2026-12-08) - https://news.google.com/rss/articles/CBMilAFBVV95cUxNeEV6N2dPeElsRGRkU3h6ZUhGTXFRZnZaT1l5Z25uR0tBVkZUbHZoSGJySWhoNjFGZU1oOGR1RjAxX1NWVHVOQm9BdUlnODlDRVpFbjZGZmQ2UFJQRndzVXBtLXBKX0ZxaGFIaEs2V3d1TXNTcVI5U25sVGYxRUoxN2FkMlYyYkVYMlBNdTd4ZUxXMmJV?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 11 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 4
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
