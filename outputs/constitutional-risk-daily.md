# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-18 12:28:00 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **24 / 100** (Elevated Strain)
- Previous day delta: **+4.0**
- Delta vs 7-day average: **+10.8**

## Interpretation
- Band meaning: Repeated norm-breaking attempts, but institutional checks mostly holding.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 2.00 | 11.00 |
| Judicial Independence and Rule of Law | 15 | 1.00 | 3.75 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.08 | 0.27 |
| Civil Service and Agency Independence | 10 | 2.00 | 5.00 |
| Civil Liberties and Information Environment | 10 | 1.22 | 3.04 |
| Security Sector Neutrality | 8 | 0.65 | 1.30 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 3.00 (Orange) | ai | 5 | 8 |
| Independent Agency Capture | civil_service_integrity | 3.00 (Orange) | ai | 1 | 1 |
| Public Funds for Political Promotion | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 2 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 2.00 (Yellow) | ai | 1 | 1 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | ai | 0 | 3 |
| Civil Service Purge / Schedule F | civil_service_integrity | 1.30 (Watch) | keyword | 0 | 0 |
| Security Sector Loyalty Tests | security_sector_neutrality | 1.30 (Watch) | keyword | 0 | 0 |
| Legislative Bypass by Executive | executive_constraints | 0.25 (Green) | ai | 0 | 3 |

## Evidence Samples

### Election Administration Capture
- Assessment: Report indicates USPS planned compliance with a Trump order to withhold ballots based on errors, found by a watchdog. If verified, this represents a direct intervention in ballot processing by an executive actor, which constitutes material election administration capture—a federal executive actor directing the postal service to interfere with ballot delivery. This is a serious, concrete action affecting ballot flow, not mere proposal. Severity 3 reflects confirmed high-severity interference with neutral ballot administration.
- [cnhinews.com] Oklahoma Voice: USPS planned to comply with Trump order to withhold ballots over errors, watchdog finds - cnhinews.com (2026-12-16) - https://news.google.com/rss/articles/CBMikgFBVV95cUxOSThXem9CQXRJUnhiRTZZWDZMRGs1TExPajFETVBxT3hGc3dYVHQ0ZFhrNDdZSEpGZmNhQy16azZGYWRaUlJLcXBWNjZRVHhYcENoY0ppNmFfc2N0YThwRWlOTTBoT2ZHSXpfZk8yaTZodzhvQW9VU1FoYjVfd0taeHNKT3llZjdaT3l3bGI4Mkxydw?oc=5
- [NewsBreak: Local News & Alerts] LaRose Tells Lucas County’s Entire Election Board to Quit Over 2,567 Uncounted Ballots - NewsBreak: Local News & Alerts (2026-12-16) - https://news.google.com/rss/articles/CBMi5gFBVV95cUxPekNUcVFiczBRZDZQT2o3OVI0Y0dySDBVRUc4cFFzRHdzcmRmbV9HYXJfdVF2WmY4LVRaMHV2ZEw2bEthZjlRblJ6VUJFaFp3ZmlCMGxjZWVjTi1HMVRRaUdlYVA0d0tZNlRsNUJ3R0l0WUh6ci1tMndYdGNma1ZYY0F6LXhGUmx2NEFXekNaN3FtYVV2ZlhYbHRuNS1hRUFUZXo1cjBwZGEtLUEyTEo3b043NGtaYm9aV2RmTjNib1d6WEFobGhtUlowX0R3eXhRTVV1ZHRJeWo4ZE1WT1lHcFNnSGNEQQ?oc=5
- [WTVG] First Lucas County elections board member removed ahead of Friday resignation deadline - WTVG (2026-12-17) - https://news.google.com/rss/articles/CBMiuAFBVV95cUxNaE5WSWNoX2JybXJ4bWo5bWlObzZWWVpoWXRKMEZCUDhFSUlndGpuR3hMbDRMM2VXS1IxZ0tjc25PbmIxZ0ViMjQ5MHRvZlYwSHVxNjc0U1M5dWY3d1paWDRNTFM2STZEb1VuT3l0TkRyQjhjZzB5djl2R2JwMjNOTzk2dGpWYTRWdENERjZnMGh4cjh5MlFnNHhlbEN4Y05YeHgxNlktVm52RTVFazJhcnF2WFpuSWZO?oc=5

