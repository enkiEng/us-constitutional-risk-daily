# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-21 12:28:24 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **16 / 100** (Elevated Strain)
- Previous day delta: **-3.0**
- Delta vs 7-day average: **-0.9**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.95 | 5.22 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.65 | 2.11 |
| Civil Service and Agency Independence | 10 | 0.95 | 2.38 |
| Civil Liberties and Information Environment | 10 | 1.10 | 2.75 |
| Security Sector Neutrality | 8 | 0.12 | 0.25 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 2 |
| Election Administration Capture | elections_transfer | 1.95 (Yellow) | ai | 0 | 2 |
| Independent Agency Capture | civil_service_integrity | 1.95 (Yellow) | ai | 0 | 1 |
| Legislative Bypass by Executive | executive_constraints | 1.65 (Watch) | ai | 0 | 4 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | ai | 0 | 3 |
| Public Funds for Political Promotion | civil_liberties_information | 1.65 (Watch) | ai | 0 | 1 |
| Civil Service Purge / Schedule F | civil_service_integrity | 0.25 (Green) | keyword | 0 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Judicial Review Foreclosure
- Assessment: The Trump administration has filed or advanced a legal argument that Jan. 6 defendants cannot sue for malicious prosecution because they were arrested with probable cause. This is a threshold-ground defense (qualified immunity / prosecutorial immunity) designed to foreclose judicial review of the legality of prosecutorial decisions without reaching the merits of whether prosecution was retaliatory or politically motivated. The argument operates to close the door on review of government action on legal/immunity grounds. This is a real occurrence (the administration has made this argument in actual litigation), not a hypothetical or opinion. However, it is an isolated defensive pleading in a subset of cases, not yet a systematic pattern or confirmed structural failure, and the courts have not yet ruled on it wholesale. Severity 2: a credible, confirmed stress signal (a real argument advanced by the executive) that uses threshold grounds to block review, but contained to a specific class of cases and not yet a wholesale foreclosure of review.
- [NewsBreak: Local News & Alerts] 'Immune': Trump admin says Jan. 6 defendants were arrested with 'probable cause' and therefore cannot sue Biden-era AG or US attorneys for 'malicious prosecution' - NewsBreak: Local News & Alerts (2026-12-19) - https://news.google.com/rss/articles/CBMitgJBVV95cUxNWGt3T0hERVFqR2NYUDNkQ2NJQzJHNzhYblFITUVscjNPaVZEOGFjWDc3c0Q5d2pyVzZZMVM4S0R5M25HbjdqOEpzbmduTWRpWnU2WThOZEtKc2NIVEg3NmV6czhnLUExR04yZnhvQldGRkxYNHpUMnpyMENoR3VaZXYwVjR0U3ozejBvaEZBMGhCb25OSkt0VS1WRFRRYTBGU002eVRhQ1pLUlRuVzlOLVh5T2dpMlRoWG1TVkN0RlIyUEl2TGZtVC1ZUVM2b3JleWYzV1g0QldDalNhaHFNYTQzYlFGMGRZb3ZfV2gzMXQxX18xMjc0eUp1RG5RbE1OU0c2RXdmMlN2S0ljNEdVcV9zMXlDdkItZm56VWNRcmc2TVRlZUo5VzIxYmllUEVBQ2p3dDZR?oc=5

### Election Administration Capture
- [Toledo Blade] To the editor: LaRose to Lucas County - An unacceptable failure to execute - Toledo Blade (2026-12-20) - https://news.google.com/rss/articles/CBMi4AFBVV95cUxPSnpwNzVjMHBMMWJoc1BkTmdiZlBwclQ5VGJRMUtMNVhRNFZvcmNSeE1mdjRkSXloYmVKTUhFOFowRzIzbm5UaHd2dXYxV0x6d1dWeWJDa3E4dXVlak5ZcXQtcVAzR0l3NjF6VWFyMVdYTXFib1NHTHlMcW5QdXN6eFN3MDg1ZEM0aUdTMFhxVkFMbmVLZGVRaVQxU0JEMHZfNTdKc1Z3S0FvSTRzWWRyX0E5Sms5d3B0YkVQZkJwdmRYUXFGbG1KNUMyM3lORUhuaWU5ZTU1VFZ6eWllTHhERA?oc=5
- [The Current] Election deniers scramble to keep hold over Georgia’s election board before Democrats take office - The Current (2026-12-19) - https://news.google.com/rss/articles/CBMizgFBVV95cUxOTkJhT3Z1bmMzdXFmanZxRUlFMjRXckxuRHFMY3N2STVTNURDSC1EZkF0S2FJSXBROHg4M2lxZ2NTdFhjRVg4al9hZEVFT1NHWTlBVTYxWHpDT0hqd2tCVEhJNmZ6U3M5NWFyX2RVT3oxUEhVakVOUXh3Z2FWNmZVdnZrRnQ2aHBPUTlJemFxQVE2dmpuNThmWk9LazF6MWRxZlJZLXZKX3RfRjJ0OGNEUjRIX1dZX2ZFeFl2bUVMd25RV0RlNnh6VnFYRWk0QQ?oc=5

