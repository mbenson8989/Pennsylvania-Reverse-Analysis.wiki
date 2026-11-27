# Full Reversal Analysis

> **\*All 2026 figures are UNOFFICIAL.** Pennsylvania Department of State (DOS) election-returns site, 2026 General Election (election 117, status "U" = unofficial), Governor county breakdown downloaded Nov 27, 2026, 11:15 AM CT. Registration: DOS certified voter registration statistics for the Nov 3, 2026 General Election. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing.

This analysis reverses the 2026 Pennsylvania Governor race, the only statewide race on the 2026 ballot, county by county across all 67 counties, using Pennsylvania's own equation (**S = 20.35 × (D/100) + 8.73**, fitted to Pennsylvania's own registration and returns). **With the injection removed, Shapiro still wins, by 162,270 votes instead of 1,126,154\*.** Every figure was checked by two independent passes: 7,737 checks, 0 mismatches.

## Statewide result

| Race | Actual margin\* | Votes removed by the injection equation | Margin with the injection removed | Result | County page | Data |
|---|---|---|---|---|---|---|
| Governor and Lieutenant Governor (Josh Shapiro and Austin Davis vs Stacy Garrity and Jason L. Richey) | D +1,126,154 | **481,942** | D +162,270 | **Does not flip.** Margin shrinks by 963,884 | [67 counties](Full-Reversal-Governor-Counties) | [CSV](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/master/PA_governor_full_reversal_master_67_counties.csv) · [Top 10](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/master/PA_governor_top10_removals.csv) |

- **Actual (unofficial):** Shapiro 3,040,772\*, Garrity 1,914,618\*, all votes in the race 5,020,411\*. Shapiro by 1,126,154\* (22.43 pts).
- **With the injection removed (moved D → R):** Shapiro 2,558,830, Garrity 2,396,560. **Shapiro still wins by 162,270** (3.23 pts). To flip, the removal would need to be 81,136 votes larger.
- **Removed only (not given to Garrity):** Shapiro by 644,212.
- **Counties that flip D → R with the injection removed (8):** Bucks, Lancaster, Berks, Cumberland, Washington, Beaver, Centre, Montour.
- **Zeroed (1):** Fayette (below the line by more than the offset).

## Pennsylvania's constant

**S = 20.35 × (D/100) + 8.73** (m = 20.3523, b = 8.7280; R² = 0.240; mean absolute residual 3.06 pts; n = 67). The offset, **8.73 points**, is Pennsylvania's own constant. It is the same surplus-form equation as the unpublished locked-page draft (2026: S = 20.33 × (D/100) + 8.73 on the Nov 19 download), refit on today's DOS download.

## Where the offset fits in

Of the 481,942 votes removed, **434,752 (90.2%) come from the offset** and 47,192 from counties' distances above the line. Most of the removal comes from the offset because it is taken off every county.

## Top ten counties: votes removed (Governor 2026\*)

| Rank | County | Population | Removal, pts | Votes removed (injected, hypothesis) | Shapiro, injection off | Garrity, injection off | County winner, injection off |
|---|---|---|---|---|---|---|---|
| 1 | Montgomery | 877,643 | 13.63 | **53,692** | 232,745 | 157,521 | D |
| 2 | Chester | 557,116 | 17.83 | **43,610** | 122,306 | 119,730 | D |
| 3 | Bucks | 647,828 | 14.08 | **43,005** | 147,502 | 154,500 | R |
| 4 | Delaware | 580,937 | 12.95 | **30,517** | 140,629 | 92,956 | D |
| 5 | Lancaster | 563,159 | 14.05 | **30,384** | 81,253 | 132,024 | R |
| 6 | Allegheny | 1,225,035 | 5.31 | **27,724** | 345,270 | 171,190 | D |
| 7 | York | 473,197 | 13.01 | **23,508** | 64,327 | 113,373 | R |
| 8 | Cumberland | 277,270 | 15.73 | **18,094** | 46,823 | 66,070 | R |
| 9 | Philadelphia | 1,574,281 | 3.24 | **16,116** | 426,987 | 66,335 | D |
| 10 | Lehigh | 384,383 | 10.95 | **15,275** | 74,206 | 63,303 | D |
| | **Top ten total** | | | **301,925** (62.6% of 481,942) | | | |

## Which races were on the 2026 ballot

| Requested or possible race | On the Nov 3, 2026 PA ballot? | DOS source |
|---|---|---|
| Governor and Lieutenant Governor (joint ticket) | **Yes**, the only statewide race | DOS election returns, election 117, office 3 (Governor) has county results for all 67 counties |
| Attorney General | No. Elected Nov 5, 2024 (4-year term; next in 2028) | DOS election returns: office 5 is empty for election 117 and has results for election 105 (2024 General) |
| Auditor General | No. Elected Nov 5, 2024 (next in 2028) | Office 6: empty for 2026, results for 2024 |
| State Treasurer | No. Elected Nov 5, 2024 (next in 2028) | Office 7: empty for 2026, results for 2024 |
| U.S. Senate | No. PA's Senate seats are up in 2028 and 2030 | Office 2: empty for 2026, results for 2024 |
| Lieutenant Governor (separate) | Not separate; elected jointly with Governor | Office 4 empty for 2026; running mates are listed inside the Governor results |
| Statewide judicial (Supreme, Superior, Commonwealth Court) and retention | No. These are held in odd-year municipal elections | Offices 8–10: empty for 2026, results for election 111 (2025 Municipal) |
| Statewide ballot question | None | No statewide question appears in the DOS 2026 General election-returns results (only local questions were on 2026 ballots) |

Office probe log: [raw/enr_office_probe_20261127.tsv](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/raw/enr_office_probe_20261127.tsv)

## Sensitivity: the Nov 19 download

On the Nov 19 DOS download (used for the main Pennsylvania analysis), the line is S = 20.3290 × (D/100) + 8.7332, the removal is 482,104 votes, and Shapiro still wins by 161,164 with the injection removed. Same conclusion. [CSV](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/data/PA_governor_full_reversal_SENSITIVITY_nov19_download.csv)

## Read before presenting

- **The winner does not change.** Shapiro's actual margin (D +1,126,154\*) is more than twice the removal.
- **Most of the removal is the offset** (90.2%).
- **The fit is loose.** R² = 0.24: registration share explains about a quarter of the county-to-county differences.
- **The pattern is not new.** The same equation removes 481,362 votes in 2018 and 369,634 in 2022. See [Historical Pattern and Saturation Hypothesis](Historical-Pattern-and-Saturation-Hypothesis).
- **Cast vote records (CVRs) may be blocked.** Testing whether any votes were added would need ballot-level records. The analyst has not obtained Pennsylvania cast vote records, and access to them may be blocked or refused, so ballot-level testing may not be possible.

## Graphics

![Governor: when you remove the injection equation](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/1_PA_governor_injection_removed.png?raw=true)

![Votes removed by race](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/2_PA_total_votes_removed_by_race.png?raw=true)

![Governor top ten counties](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/3_PA_governor_top10_counties.png?raw=true)

## Verification

Two independent passes over all 67 counties, straight from the raw DOS files, with different parsers and code paths: **7,737 checks, 0 mismatches; 10 of 10 source checks passed.** Details: [compare_summary.json](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/verification/compare_summary.json).

---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Methodology](Methodology-What-the-Analyst-Did) · [Historical Pattern and Saturation Hypothesis](Historical-Pattern-and-Saturation-Hypothesis)
