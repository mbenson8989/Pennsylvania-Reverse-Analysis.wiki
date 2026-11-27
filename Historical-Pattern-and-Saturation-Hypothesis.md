# Historical Pattern and Saturation Hypothesis

> **\*All 2026 figures are UNOFFICIAL.** Pennsylvania Department of State (DOS) election-returns site, 2026 General Election (election 117, status "U" = unofficial), Governor county breakdown downloaded Nov 27, 2026, 11:15 AM CT. Registration: DOS certified voter registration statistics for the Nov 3, 2026 General Election. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing.

> **Everything on this page is a HYPOTHESIS or an OBSERVATION, not a proven fact.** Ballot-level records would be needed to test any of it. **Cast vote records (CVRs) may be blocked.** Testing whether any votes were added would need ballot-level records. The analyst has not obtained Pennsylvania cast vote records, and access to them may be blocked or refused, so ballot-level testing may not be possible.

## 1. The same equation on prior cycles: OBSERVATION

Same equation, same denominator (all votes in the Governor race), refit on each cycle's own 67 counties. 2018 and 2022 are official DOS results; registration is the DOS figure for each general election (2022: DOS voter registration statistics PDF; 2018: DOS precinct voter-registration bulk file, summed to counties). Pennsylvania elects its Governor only in 2018, 2022 and 2026 in this window.

| Cycle | Race | m | b (offset) | R² | County mean G | Counties with G > 0 | Statewide pooled G | Full-reversal removal (own line) | Removal using the 2026 line | Actual margin | Margin, injection off |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2018 | Governor (Wolf/Fetterman vs Wagner/Bartos) | 2.44 | 4.93 | 0.001 | +5.85 | 56 of 67 | +10.01 | 481,362 | 175,138 | D +855,770 | R +106,954 |
| 2022 | Governor (Shapiro/Davis vs Mastriano/DelRosso) | 11.76 | 4.66 | 0.070 | +8.62 | 65 of 67 | +10.88 | 369,634 | 210,942 | D +792,660 | D +53,392 |
| 2026\* | Governor (Shapiro/Davis vs Garrity/Richey)\* | 20.35 | 8.73 | 0.240 | +14.94 | 67 of 67 | +17.63 | 481,942 | 481,942 | D +1,126,154 | D +162,270 |

**Observations (not conclusions).**
- **The level was above registration in all three cycles.** Statewide pooled G was positive every time (+10.01, +10.88, +17.63\*). The same full reversal would have removed 481,362 votes in 2018 and 369,634 in 2022. On that measure the pattern did not start in 2026.
- **The line steepened every cycle.** The multiplier went from 2.44 (2018) to 11.76 (2022) to 20.35\* (2026), and R² rose from 0.001 to 0.070 to 0.240\*. In 2018 the line explained almost none of the county differences.
- **The offset rose in 2026.** b was +4.93 in 2018, +4.66 in 2022 and +8.73\* in 2026.
- **Under its own line, 2018 is the only cycle that flips** (D +855,770 → R +106,954). With a nearly flat line (R² 0.001) the removal is mostly the offset applied to every county. 2022 (D +53,392) and 2026\* (D +162,270) do not flip.
- **Applying the 2026 line to earlier years** removes 175,138 (2018) and 210,942 (2022) votes.
- **Democratic votes exceeding registered Democrats:** 1 county in 2018 (Chester), 2 in 2022 (Chester, Perry), 4 in 2026\* (Chester, Cumberland, Wayne, Perry).
- **Ordinary explanations also fit a level above registration.** Independents and other-party registrants (about a sixth of Pennsylvania registered voters in 2026) and Republican crossover vote for Democratic candidates every cycle, and candidate strength varies (Shapiro's 2022 opponent, for example). This arithmetic cannot tell those apart from added ballots.

**Hypothesis (labeled as such):** the same equation fits every cycle, so the pattern may predate 2026 and the 2018 and 2022 "baselines" may not be clean either. The county data cannot test this.

## 2. CD3-style saturation theory, applied to Pennsylvania: HYPOTHESIS

**The theory (from the Nebraska analysis).** In the counties that were the Democratic baseline, Democrats "ran out of votes" (registration effectively exhausted), so the surplus expanded into other counties, especially low-registration Republican counties, and the fitted line grew steeper.

**How the analyst checked it in Pennsylvania.** Pennsylvania has no single "CD3." Many of its 67 counties are split across its 17 congressional districts, so a clean county-to-district grouping is not possible. Instead the counties were split into four groups by 2022 Democratic registration share (Q4 = the highest, the Democratic baseline), the way the Iowa analysis did it. Governor race; the 2022 and 2026\* columns use each year's own fitted line.

| Group | Counties | Dem reg. share 2022 | Dem votes 2022 → 2026\* | Change | Dem registration change | Dem votes per registered Democrat, 2022 → 2026\* | Mean ΔG 2018→2022 | Mean ΔG 2022→2026\* | Share of statewide removal, 2022 → 2026\* | Share of 2026 Governor votes |
|---|---|---|---|---|---|---|---|---|---|---|
| Q1 lowest Dem reg | 17 | 23.44% | 113,614 → 108,238 | -4.7% | -8.0% | 0.85 → 0.88 | +3.73 | +5.53 | 4.6% → 5.7% | 6.4% |
| Q2 | 17 | 29.09% | 200,068 → 192,601 | -3.7% | -7.2% | 0.84 → 0.88 | +2.84 | +5.83 | 8.6% → 9.7% | 9.2% |
| Q3 | 16 | 35.06% | 495,753 → 489,847 | -1.2% | -6.1% | 0.83 → 0.87 | +3.51 | +7.18 | 19.9% → 21.5% | 19.9% |
| Q4 highest Dem reg (baseline) | 17 | 53.25% | 2,221,702 → 2,250,086 | +1.3% | -3.1% | 0.72 → 0.75 | +1.03 | +6.79 | 66.9% → 63.0% | 64.6% |

**What the data shows.**
- **Not consistent with "ran out":** in 2022 the baseline counties (Q4) had the lowest Democratic votes per registered Democrat (0.72), below every other group (0.85–0.83). They were not exhausted.
- **Not consistent with expansion into low-registration counties:** Democratic votes fell from 2022 to 2026\* in Q1–Q3 (-4.7%, -3.7%, -1.2%) and rose only in the baseline Q4 (+1.3%). The correlation between 2022 registration share and Democratic vote growth is +0.29: growth was higher where Democratic registration was higher, the opposite of the theory (Iowa: −0.59).
- **ΔG rose about evenly:** the 2022→2026\* rise was +5.53 to +7.18 points across the groups, a little larger in the higher-registration groups (correlation +0.29).
- **A small shift in the removal:** the baseline group's share of the statewide removal went from 66.9% (2022) to 63.0%\* (2026), slightly below its 64.6% share of the votes.

**Assessment.** The CD3-style saturation theory **does not fit Pennsylvania's county data**: the baseline was not exhausted in 2022, and Democratic votes did not expand into low-registration counties. The line did steepen, but not by the route the theory describes. Whether anything was added at all is the untested hypothesis; it would need ballot-level records.

Data: [PA_historical_governor_same_equation.csv](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/data/PA_historical_governor_same_equation.csv) · [PA_saturation_check_governor.csv](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/data/PA_saturation_check_governor.csv) · [quartile assignment](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/data/PA_saturation_quartile_assignment.csv)

---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Methodology](Methodology-What-the-Analyst-Did) · [Historical Pattern and Saturation Hypothesis](Historical-Pattern-and-Saturation-Hypothesis)
