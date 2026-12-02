# Constitutional Risk Dashboard (0-100)

- Generated: 2026-12-02 12:39:32 UTC
- Methodology: **v2** (extraction: AI event extraction)
- Score: **3 / 100** (Baseline Institutional Noise)
- Previous day delta: **0.0**
- Delta vs 7-day average: **-3.5**

## Interpretation
- Band meaning: Normal democratic conflict and routine legal contestation.
- Signal scale: 0=green, 1=watch, 2=yellow, 3=orange, 4=red.
- Formula: domain severity = max(mean signal severity, max signal severity - 1); domain points = domain weight * (domain severity / 4); total score = sum of domain points, then raised to any active trip-wire floor.

## Domain Breakdown

| Domain | Weight | Severity (0-4) | Points |
|---|---:|---:|---:|
| Elections and Transfer of Power | 22 | 0.06 | 0.34 |
| Judicial Independence and Rule of Law | 15 | 0.00 | 0.00 |
| Opposition Rights and Political Pluralism | 14 | 0.00 | 0.00 |
| Executive Constraints and Emergency Powers | 13 | 0.08 | 0.27 |
| Civil Service and Agency Independence | 10 | 0.00 | 0.00 |
| Civil Liberties and Information Environment | 10 | 1.00 | 2.50 |
| Security Sector Neutrality | 8 | 0.00 | 0.00 |
| Federalism and Legislative Oversight | 8 | 0.00 | 0.00 |

## Highest-Risk Signals Today

| Signal | Domain | Severity | Source | Confirmed | Coverage |
|---|---|---:|---|---:|---:|
| Press Restrictions or Retaliation | civil_liberties_information | 2.00 (Yellow) | ai | 1 | 2 |
| Public Funds for Political Promotion | civil_liberties_information | 0.60 (Green) | ai | 0 | 5 |
| Election Administration Capture | elections_transfer | 0.25 (Green) | ai | 0 | 2 |
| Legislative Bypass by Executive | executive_constraints | 0.25 (Green) | ai | 0 | 2 |

## Evidence Samples

### Press Restrictions or Retaliation
- Assessment: ABC News reports that the Trump administration has targeted specific individuals including James Comey. This constitutes a real occurrence of state action that raises costs or legal risk (targeting by name creates reputational, investigative, or potential legal pressure). However, the report is limited to naming individuals targeted; without detail on the specific mechanism of retaliation (prosecution, removal from office, legal action, loss of license), the severity is contained at level 2 rather than escalated. A confirmed, orchestrated campaign with verifiable legal or official action would be severity 3+. This is credible press coverage of a real targeting action.
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-01) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5

### Public Funds for Political Promotion
- [The Forward] Why the controversial NBC ad was not antisemitic - The Forward (2026-11-30) - https://news.google.com/rss/articles/CBMiekFVX3lxTE01VmdkbkhvLVMxQ2dzeVlvUTVoaFhPVTA0ci0wMmxibkNZUU1NLTBUdzhWTk9zb0hJSnBtSFJDbDdzb0FEekFuQzJRel9wTGNjS3dJcHJIb0l6ekdpamlsWFlSSld6LW0yTjZoSE9rLXBMdlgwZkItYkhR?oc=5
- [New York Daily News] NBC pulls ad criticizing US aid to Israel after backlash - New York Daily News (2026-12-01) - https://news.google.com/rss/articles/CBMinAFBVV95cUxPWmFVVUFFVEg0UGoxUVJVdjlwakk2bVY1OHNjdXh6Yzhzai1kTlJBLTZvVUhrUzR6dmdSQkZteERFdzM2dzhPRzRWN1ZLS3N6M3FhNWhGUzBuSTg2ZDZnZDFnT2gtOUFqTW1vS3pESk5TMW1LdjVaSVhrVmVmd3FVVFpQdWV4b0EtaFVkNnR2RzVGdHhWS3phWGdNUnE?oc=5
- [Baptist News Global] The ad protest that makes God sound antisemitic - Baptist News Global (2026-12-01) - https://news.google.com/rss/articles/CBMihwFBVV95cUxNc0lfa0pBV0c1QUp3dEtrQ0VfOXIyaFFjb0FSMzNDUUluUkl6MWVWMUdkenRFRXpoQlV0NWQ1c283bmphS2NpSTZZZ1JDNWJ0aWhtWFNfTG1YbG9XemdVQmFGbXJEdUttNTlhTnNaalpyTUlCOUJUbm1LN29kR3IyaGowWWZKejg?oc=5

