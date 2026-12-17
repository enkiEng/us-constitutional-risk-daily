# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-17 12:26:42 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **20 / 100** (Elevated Strain)
- Previous day delta: **+8.0**
- Delta vs 7-day average: **+8.0**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.00 | 5.50 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.20 | 0.65 |
| Civil Service and Agency Independence | 10 | 2.00 | 5.00 |
| Civil Liberties and Information Environment | 10 | 1.22 | 3.04 |
| Security Sector Neutrality | 8 | 0.82 | 1.65 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Independent Agency Capture | civil_service_integrity | 3.00 (Orange) | ai | 1 | 3 |
| Election Administration Capture | elections_transfer | 2.00 (Yellow) | ai | 3 | 10 |
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 3 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 2 |
| Civil Service Purge / Schedule F | civil_service_integrity | 1.65 (Watch) | keyword | 0 | 0 |
| Public Funds for Political Promotion | civil_liberties_information | 1.65 (Watch) | keyword | 0 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 1.65 (Watch) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 0.60 (Green) | ai | 0 | 1 |

## Evidence Samples

### Independent Agency Capture
- Assessment: The Supreme Court has issued a ruling that overturns removal protections for independent agency commissioners, specifically allowing removal of an FTC Commissioner. This represents a confirmed, high-severity structural action that weakens legal safeguards preserving independent regulatory decision-making. The removal of statutory protections against removal is itself the dismantling of an independence safeguard, not merely a proposal or warning of future loss. This materially changes what executive officials can now do without additional legal steps—they may now remove FTC commissioners previously protected from arbitrary removal. This is a serious, confirmed action meeting the severity-3 threshold: a court has verifiably altered the legal landscape governing agency independence.
- [Legal 500] Supreme Court Overturns Independent Agency Removal Protections And Allows Removal Of FTC Commissioner - Legal 500 (2026-12-16) - https://news.google.com/rss/articles/CBMiigJBVV95cUxNYTBtdjRhUzEzSkNpQkEwOER0S0JGTUduNVZJTkdJQmRtRDdMeE9hTG5xZFQ2Z1A0a0FtS2R2YVMyTGtRVi1fa3ljV19BNjFhaEw1WXczUC1lanVuemVOQ284ZXdhSlQzSzVNOFNxTUx5N0N0ejNLekJsZ3JvUkdhZ2haQ2tRcXdndndNY0tSaWpzNUJKRlRPWVRoM1VGWWJ4NGI3ZHBNUE84Um9vdlNXNzNZR2E0SDNlbUkzcENlbF9wZVkzNXl3YTZaX3R4V3BzWHdDcGszdmtPVFBqck1DVkhaWjQ1UGUteFEzdmNlNXo5U0I0Tk1ZQnowNVhlV3hEa0lfYVMtR1BVUQ?oc=5