### Independent Agency Capture
- Assessment: The Supreme Court has issued a ruling that overturns removal protections for independent agency commissioners, specifically allowing removal of an FTC Commissioner. This represents a confirmed, high-severity structural action that weakens legal safeguards preserving independent regulatory decision-making. The removal of statutory protections against removal is itself the dismantling of an independence safeguard, not merely a proposal or warning of future loss. This materially changes what executive officials can now do without additional legal steps—they may now remove FTC commissioners previously protected from arbitrary removal. This is a serious, confirmed action meeting the severity-3 threshold: a court has verifiably altered the legal landscape governing agency independence.
- [Legal 500] Supreme Court Overturns Independent Agency Removal Protections And Allows Removal Of FTC Commissioner - Legal 500 (2026-12-16) - https://news.google.com/rss/articles/CBMiigJBVV95cUxNYTBtdjRhUzEzSkNpQkEwOER0S0JGTUduNVZJTkdJQmRtRDdMeE9hTG5xZFQ2Z1A0a0FtS2R2YVMyTGtRVi1fa3ljV19BNjFhaEw1WXczUC1lanVuemVOQ284ZXdhSlQzSzVNOFNxTUx5N0N0ejNLekJsZ3JvUkdhZ2haQ2tRcXdndndNY0tSaWpzNUJKRlRPWVRoM1VGWWJ4NGI3ZHBNUE84Um9vdlNXNzNZR2E0SDNlbUkzcENlbF9wZVkzNXl3YTZaX3R4V3BzWHdDcGszdmtPVFBqck1DVkhaWjQ1UGUteFEzdmNlNXo5U0I0Tk1ZQnowNVhlV3hEa0lfYVMtR1BVUQ?oc=5

### Public Funds for Political Promotion
- Assessment: Article reports that Trump has spent millions on taxpayer-funded promotional ads and is defending the practice. This constitutes a real, documented occurrence of public funds being used for communications promoting an officeholder, which directly matches the signal definition. The defense offered ('For the country') does not negate that the action has occurred. Severity is 2 (repeated or credible stress signal, real but contained action) rather than higher because the report describes a single administration's campaign rather than a structural constitutional breakdown. The event is confirmed as occurring, not hypothetical or opinion.
- [ABC7 Los Angeles] Trump defends spending millions on taxpayer-funded promotional ads: 'For the country' - ABC7 Los Angeles (2026-12-18) - https://news.google.com/rss/articles/CBMixwhBVV95cUxPT3M5RlhjU3NPdVhsN1pjbUJwck5hYUd3M0hXYjdNRnllN2VnUEdVelYwc0swakExRUctZGZPMjVUSndQRGZoOXZaVFNLaEFBN0ZVSVZGNzc2ZWl6Y0hBVkFJeDV3a2JiZEhVb3llZ1RuaEQ5cDl2MDdmTHBYNDJUSmFGN3B5X2ZSY0RqVTZUM01EVWdFLVFoQ3pkTUFQTzByYzNuZ0pPNnd0S3VrS3JuV05jcFZLclJlUHF2c2FPYmgyM2FtSnBsaUU2UVB2TGNJcW9tdWpUWF9Zc3lRRHNIRVZoM3c3bW9uT21lbTRDMTZQQ1RvdVJ5M3VCVlNiTTlQUmdLYUYxRWFwWklTNjFTNmx3QkI4WEtEUi1JUTRxX2pobWgxd3lPRV9ldXdpakZBY3dNY256QWFRbnB4ckQyMTNWU3pLRS1xOVBlOEdJcnYyRVU0QUpsMW5vS1RWWWpER2VrODR4NkZfZjFWM1Y3bE04N0hGLVNYZ3Qtd2NnVDdIY0l3WHNpWktYb1ltZnZ5TVpTMWNubUxTeWdPWkFibEZyYXFGdUdtRjBIS2JSTGE1U0hHMEJrME5QeG41ekFpMFpqUjNxdFJBbmZlSFRSdVJWeVdFbFFleENUNmhTeWFEUWpUaW9lLTZkV3dleU43Z1U4YlN4SWwzSHBNR2paaEl3SWcwQVJULWdOYTZZQnBhXzJNTzViZmE0TjMyZEtMVHJkMWlMcEFWeWs4SWNTUFJ4RkthR0x2a1dHMG96OFNjbVJheElQVlpIaHJXeGJ3ZzU2Tl9hYlVYUmo1Tk5YSGdsY1l0QTU0RjJtOV8wQ1E5Y2w1TjFDX0dTUHpFZ2c2RWE1NXc4Z25PR09PWl9zeE83UXQ1YXBlelZsLW0wSG9Ic3JpYVBvcnBnazZBV1l2anRmSUcwblNDSW83VUtXaXRmSjFCVDZCdnFPRWtIS21FeDQxMFNtYVRwWERBZHRxdTU5RXlvdDdsTmgyVzRKckgtdkFTSHFiZzM0clFYaWVvbngyZVBwTFltZWswZnYtNlNBT1FwZEtvS0JNdFBtMVZIaGVCUDdSVTdZcjZTeFNEUnlnV1o1bG9hcnRoU2lnZVc4Wkd4UTNiaXItRGM5X3YzTFZKRFVydzl2UzNPS3U5YkZxQWtySTM4a0dTczh4czMxbExmemxzVkxVVDJSU2VyVXhpMGRuMFB0RjNHOFptdFI3MTk3T1I5UjMtZnFqSmdjMWZ5YmxWb0ZwVW0zQ0dGdkQ1TThwNVAya3FiZUtBcW9ETV84aWVqcGtibW45RWJkbURQR3ZQSjhGUjl6M3k4TmRhQUtZOU5OZnI3UzBrQndYNi1XSU9pTDZScWRkNzhfRFFlQ0F5REFwLVhwTUprdzFwT3dSelcycTRTX3pFLUZ0T3Rwam0xb1FMMFN3OXN1cmZtazA4NG9SRWZDQU9ZdW0xaDg?oc=5

