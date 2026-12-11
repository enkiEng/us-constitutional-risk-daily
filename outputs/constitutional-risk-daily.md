# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-11 12:34:49 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **11 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-5.3**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.15 | 0.82 |
| Judicial Independence and Rule of Law | 15 | 0.24 | 0.89 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 1.10 | 3.57 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.40 | 1.00 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Independent Agency Capture | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 1 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.65 (Watch) | ai | 0 | 3 |
| Emergency Powers Expansion | executive_constraints | 1.65 (Watch) | keyword | 0 | 0 |
| Judge Intimidation Campaign | judiciary_rule_of_law | 0.95 (Watch) | ai | 0 | 3 |
| Public Funds for Political Promotion | civil_liberties_information | 0.60 (Green) | ai | 0 | 2 |
| Election Administration Capture | elections_transfer | 0.60 (Green) | ai | 0 | 1 |
| Press Restrictions or Retaliation | civil_liberties_information | 0.60 (Green) | ai | 0 | 1 |

## Evidence Samples

### Independent Agency Capture
- Assessment: The item documents ongoing presidential pressure on the Federal Reserve regarding monetary policy decisions. This represents a credible but contained stress signal to independent agency decision-making. Presidential rhetoric and pressure directed at the Fed constitutes real conduct that weakens the legal/political safeguards insulating monetary policy from executive branch interference, though it does not yet constitute structural failure or defiance of legal constraints. The Fed retains formal independence and no legal safeguard has been formally stripped; however, sustained public pressure on rate-setting by a sitting president is a repeated stress on the norm of central bank independence.
- [Bloomberg] How Trump Continues to Pressure the Fed on Interest Rates - Bloomberg (2026-12-09) - https://news.google.com/rss/articles/CBMirgFBVV95cUxOZDlaN0FaR3BmMHhuYlF1MjZqTE1TZUs1amtVMlpFLUl2Y1lUNW5ScFhVbERNZUVIenQ3ZC1JMU1KaU9NMlRYWjduN2tDSW5GcDNRR1hZRzI5bndvZU9IdUJkTHhFRWhOLWpselRmdzVWdEZDZmdWcEFJdEVTdnNKVHZIV19sbExNX1dxWF9UNXVTd2VEM3JrNzM3QjhJemFwWFpTMUR4SEdISW1odHc?oc=5

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Legislative Bypass by Executive
- [Britannica] Donald Trump | Birthday, Age, Education, Biography, Impeachments, & Military Parade - Britannica (2026-12-11) - https://news.google.com/rss/articles/CBMiXkFVX3lxTE4zTlNFQlJBYmZmZE9MbUdKWElnLXE0c2pWcVFIenNYSjQwbURvQm5kUmRFQVM1NVlCT24zZktQZHliMEV4ZnZ1QzM0VEpZWS1pWWxON0ZUa3N0RUpmemc?oc=5
- [Britannica] Donald Trump - Businessman, Politics, 2016 Election - Britannica (2026-12-11) - https://news.google.com/rss/articles/CBMihgFBVV95cUxPSE5HM2tNTUpTMzJMbzBERFRheWZpS2x2QkgteE9ZLURoaDAxS0M5YTJJbWt2YzZ5V19MbVR3bkdXU1ZJSWhJZGgxdVRGSU9vTTlSUXZMUFRBWm5kTnU3SDdiTzRZSm9JbEZlMGk4MXl1VDd2ZE5KU1NxVUZuUTNHaXd5WGMyQQ?oc=5
- [The New Indian Express] From Rajiv's Faizabad gamble to Rahul's Mathura move: Three decades later, Congress returns to UP's temple politics - The New Indian Express (2026-12-10) - https://news.google.com/rss/articles/CBMihwJBVV95cUxQd3FRNWRRbTU0YmNqdkZLVTBoTlBudzFlZTA5WnFLTkEteE9Ba3NxbUxzWTNhQm5kTkVsVU52V1pLY0JMYmlOZFVXOHdHcy1nRUpjTFYzQzJRajZBaFNPMXpic3Q4NWF4ZHJpcjRIaF9ITFd2OE5hYXgyY2xQb1didkFsOGM5VGFVR3NXbnZYZkZXQXhXanI2X0tIZUI1QkRhUnRncWxOUWdHTjhUdF9yRUpxUU5xU0ZMMzB4TXlfSTVxNmY3RWtPLWNFLWtTRjg4dXpmZFdsRkNFRzB1MTBrSUxRQldHZTVmWnRGS2dkZnZBVzdhSkNnMGtFRUx3ZWZlNkNqWUpmUdIBlAJBVV95cUxQc1M1NWt0azdaVjJZUl9IM2N2MWVMcC1QSklObzdWQkFrdWtFYjBSSFB3ZzNnZmpCU3R5anVJLVJwQ0JyX1hYdmtwS0lJd2xWdmFlckRZN3QtZ1Bobkw4MFNrMFJIa2VuZ3BuZkVraWJ1STkxWnFiejdXd3BPa2JQaW92ZnJwaHRDRmFoSDdSYUlTbTA5bTdlMWNfZ1ZlNmRHejZpWGVrMFV6WHJORFJsX0NfalUxc0RlNmhuRFpBT3FJSlhHeW9FVTJseVBYX2o0X0VCRXV5RGlDVC1UQ0pZLUpVaVEzVXdvYW92RUtOZ0FIalU0SXRSQmlmaWFsbVZmMmRfM19QdUh3cU1vQVpFT0wweFk?oc=5

### Emergency Powers Expansion
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 23
- Query feeds failed: 2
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
  - martial_law_or_military_language: HTTP Error 429: Too Many Requests
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: HTTP Error 429: Too Many Requests

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
