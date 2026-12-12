# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-12 12:32:08 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **11 / 100** (Baseline Institutional Noise)
- Previous day delta: **0.0**
- Delta vs 7-day average: **-4.0**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.06 | 0.34 |
| Judicial Independence and Rule of Law | 15 | 0.15 | 0.56 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.87 | 2.82 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 1.00 | 2.50 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Independent Agency Capture | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 2 |
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 1 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.30 (Watch) | ai | 0 | 2 |
| Emergency Powers Expansion | executive_constraints | 1.30 (Watch) | keyword | 0 | 0 |
| Judge Intimidation Campaign | judiciary_rule_of_law | 0.60 (Green) | ai | 0 | 5 |
| Election Administration Capture | elections_transfer | 0.25 (Green) | ai | 0 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 0.25 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Independent Agency Capture
- Assessment: A Federal Reserve official (Cook) has alleged that the White House is orchestrating a hostile hearing framed as an 'ambush.' This represents a credible, real confrontation between the Executive Branch and an independent agency head over oversight and pressure. The allegation that a hearing is adversarial and coercive in nature—rather than the neutral fact-finding typical of congressional oversight—indicates attempted pressure on independent decision-making. However, without evidence of actual removal of legal safeguards, formal subordination of the Fed to White House direction, or successful interference with a specific regulatory decision, this registers as a repeated stress signal (confrontation, public challenge to independence) rather than a structural dismantling. The severity is 2: a real but contained action signaling institutional strain.
- [PBS] Federal Reserve's Cook says White House hearing is an 'ambush' she won't attend. Read the full letter - PBS (2026-12-11) - https://news.google.com/rss/articles/CBMiwAFBVV95cUxQRVphT3VoblpkYU1tQ0pRbWFGRDBWVlZXRllQQ0J5VlhyOFFWNFdjR0cyT2tRUGJHaHBJdHBRSzZzNGhzUm1HUWt3UE4xSlJVbS00VjJ6dkFoTXVXbDlGU2tYVDJxcXM5M2FNb0gxYXc2LVBjUFJsc0l6V2F4Qm5acjVZUHZoNmxQOFhkZFlvUS02RzZ6T0tpRENIUkphOUpNUkp1NVhpNTZTSlpJVEtJMjVrNXVSUUhfNWVIZkFvcWI?oc=5

### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-11) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Legislative Bypass by Executive
- [The New Indian Express] From Rajiv's Faizabad gamble to Rahul's Mathura move: Three decades later, Congress returns to UP's temple politics - The New Indian Express (2026-12-10) - https://news.google.com/rss/articles/CBMihwJBVV95cUxQd3FRNWRRbTU0YmNqdkZLVTBoTlBudzFlZTA5WnFLTkEteE9Ba3NxbUxzWTNhQm5kTkVsVU52V1pLY0JMYmlOZFVXOHdHcy1nRUpjTFYzQzJRajZBaFNPMXpic3Q4NWF4ZHJpcjRIaF9ITFd2OE5hYXgyY2xQb1didkFsOGM5VGFVR3NXbnZYZkZXQXhXanI2X0tIZUI1QkRhUnRncWxOUWdHTjhUdF9yRUpxUU5xU0ZMMzB4TXlfSTVxNmY3RWtPLWNFLWtTRjg4dXpmZFdsRkNFRzB1MTBrSUxRQldHZTVmWnRGS2dkZnZBVzdhSkNnMGtFRUx3ZWZlNkNqWUpmUdIBlAJBVV95cUxQc1M1NWt0azdaVjJZUl9IM2N2MWVMcC1QSklObzdWQkFrdWtFYjBSSFB3ZzNnZmpCU3R5anVJLVJwQ0JyX1hYdmtwS0lJd2xWdmFlckRZN3QtZ1Bobkw4MFNrMFJIa2VuZ3BuZkVraWJ1STkxWnFiejdXd3BPa2JQaW92ZnJwaHRDRmFoSDdSYUlTbTA5bTdlMWNfZ1ZlNmRHejZpWGVrMFV6WHJORFJsX0NfalUxc0RlNmhuRFpBT3FJSlhHeW9FVTJseVBYX2o0X0VCRXV5RGlDVC1UQ0pZLUpVaVEzVXdvYW92RUtOZ0FIalU0SXRSQmlmaWFsbVZmMmRfM19QdUh3cU1vQVpFT0wweFk?oc=5
- [NewsBreak: Local News & Alerts] Rep. Al Green Defends His Ninth Attempt to Impeach Trump After House Rejects It — Says President Took America to War “Without Congressional Authorization” - NewsBreak: Local News & Alerts (2026-12-10) - https://news.google.com/rss/articles/CBMitwJBVV95cUxNTWlSMFVZYjNVUWhSN2EtNUtFcWd3STFPeTYwNjNsa2txLUQ1T3QwNGNCU01LWmN4dHRHSFEtbFE4bDM1Si1QdkdTaTJCdUl2bEZuaWc0S09xVFVtMXhFRDZqcmJYMEF6VG9QbUw3dllhSFQzUTBJSDZJdEFsT0ZjWEdWbGJtTTdtUlZjeTFsVEtnN1RKc1lVQmlNM253S0xoYnRqNXRjbkRUVWFsVGtIUzAtZ01jYlRfYVJiRkJKbGdpRmRhVmRtcHI4YVVybC1FSzM0RXNCX2tIS00wa1JxanhGOEVsSHB3blhqdzJ4eTlLanExYkhldW1oZlUyZFgtVjBMWjhyRkg1UHYxSlpmMG5vZVNNYkdJaVV5NF8tLVNHTEE5WVkyOUxkUGZ5WTdBRTgyY1BBSQ?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 10 official documents (Federal Register, CourtListener)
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