### Independent Agency Capture
- [Legal Desire] Landmark Judgments of 2026: 5 US Supreme Court Rulings That Changed the Law - Legal Desire (2026-12-21) - https://news.google.com/rss/articles/CBMib0FVX3lxTFB0aUNPa3p3cVZlQnliOXktdXViWFJoOHJTVkVTR0hqdUV2N2JxU3RKSHg0cW9QXzZmc1NsZDlxLW92R1UyZWFVdHN4UjBKQ2dUNnd2LUpYRExvZmZsVDNZSkt3RXpMVHZaa3JfTkNjYw?oc=5

### Legislative Bypass by Executive
- [Howl.link] A little-noticed Trump order is a ticking time bomb for Congress - Howl.link (2026-12-20) - https://news.google.com/rss/articles/CBMiO0FVX3lxTE1BRVZrODVsaWd1b3JmQmY5YVViWVlTa2RqZGdxT1Q4SERBbDV0M1NZcldRUXpic1BPNnhB?oc=5
- [LEVEL Man] Who Is Going to Explain to Trump That a Re-Veto Isn't a Thing - LEVEL Man (2026-12-19) - https://news.google.com/rss/articles/CBMijwFBVV95cUxNdWdLREVBX0p2SHo1cEo1cTZ2WEhxMTVkLVZXNE1LNFFlYWp3clVkUHZaYklTcFZsZHMtUHUtZ1hRYXRHaFdxNl9lLXBBSFI1QW9WTTI0clNXb3NILWExLWdfRDVZeFpnTnQwT2x2STVzZTZaNWlzV1VEWlh0ajRZRFJ4cnBHencyTDdNMEtvQQ?oc=5
- [LEVEL Man] Why the NRA Has Nothing to Say About David Alston - LEVEL Man (2026-12-20) - https://news.google.com/rss/articles/CBMigAFBVV95cUxNT2hxMWh3N3N0Vy01WkRodjdiOW5kZS04VUhKckNmNmZnZVdTck41UlJiRmZBcG1qMHpOdEpySWctZTVlaUFZM3lUQlNQZkVwWEVmVVVMd2NXaHlTazlNekx1bzJqblBRR2kwOTVEZzJYWjJDRVhNalNvNHQ3WG5FMg?oc=5

### Press Restrictions or Retaliation
- [Reporters Committee for Freedom of the Press] Media coalition: Indiana’s police 'encroachment' law is unconstitutional - Reporters Committee for Freedom of the Press (2026-12-21) - https://news.google.com/rss/articles/CBMiZ0FVX3lxTFB0OTJtckp3aGRDMXh6SEJwdTkzWXduYXR1Z05fMk5Fd3RpVnM4MDlmUHNwendlMURkaGJqX3N3UWpVVHd3ZGtvaXBoc0dSSmROXzJhTzhKNENaaEpCdEFhS081RXk3VG8?oc=5
- [Fresh Angle] MRA Issues Report on Attacks on Female Journalists, Calls for Urgent Action - Fresh Angle (2026-12-21) - https://news.google.com/rss/articles/CBMiqgFBVV95cUxPMUczX1FmNTlyZWUtbXNidkhrWmhxZFdvR2RLUU5COVpBdUFlMGZXUERfWUVqQzJyWk42RFFMbDJzV05TMjZRc0Y2eWV6c1ppa3FPd1NxSFZOQy1FRGRPOGVrUWlCcWlyaTRfMnc1T1JjWnJ1V0VGNVZVSTRJX0tEdzA4Q1NHYmc5VlZGbDdjVFNiRkZRRGZRVm1md2hBOGEwU3dWcXRFZEd6UQ?oc=5
- [IANS LIVE] Bangladesh: One year on, still no convictions in mob arson at newspaper offices - IANS LIVE (2026-12-19) - https://news.google.com/rss/articles/CBMiswFBVV95cUxNNmlfNzdYVHVXRkZQSlRwMVR5Uy1tb1dRWW1JQmU5R1lOQ0hwaDFVM0N3bEJuWDRNT0JrWUxONVlMSTZXcDZHcE5aUnhMYUxMNVhGVHZiTVlaTHFFV19VYjVmU05MYm5jUVl1WjE1b25BQjk3WGNEVG5XLUVrUC0wemJBWExiTW9fRU5aX2FIR1J0OS1WQmJlNlJPMVJPcmxoZl9ZMWVpOFlUR0oxdVF5T2hxdw?oc=5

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