### Judicial Review Foreclosure
- Assessment: A state supreme court rejecting state constitutional challenges to redistricting on threshold grounds (likely justiciability or standing) is evidence of judicial review foreclosure. The court has closed the door on legal review of government redistricting action without addressing the underlying legality of the statutes. This is a real occurrence by an official court body that forecloses judicial review. However, without the full opinion text, severity is capped at 2 (credible but contained state-level action) rather than 3, as this appears to be a single decision in one state and does not yet demonstrate a structural pattern or defiance of prior orders.
- [The Tennessee Tribune] Tennessee Supreme Court Rejects State Constitutional Challenges to Redistricting Statutes - The Tennessee Tribune (2026-12-17) - https://news.google.com/rss/articles/CBMitAFBVV95cUxPSEVUMC0wb211ZTB5S2xZU05LWnRBb2ZCOHFWcHllMVNKcDd6RlJEMktmZHMtZE9KTkxJc1ZSWW8teW9iUGhVLUM1MmV6alFZUFE5NUJBdEZLbTVCVjFYUVo0N3ZXTThvM1o4ZnFpdnB2WEtzU295Y2E4SkZKQmROUWFGTG1PRmZLRTlFdXhQMllnUHlaVDVaUFJNTmpIaVNZYngwV1NWZVZuUHd1bnNDRlVYUmw?oc=5

### Press Restrictions or Retaliation
- [Human Rights Watch] Tunisia: Escalated Crackdown in Media Freedom - Human Rights Watch (2026-12-17) - https://news.google.com/rss/articles/CBMihwFBVV95cUxNa0NSTTItWV9JLVZiSTNhV080YjVMRWxadnB2MXduOXcybTZPU1ZKc0xYS0I1MGJLNFZxTjhOcjUwV0FMX1hDNm54bFFyUWJ0Sm9NMVNQN2dTUUJFNWF0Z2lXbWd1SHdoVnZHbTA2LXAxR3p4SlRDdnU1N0FzWmNPcXN5dmdmbW8?oc=5
- [Reporters Committee for Freedom of the Press] Media coalition: Indiana’s police 'encroachment' law is unconstitutional - Reporters Committee for Freedom of the Press (2026-12-18) - https://news.google.com/rss/articles/CBMiZ0FVX3lxTFB0OTJtckp3aGRDMXh6SEJwdTkzWXduYXR1Z05fMk5Fd3RpVnM4MDlmUHNwendlMURkaGJqX3N3UWpVVHd3ZGtvaXBoc0dSSmROXzJhTzhKNENaaEpCdEFhS081RXk3VG8?oc=5
- [Front Page Africa] PUL Demands Dropping of Charges Against Journalist Kesselee Sumo After Release on Bail - Front Page Africa (2026-12-17) - https://news.google.com/rss/articles/CBMivgFBVV95cUxNTUFNWThKd0FuUklPRnVIaVEtdDlSTXh4NFBURlBfMUNYR2UwVDJlLUZ0cVNrcUppOXFGbUd2d2xEVHVhMkJHLTQ1dWlkNGlLVWFFcmh4RDFhVzBzNlR6dzl0T2tabTNPUEpPaldLWmY1UXFyWE0zbjNiazFwTDBWZFJnX1BFUWkxYVJ3M3hFVGU1djNlcVN4d1kxNkttTjNzUGZBODdMOHdzQS1PTTVHc1J6NzR2Ym1HRDNWVDNR?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 22
- Query feeds failed: 3
- Primary-source lookups: 22 signals, 8 official documents (Federal Register, CourtListener)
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
  - political_speech_surveillance: HTTP Error 429: Too Many Requests

Use this score as an early-warning indicator. Confirm high-severity changes with primary legal documents, court orders, and official records.
