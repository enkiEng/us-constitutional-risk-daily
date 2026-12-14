# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-14 12:35:59 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **8 / 100** (Baseline Institutional Noise)
- Previous day delta: **-2.0**
- Delta vs 7-day average: **-3.9**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.00 | 0.00 |
| Judicial Independence and Rule of Law | 15 | 0.00 | 0.00 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.75 | 2.44 |
| Civil Service and Agency Independence | 10 | 1.00 | 2.50 |
| Civil Liberties and Information Environment | 10 | 0.43 | 1.08 |
| Security Sector Neutrality | 8 | 1.00 | 2.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Civil Service Purge / Schedule F | civil_service_integrity | 2.00 (Yellow) | ai | 1 | 1 |
| Security Sector Loyalty Tests | security_sector_neutrality | 2.00 (Yellow) | ai | 1 | 0 |
| Legislative Bypass by Executive | executive_constraints | 1.65 (Watch) | ai | 0 | 4 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.30 (Watch) | ai | 0 | 1 |
| Independent Agency Capture | civil_service_integrity | 1.30 (Watch) | keyword | 0 | 0 |
| Emergency Powers Expansion | executive_constraints | 0.60 (Green) | keyword | 0 | 0 |

## Evidence Samples

### Civil Service Purge / Schedule F
- Assessment: A final OPM rule streamlining adverse-action procedures for federal employees is an accomplished regulatory action that expands agency discretion in removing or disciplining career staff. The rule operationalizes changes to removal procedures effective upon issuance. This is a real, confirmed action that materially facilitates politicization of the civil service through easier removal mechanisms. However, the summary provided is incomplete and does not clearly establish this as a full Schedule F-equivalent reclassification into at-will status, nor does it indicate a campaign-level or structural constitutional failure. The severity is calibrated as 2 (repeated or credible stress signal, real but contained action) rather than 3, because the rule appears to streamline existing adverse-action authority rather than unilaterally abolish tenure protections across the entire civil service. Final confirmation would require review of the full rule text, but the fact of issuance as a final rule means the procedural change has taken legal effect.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Security Sector Loyalty Tests
- Assessment: This is an OFFICIAL RECORD—a final OPM rule that has been issued and published in the Federal Register. The rule streamlines procedures for adverse actions against federal employees and restricts agency ability to shield misconduct. This is a completed regulatory action, not a proposal. The rule changes what agencies can do immediately without further steps: it alters the legal procedures governing removal and discipline, which affects the institutional autonomy of civil-service protections. This constitutes a real alteration of oversight and accountability procedures within the security/law-enforcement apparatus. However, the summary text is incomplete and does not detail specific loyalty-test provisions or partisan filtering mechanisms. The rule appears to be a general accountability measure rather than a targeted partisan loyalty filter. This is a credible institutional-stress signal (streamlined removals of federal employees can facilitate politicization), but without evidence in the available text of explicit partisan loyalty criteria or targeting of specific security-sector institutions for loyalty vetting, it represents a contained procedural change rather than a structural loyalty-testing regime. Severity 2: a real, confirmed action with potential for downstream constitutional stress, but not yet demonstrating the specific 'loyalty filter' mechanism central to the signal.
- [federalregister.gov] **[official record]** Promoting Employee Accountability (2026-12-09) - https://www.federalregister.gov/documents/2026/12/09/2026-24985/promoting-employee-accountability

