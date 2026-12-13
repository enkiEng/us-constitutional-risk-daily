# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-13 12:32:45 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **10 / 100** (Baseline Institutional Noise)
- Previous day delta: **-1.0**
- Delta vs 7-day average: **-3.9**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.00 | 0.00 |
| Judicial Independence and Rule of Law | 15 | 0.06 | 0.23 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 1.00 | 3.25 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.65 | 1.62 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Legislative Bypass by Executive | executive_constraints | 2.00 (Yellow) | ai | 2 | 5 |
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 1 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Independent Agency Capture | civil_service_integrity | 1.65 (Watch) | keyword | 0 | 0 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | keyword | 0 | 0 |
| Emergency Powers Expansion | executive_constraints | 0.95 (Watch) | keyword | 0 | 0 |
| Judge Intimidation Campaign | judiciary_rule_of_law | 0.25 (Green) | ai | 0 | 3 |

## Evidence Samples

### Legislative Bypass by Executive
- Assessment: Sen. Heinrich's statement alleges that military action against Iran proceeded without proper congressional authorization. This represents a credible claim of executive military action undertaken without statutory approval—a core manifestation of legislative bypass. However, the item is a senator's public criticism, not an official record or court finding. The event (military campaign) is alleged to have occurred, and if accurate, constitutes real legislative bypass. Assigned severity 2 (confirmed but contained action) rather than 3 because this is filtered through political opposition rhetoric rather than an independent official determination, and it lacks definitive proof of scope or intent to systematically circumvent Congress.
- [NewsBreak: Local News & Alerts] Sen. Heinrich Says Trump’s Iran War Has Accomplished Nothing But Raise Prices And Put American Troops At Risk — Demands Congress “Cut Funding” As Senate Republicans Block Another Effort To End The Conflict - NewsBreak: Local News & Alerts (2026-12-12) - https://news.google.com/rss/articles/CBMi-wJBVV95cUxNNGxJdHZ5WUpsZ1pRXzBSV0VsNmVXSHBTekg5VFpIV2dTT3pBUFBManpNaW1nd05JM3hRNTc1c0JSMUVZRGFWNDFQc05wNmlvcG9Cczc4cnZ5MS01cW5NTzhnS0MzU1I3Qkk0aklaSDJDTkpwY2MxOWozaTFkZFJ4RTZCWnVuV19BcTlhZDJBYXVRLUdkS0tMaTdvX203TVptdUZ1T1JOODM1M05ndmJjdWhhQ0M4bjRTODB4TXVpWTl6WXRBeUFvcmFNSXVhTk1oQU1rbUhUN0NRdDJFTUswd2JXenlJaVVsNWlKLXM0Mk5QVThTZ00tbUhEd3dzY21IRmstY25UTVRPV0lzUkNMZzhaUW55WVZYSU1MZTZzVE41c1NZUDNzQU1xMmxJcWJxbDFaRTBSX0NNODRjRWk0X3JKOThvUE1ZdDgzSS1hY0ZJQzJYaW5Nb1loQ1dqaFZtTURPME9ialZMejQtem42TEFxdGM4WTNWR1lV?oc=5
- [NewsBreak: Local News & Alerts] Rep. Thompson Says Trump’s Iran War Has Killed 23 American Servicemembers, Wounded 800 More and Killed 1,700 Civilians “All Without Congressional Approval” — Votes Again to End Military Campaign - NewsBreak: Local News & Alerts (2026-12-12) - https://news.google.com/rss/articles/CBMi6wJBVV95cUxPamp5ajduclVvd25QUVVLQzBxVUdiMDdkbll3R05CeWFZcHh6TWV2eFAxOE0xdEFRUzlIS3FOajlwNUZzTEJvM09oRWFHSjNtNk9KNEJnQjBuRHlKQ3VXazNQMHhpTm5ZY0ZDcERBLWZrRE9XR3VDbm9EeTk3TVgtdm50bkpEeFd3dXhoR3RvUDN6ZHlFYlRIMGRaUXFnZDN3NnhCZ0YweTdNanBLZzM0RG9OMl9nNnNseHlHaVZ6Sjhta2pFcHNkc3FpUTZiX2ZIVV9HRlZ0cGhKMEVPeXk5OU1MLXYtWnM4a3lzODNDcm84RjN3OFBZelp1c3dLQVVqOWtlOXI3ODdPdkVRaEdkblE3NFpSMm1HS1o4NVRRTzdiakhrUVNkN3c0ZW5PSy1Idmo1YTAyQ21lRGdsMjk4OHV5Wm4tMHo2eVR6b1ZTdFJocm9OTzJiTXBJc3V5Nnd6Y2duYVZvRkJJLUk?oc=5

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Independent Agency Capture
- No fresh evidence links in the current lookback window.
### Press Restrictions or Retaliation
- No fresh evidence links in the current lookback window.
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