### Election Administration Capture
- [ABC News - Breaking News, Latest News and Videos] Here's a list of the individuals, including James Comey, targeted by the Trump administration - ABC News - Breaking News, Latest News and Videos (2026-12-01) - https://news.google.com/rss/articles/CBMirAFBVV95cUxQeDV4U3lXWlRPTHY5M1ljNzBTUEdlZEx2R2c5N1VSQ0NSLXAxbUp5bW1PREhFV2YtX3VaX0JnTWQteGJHazFYWE9vdXp2ZDVrTkdmREhLVWpkVXUtN0tQQUZfdVNFYUFKWmxWdEZ4a3NfelpMS2lNWjc2V3hpcWdoeldIOHFTRkNRU2hmdV9yNmFVd0NBNmt6U0JiZVU0NUJEeHpkLXo4QThUaWlk0gGyAUFVX3lxTE9nUFNSZ0VyeGtKYkluY181dEdkR3lvdlZNck83dWlhbXAyMzA4aTI3Um8tY01RdkVGWkVDLVhuTUg2b2dDXy1jbFpHMjBnLWZBYm0yV3lLeG9ZSWRUOG56U24xd05NTlBEM2JhMktaaFR4a0VacURFckVIOTFqT2dlNGdKa2Z5ZC1MN2FNUFdIdWNvTWxabG9lMVlmY1owNjF6NlM5VGU3NDRMT29zdUJCcXc?oc=5
- [ABC News - Breaking News, Latest News and Videos] 'Going to be practical': Sen. Markwayne Mullin speaks out after being named Noem's replacement at DHS - ABC News - Breaking News, Latest News and Videos (2026-12-01) - https://news.google.com/rss/articles/CBMipgFBVV95cUxQRGFPSVpoVFZTUlFjaDZRakItV05kaVlGVlluM1pMRGRvTkpaS2RFNlY2ZElwbFFOUEwtQVhSTzVVZlRmSmVBb1JFZDBaaVRqR05kNnZydDNBcFVOak5ENzZvRmdaOFdLTk9sUk9Kc3hSdnB4a3VEcGl6NDJ0M2RNTG9mMjFSUkd0MlNUYnl2QTNjeDI3aWt1UHM3WVBXaGhTOVY0VXBR0gGrAUFVX3lxTE1JN1FWZ1RwMHQ4aEpyckdLR2RxTnhucVUwZ21uVWZscnBKU3MxZFBQX3RaTXlBZE45YnBXLUo0OW4tSWRWdDRRVnFtTHhxbVdzMTJuLTNYQXdQUlB2M0hobldMT05hN2xscnlXLXVjT2VaX2I5WXlzWWdiY0lWNHIzZ0dDMnBDTFN5bUx1bXpQRkduNzdjcF9nS2ZqbTZZMm5YQmRaOTlPVjdNYw?oc=5

### Legislative Bypass by Executive
- [SCOTUSblog] The major questions doctrine’s mistaken premise - SCOTUSblog (2026-11-30) - https://news.google.com/rss/articles/CBMiigFBVV95cUxNaG1kd04tWV9uckRqRGFFVWUwamFtVnAtMkhRMmZMZDU5NFAxUERqUXdVd2NNdmFkblVTdnFyVm4wbE9ZM3BBa2FlSWtRejN0OEZiSElLZWVSU0c4N096NWlybU9RSEd4bXVvdXJGTlctWE5GUVhOZTFmbWRJMXJsd1NCSEF5QzRBNEE?oc=5
- [JD Supra] The Silent Line: Insurance, Artificial Intelligence & Coverage — A Transatlantic Monthly Briefing | Issue No. 3 - JD Supra (2026-12-01) - https://news.google.com/rss/articles/CBMihgFBVV95cUxOSVNCMkEtekg2XzJBUzhxWlp6RTVMWUJLMjAtblNEVUJReHUxV3c5SkxENGowNjA2eWJFZlNYVEJlR280Z1FRQUVSUE1FYmtaa1VQdWFHbGd0T1dlUGQxVWVyTHZtUTVCdFpDVVVMY2RMbWJQc0Y2LWtzUHZMTU5WTUJET1RJUQ?oc=5

## Data Quality

- Query feeds attempted: 25
- Query feeds successful: 25
- Query feeds failed: 0
- Primary-source lookups: 22 signals, 6 official documents (Federal Register, CourtListener)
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