### Election Administration Capture
- Assessment: An Ohio secretary of state demanded resignation of local election board officials following a failure to count votes in a legislative race. This represents a partisan state official using authority pressure against election administrators, though the severity is moderate (demand for resignation, not removal or defiance of court order). The missing votes were discovered, and administrative action was taken in response.
- [NEWS10 ABC] Ohio secretary of state demands local election board resign after missing votes in legislative race - NEWS10 ABC (2026-12-16) - https://news.google.com/rss/articles/CBMi1wFBVV95cUxQNkRqRlpnQmlWdVd0NDN2WlROTjBoMjZ2OVRFdkRYblcyajBvVnJiamx6eWpOYl83RVBHTkdQNXB6Tk5vZG1lUUdVdE4xVTQyU3BSWkdoaGRtZExKd3N3VHhDYmwxMGZ5RVZEUUV4REY0V2szYWpHWUM5X0ZyWHVnZXJnZUNNcjRRd1Z4bDc0alVNRjVBWG9lYVJmMnJvQlp3eV9pcDVSSjFjSnB4RGR5Q3lBdHdqVERnQkpiVTdFMUxhSF9FeGZBQVlRbE9DWHpUNWhYRUExSdIB3AFBVV95cUxPWGRHd2xTVjV5UFRDeDVickwwTGg1MWpSeXpwMlhRUThvd1pmdUFlcnhubTR3Ung2UWF4RGMyWGpTRUZCcDhBOXhzb1k2c1BtVzVsV1pUVzhmb1gzXy1ySFRzcnpvbTN2ek4wc2VzamJYRVhOazY2cG5mQ2FyWVlEeEUzdDVGQmdBU0k4U1JwV2Z4RHAxMDZmTGVBNERZSE1Ycl9sSlBwVDhjTTlCMU5haDZHMVBZeDZOYThFcmtIbWgtT3FIZFVvaWZveGVqUVBJWFN1R1dIYUVYbHpO?oc=5
- [Yahoo News UK] Ohio secretary of state demands resignations after 2,567 missing votes flipped seat - Yahoo News UK (2026-12-16) - https://news.google.com/rss/articles/CBMiigFBVV95cUxOYlgyTUdmUWxubXpQbktnUm1rSGwtQXhXUFk2RF9zUVI4c1dSaHd3X1Npd0tKRUdXU2lpc3NsaW1kS2x3bTRVam9GYzljc2x5c2d1d1pxeGN2V3lYV0Vpc2hZSllPQkpXLVI1VE5nX0xJVjBJOHE2UUNGc3FoTE91X2dNM1VfMDNvSGc?oc=5
- [NewsBreak: Local News & Alerts] Lucas County elections board told to resign amid revelation of 437 more missed ballots - NewsBreak: Local News & Alerts (2026-12-16) - https://news.google.com/rss/articles/CBMi4AFBVV95cUxPZFc3Q1M2NktFYktMbThPNkt4bXZTcjVDT2pxVS1vaVE3N1RESTBlM2lGdGF5OWxDa2xEXzRaNDV6emtoUGMxWjFfVERCUE43enVzSEMyel9Pbzd3MlZzS3ZqS3AtX0xmd1FSVHZrNzJLQWZ3YTBMYUNZUWtKSVpwajVEWHdIakFTSmtiWGE3bEdwVElpdGRGcHpuTDI1SWpLVGNsVmU0VktyT3ozR2EzYWZ0Z0ZnNzZkTGVJV0hFbG5ySGxMZmJRZUJSUmdITFVfY0paLUlXSjl2SGwwcFRMMg?oc=5

### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-16) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5

### Judicial Review Foreclosure
- Assessment: A state supreme court rejecting state constitutional challenges to redistricting on threshold grounds (likely justiciability or standing) is evidence of judicial review foreclosure. The court has closed the door on legal review of government redistricting action without addressing the underlying legality of the statutes. This is a real occurrence by an official court body that forecloses judicial review. However, without the full opinion text, severity is capped at 2 (credible but contained state-level action) rather than 3, as this appears to be a single decision in one state and does not yet demonstrate a structural pattern or defiance of prior orders.
- [The Tennessee Tribune] Tennessee Supreme Court Rejects State Constitutional Challenges to Redistricting Statutes - The Tennessee Tribune (2026-12-17) - https://news.google.com/rss/articles/CBMitAFBVV95cUxPSEVUMC0wb211ZTB5S2xZU05LWnRBb2ZCOHFWcHllMVNKcDd6RlJEMktmZHMtZE9KTkxJc1ZSWW8teW9iUGhVLUM1MmV6alFZUFE5NUJBdEZLbTVCVjFYUVo0N3ZXTThvM1o4ZnFpdnB2WEtzU295Y2E4SkZKQmROUWFGTG1PRmZLRTlFdXhQMllnUHlaVDVaUFJNTmpIaVNZYngwV1NWZVZuUHd1bnNDRlVYUmw?oc=5

### Civil Service Purge / Schedule F
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 24
- Query feeds failed: 1
- Primary-source lookups: 22 signals, 8 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 0
- Evidence extraction: AI event extraction
- Confidence: **Medium**
- Fetch errors:
  - election_certification_interference: courtlistener: HTTP Error 401: Unauthorized
  - election_delay_or_cancellation: courtlistener: The read operation timed out
  - alternate_elector_scheme: courtlistener: HTTP Error 401: Unauthorized
  - politicized_prosecution_opposition: courtlistener: HTTP Error 401: Unauthorized
  - opposition_ballot_exclusion: courtlistener: HTTP Error 401: Unauthorized
  - court_order_noncompliance: courtlistener: HTTP Error 401: Unauthorized
  - judicial_review_foreclosure: courtlistener: HTTP Error 401: Unauthorized
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized
  - military_domestic_political_use: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
