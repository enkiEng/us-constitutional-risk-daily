# Constitutional Risk Dashboard (0-100)

- Generated: 2027-01-02 18:33:09 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **11 / 100** (Baseline Institutional Noise)
- Previous day delta: **+3.0**
- Delta vs 7-day average: **+3.1**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 1.00 | 5.50 |
| Judicial Independence and Rule of Law | 15 | 0.24 | 0.89 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 1.00 | 3.25 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 0.65 | 1.62 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Election Administration Capture | elections_transfer | 2.00 (Yellow) | ai | 1 | 6 |
| Legislative Bypass by Executive | executive_constraints | 2.00 (Yellow) | ai | 1 | 6 |
| Press Restrictions or Retaliation | civil_liberties_information | 1.65 (Watch) | ai | 0 | 1 |
| Judicial Review Foreclosure | judiciary_rule_of_law | 0.95 (Watch) | keyword | 0 | 0 |

## Evidence Samples

### Election Administration Capture
- Assessment: This reports an allegation (via affidavit) that a Trump-appointed director of election security sparked a Georgia office raid. This represents a real action that has occurred—a raid of an election office—allegedly directed by a Trump administration official. While the severity is not extreme (no election was cancelled or overturned), this constitutes a credible signal of election administration being subject to partisan pressure from the executive. The involvement of a Trump administration official in directing action against a state election office suggests potential partisan capture or interference.
- [ABC News - Breaking News, Latest News and Videos] Trump director of election security sparked Georgia office raid, affidavit says - ABC News - Breaking News, Latest News and Videos (2027-01-02) - https://news.google.com/rss/articles/CBMiqgFBVV95cUxQWFNyVlNGblFCd3ZfSEo5RGl2Z1htZGh0eGhxRkJBeGFGU2JKUG5haW5VYlM5RDBXTEV0Y2R0WVdzQTh3MU5lcFgyXzJ4aXJjcm1xcjE2Vzh0T3NzWVl6ck96eDF2MW1lREd1TFZ5Rl9MT2JVcFdyelFwOUJhbGMwWWg3VGZzSi1OYlRrQXUzaVk1YUJWelJjXzJfVmV1dFExRm1hYzNteDFwZ9IBrwFBVV95cUxNU0ljTjFlZmY5cExkci1ETmZKU2d5bm5lZ2NFVTBNUjM2RmdGVHhlNi1EMDFQYzl2Y2FtbXpGY3JDSlZmejZYWGpfenBlaHdQSFJqNENPNWhCWFVJTk0wUW15V3FwTjlFLWpUR3BacEF6U2theFBDdHUwNDZac0NzN3JyR1pEcG9pWU5WTVh6MmxDVHpzT2JJQ0FLNlR3Q25nWjhYcHdKT05mSk5xaDEw?oc=5

### Legislative Bypass by Executive
- Assessment: A judge has ruled that an executive order requiring proof of citizenship from voters abroad was issued without constitutional or statutory authority. This confirms an executive action was taken unilaterally, without legislative authorization, in an attempt to alter voting procedures. The court invalidated it, so the bypass was attempted but blocked. This is a credible signal of executive overreach in a circumscribed area, but the judicial check operated as designed. Severity 2: a real but contained action that was judicially checked.
- [NewsBreak: Local News & Alerts] 'Thus unlawful': Judge rules Trump's attempt to require voters abroad to provide proof of citizenship was issued 'without any constitutional or statutory authority' - NewsBreak: Local News & Alerts (2027-01-01) - https://news.google.com/rss/articles/CBMivAJBVV95cUxNSUcxdzFWVFR4MWNFT24yakRjUlQ3TGY2RTRSbmc0UWxNei1STXpNTXhyeDMxTGhlZ3VKam8zUHNfbGVtYWRmdy1ScEVLZUc3bjdSQVc2TEZaNnV1VlU2UUdyQjYwVkhCMEFid2xOcXBrYkFXXzAyT1BQejYzbjhfcENZZnczaGEtc3RzUkRyX3l4VUtyWm1HZUkwRTV4QTBXVFF3MWgwTlhsWGtFcFhxcjlyRVU0aTF6Wl9HUUxRQi16VHRiUWhDRnd1SmQwVDAxUDZnaUZfQ1JBR0dTcnUwUldUeWFqR0lmYWNnNmxwTGhZMTNTVWNZc2NWc2l5Q1RkWklVUk03SEhuaGxOeXVxMEJDMEJtRU5aSTFSM3FkM0twT2t2N01TY21BQWtMa1psZ2VsTVVpejZQRVow?oc=5

### Press Restrictions or Retaliation
- [The Times of India] Centre cancels satellite broadcast of Keralam-based Reporter TV citing security reasons; channel vows to - The Times of India (2027-01-01) - https://news.google.com/rss/articles/CBMioANBVV95cUxPRy1yUVh4V21MUl9adVAyWmxzczllSHp2ZEo2eGNfak5ldFpNZ2NiUlFmYU16TXRQNElSY0dlM1Q5dHg2TTVfU1dEdTZ3Tk1JQXVHOGNINTZFaUNrWTUtQVpRYTBqa2FlS1VEYUdPQmFIX25jQlFxVWxSbHNreTVCa01pakR6YzZOMmNLT1pCbnNfU3JidUtudVF3MlhPOFFsM3pGdEpmX0RiUXpkd0xvcjZwbThYcWthX214bkJHSURIcUUzbl8ySU1YZmVVbXU1dzF1X0dKcUxtWjJTdmE1VVdSOFZEWmNjbTMyWFZBUHdGdHB0dzM3dUR3SjZHb3RKNTIxQW1zSHlXTHJpMUVIaFd1c25pQnU5TzlwNV9TVHc0UVhrZmZzVldiZTlKanlxM20wTVpxZ3RzZlI0aEJtUjQwVXdydFR5NUxuX2ZMYTYwUGdOam5MblNYWDl1dTlqdDZlT3c1QldNVG12VF9ldFJFZUwyNUNOUElPaEhwRElhYVc0ellhZmxXVXVHNmRIeXV2elh4WHlQeVJ6YVRnQdIBpgNBVV95cUxQcUNDMWUwM1YwZUFCbmlqM0h3d2habVBXTlB5aVdqRnNzS0ZhdEF1UnZPNW1CMXlDOTBaa0F0VzFlczBBb1NRdzdfRzhYMnlJSVJLV0pqSEk1Q2JkY0lRd0lhd1RRMmoyd2pnM3dIUGZTZ09JbS1oWG96eE14QXRFTUE4dk9OdlJfWU9oTVloTmJIWlZuVjF1c2VneTJLMG1ib3ROSlZ6eFV0UVBiOXg0Wnd3V0RXLW1kMkxhTVFPbmNGUTJLb1VsT3R4QktXZkQwa3J3VWhCampla0ZOcGpoMk1iUG1rNkpRZU92clR5YnJVVmtOdVVOWG1OOFJGSHd1Y19GVlRaelFQOUt1bXNHMlNLZHBjanFvRXhmTUlfTncwaVZlWTJYSUVzSmVoNEwyUkcyQlhydkMwdFAyclcyRFE5aEFIWFNjRm5wNVFlZDZwYndSdmw0aXJHNWlXbGd6RG51cFNZOGtyUWx0d1dhWk4yWldYYkNXczJXcXc2ek5mbjVodnBZQWVzMXpCTEpURXZCcWViYTlkWE85Rkc4Wm94RWN0Zw?oc=5

### Judicial Review Foreclosure
- No fresh evidence links in the current lookback window.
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