### Legislative Bypass by Executive
- [WKZO] Trump White House plots to run out clock on Democratic investigations, sources say - WKZO (2026-12-14) - https://news.google.com/rss/articles/CBMirwFBVV95cUxNN2NuNDNTT3Vfa3ZtdTZ3OHlKaWJ0b1ItZDZzTkhLdUxpQWZfVWFsSzU0bXJ0M2EtN1JMdWNDNlhZQ0hSQ2FfUG9tOUhiOXU0RE1pTEx0Z0RkRElvdEhqTV9LNXZKd3ZFUVNQdkR3ZGVyb2pyMkxDLVRFTE5HOXNZYTItanhqZ05HWGo3a0FaWUhBZ1hTVURfX2ozemh1UmN2b29NdVRXY0pHTGxuTjVR?oc=5
- [FedSmith.com] Politics Or Constitutional Law? Federal Union Challenges FSIP Appointments - FedSmith.com (2026-12-14) - https://news.google.com/rss/articles/CBMie0FVX3lxTE96amZIZXVwaWJ5M2RLdWNreTBVSTRFVmg2aWFST1pRQW9GdzdPQ0dzMXFuNWdQNDNjYzdFcXlRcXFRUEhwdE5SdHVPMXhydS0xWGJHM1lrZE01SmxXV1ZqbS1Xbzk4ZW5LN3AxbjlBakNtME11WFkzVkJKZw?oc=5
- [NewsBreak: Local News & Alerts] Scott Wiener Calls for Largest Democratic House Majority Since 1990 to Pursue an End to Iran War Amid Congressional Efforts to Restrict Trump’s Military Authority — “Voters Didn’t Deliver This Blue Tidal Wave for Love of Democrats” - NewsBreak: Local News & Alerts (2026-12-14) - https://news.google.com/rss/articles/CBMinwNBVV95cUxQX3AzSWpfbHZHN2prb2VoNUF6V3VwUDhXTjd4V0JfOFdIbEkwSkVaM1ppZDFDZDhfSTdWRzlYMHpmVXVEYW55WElUeGtIbHhGRTFDNXdYWGQ3V1JXWE9ubDk2Z0ZGQloxUTBtU1gzVVFFc1NSSmxWWC1WR3RDdzVpNGo1ODA0NkRlUUI0VEJsU1FtMU5fNW9BWmppNF9QMUFialRrbGdNT0VmbzhwRS1fbmJ6UXRtNmpZaFR0YWJUbEJoX0Q0RTlMb3hSNXcwWUxBSjFuRExPY3NZTUNFQ0NRdjBwaFlFLXZSZmcxcXV5OV9Ia3MtX0x1a1NZSE5YZEd0S0NnU2tRTGdLZVNOVkZqQ2pNNmlFSzd3TjM0LUo5a2FUR19LTUR0c1EtN0RJWS04Zjl5elFMSzl2U29hZ2g2YkpkX0dQWmlpWDJpU19XbUFWQnIxV0VsbWNjNEt4ZklBLWJDYkVxRnJiNzctNUlwTnFLTGhKbWNoc3luem1MOFdnNWgyaWlPMkZmWTRTa1hiU193VlJiZWZkLU44QmVz?oc=5

### Press Restrictions or Retaliation
- [Journalism Pakistan] Behind falling journalist deaths, repression persists - Journalism Pakistan (2026-12-13) - https://news.google.com/rss/articles/CBMikAFBVV95cUxOMW9DNzZLaGNJZkVaLUJmR3Z3YTVvVzN6TmlfakxHNC1sSU9KWXdxYTNJLV9ITVRaSVdkN2VoVnhGRm9keHcwVTE3TkRfZnJ3dHE1N2RzTnhQa0owMXpwSUZJQUdETHU0d2gwNG4xeU5oNGJTTmM3ZF9yLW5HRUpTem9faTlONncyNWJFWFlSbnc?oc=5

### Independent Agency Capture
- No fresh evidence links in the current lookback window.
## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 24
- Query feeds failed: 1
- Primary-source lookups: 22 signals, 10 official documents (Federal Register, CourtListener)
- Primary-source confirmations: 2
- Evidence extraction: AI event extraction
- Confidence: **Medium**
- Fetch errors:
  - election_certification_interference: courtlistener: HTTP Error 401: Unauthorized
  - election_delay_or_cancellation: courtlistener: HTTP Error 401: Unauthorized
  - alternate_elector_scheme: HTTP Error 429: Too Many Requests
  - alternate_elector_scheme: courtlistener: HTTP Error 401: Unauthorized
  - politicized_prosecution_opposition: courtlistener: HTTP Error 401: Unauthorized
  - opposition_ballot_exclusion: courtlistener: The read operation timed out
  - court_order_noncompliance: courtlistener: HTTP Error 401: Unauthorized
  - judicial_review_foreclosure: courtlistener: HTTP Error 401: Unauthorized
  - independent_agency_capture: courtlistener: HTTP Error 401: Unauthorized
  - inspector_general_retaliation: courtlistener: HTTP Error 401: Unauthorized

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
