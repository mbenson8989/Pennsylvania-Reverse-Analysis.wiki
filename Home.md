# Pennsylvania 2026: Full Reversal Analysis

> **\*All 2026 figures are UNOFFICIAL.** Pennsylvania Department of State (DOS) election-returns site, 2026 General Election (election 117, status "U" = unofficial), Governor county breakdown downloaded Nov 27, 2026, 11:15 AM CT. Registration: DOS certified voter registration statistics for the Nov 3, 2026 General Election. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing.

This analysis reverses the 2026 Pennsylvania Governor race, the only statewide race on the 2026 ballot, county by county across all 67 counties, using Pennsylvania's own equation (**S = 20.35 × (D/100) + 8.73**, fitted to Pennsylvania's own registration and returns). **With the injection removed, Shapiro still wins, by 162,270 votes instead of 1,126,154\*.** Every figure was checked by two independent passes: 7,737 checks, 0 mismatches.

## Start here

1. [Full Reversal Analysis](Full-Reversal-Analysis): statewide before and after, the line and offset, the top ten counties, which races were on the ballot
2. [Methodology: What the Analyst Did](Methodology-What-the-Analyst-Did): every step, with a worked Montgomery County example
3. [Historical Pattern and Saturation Hypothesis](Historical-Pattern-and-Saturation-Hypothesis): the same equation on 2018 and 2022, and the CD3-style saturation theory tested on Pennsylvania
4. [Governor: all 67 counties](Full-Reversal-Governor-Counties)
5. [Written report](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/PA_full_reversal_summary_report.md) · [Repository files](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis)

## The race

| Race | Actual margin\* | Votes removed by the injection equation | Margin with the injection removed | Result | County page | Data |
|---|---|---|---|---|---|---|
| Governor and Lieutenant Governor (Josh Shapiro and Austin Davis vs Stacy Garrity and Jason L. Richey) | D +1,126,154 | **481,942** | D +162,270 | **Does not flip.** Margin shrinks by 963,884 | [67 counties](Full-Reversal-Governor-Counties) | [CSV](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/master/PA_governor_full_reversal_master_67_counties.csv) · [Top 10](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/master/PA_governor_top10_removals.csv) |

## Graphics

![Governor: when you remove the injection equation](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/1_PA_governor_injection_removed.png?raw=true)

![Votes removed by race](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/2_PA_total_votes_removed_by_race.png?raw=true)

![Governor top ten counties](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/graphics/3_PA_governor_top10_counties.png?raw=true)

## Verification

Two independent passes over all 67 counties, straight from the raw DOS files, with different parsers and code paths: **7,737 checks, 0 mismatches; 10 of 10 source checks passed.** Details: [compare_summary.json](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/verification/compare_summary.json).

2026 figures are unofficial. Sources: Pennsylvania Department of State; U.S. Census Bureau Vintage 2025 population estimates (sort order only).
