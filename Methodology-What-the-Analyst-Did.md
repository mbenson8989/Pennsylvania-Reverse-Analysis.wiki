# Methodology: What the Analyst Did

> **\*All 2026 figures are UNOFFICIAL.** Pennsylvania Department of State (DOS) election-returns site, 2026 General Election (election 117, status "U" = unofficial), Governor county breakdown downloaded Nov 27, 2026, 11:15 AM CT. Registration: DOS certified voter registration statistics for the Nov 3, 2026 General Election. **Treating the removed votes as injected votes is the analyst's hypothesis.** The arithmetic measures a pattern. It cannot test cause, and nothing here is proof of wrongdoing.

Plain steps. Anyone with the DOS files and a spreadsheet can redo this. All source files are in [raw/](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/tree/main/raw) (with download times, URLs and checksums in [SOURCES.tsv](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/blob/main/raw/SOURCES.tsv)); the code is in [scripts/](https://github.com/mbenson8989/Pennsylvania-Reverse-Analysis/tree/main/scripts).

**Terms.** Registration share (D) = Democratic registered voters ÷ all registered voters × 100. Vote share (S) = Democratic votes ÷ all votes in the Governor race × 100. Gap (G) = S − D (the "surplus"). Fitted line = the straight line that best runs through all 67 counties on a chart of G against D/100. Multiplier (m) = the line's slope. Offset (b) = the line's constant; Pennsylvania's own offset. Residual = how far one county sits above (+) or below (−) the line. Full reversal = residual + offset. Zeroed = a county whose full reversal comes out negative, set to 0.

**(a) County-level measurement.** For each of Pennsylvania's 67 counties the analyst took, from the Pennsylvania DOS: the Democratic, Republican and Libertarian Governor tickets' votes (DOS election-returns site, 2026 General, county breakdown), and Democratic and all-party registration (DOS certified voter registration statistics, Nov 3, 2026 General Election). Pennsylvania has party registration, so no stand-in is needed. D = Democratic registered ÷ all registered × 100. S = Democratic votes ÷ all votes in the Governor race × 100. G = S − D. **Denominator note:** the DOS does not publish a county-level "ballots cast" figure, so the denominator is all votes in the Governor race (D + R + LIB), the same denominator used for Pennsylvania's locked equation. (Iowa, Kansas, Nebraska and Texas used ballots cast, which their states publish.)

**(b) Pennsylvania's line.** Plot all 67 counties: G on the vertical axis, D/100 on the horizontal. Fit one straight line, **G = m × (D/100) + b**, by ordinary least squares, every county counted once. Pennsylvania data only; no other state's constants. This is the surplus-form ("share") equation, the same form the Iowa, Kansas, Nebraska and Texas reversals use. On today's DOS download it is **S = 20.35 × (D/100) + 8.73** (m = 20.3523, b = 8.7280; R² = 0.240; n = 67). On the Nov 19 download used for the main Pennsylvania analysis it was S = 20.33 × (D/100) + 8.73; the 2026 county counts have changed slightly since (Lehigh, Montgomery, Perry). Pennsylvania's main analysis also has a change-over-time equation (ΔG = +4.60 + 0.55 × drop in Dem registration share). That one measures the change from 2022 to 2026, not the level in one race, so it is not the one used to remove votes here.

**(c) Residual.** For each county: residual = G − (m × D/100 + b). Above the line is positive.

**(d) Residual plus offset.** Removal (pts) = residual + b, county by county. That takes out the county's distance above the line and Pennsylvania's own offset, the same way the Kansas, Texas, Nebraska and Iowa reversals did it. A negative result is set to 0 (Fayette is the only zeroed county). Points become votes: removal votes = removal ÷ 100 × all votes in the race, rounded to the nearest whole vote (halves round up). (Algebraically, residual + b = G − m × D/100, so the offset is removed from every county, including counties that sit exactly on the line.)

**(e) Summation.** Add the 67 county removal votes for the statewide total: **481,942**.

**(f) Removal.** Subtract each county's removal from the Democratic ticket and give it to the Republican ticket, then recount the county and statewide winners. The race total does not change. A second version takes the votes away without giving them to anyone (the "removed only" figure).

**(g) Every statewide race, run on its own.** Only one statewide race was on Pennsylvania's Nov 3, 2026 ballot: Governor and Lieutenant Governor, elected as a joint ticket. Attorney General, Auditor General and State Treasurer were elected in 2024; there was no U.S. Senate race, no statewide judicial race and no statewide ballot question (see the table on the [Full Reversal Analysis](Full-Reversal-Analysis#which-races-were-on-the-2026-ballot) page). If there were more races, each would get its own line, its own offset and its own total, and they would never be added together, because the same ballots are in every race.

**(h) Double-verification rule: two clean passes or nothing ships.** Two independent passes recomputed every county from the raw DOS files. Pass 1: pandas/numpy, the `json` module for the election-returns files, `pdftotext -raw` for the registration PDFs, the DOS county-code table for the 2018 bulk file. Pass 2: plain Python with exact fractions, regular expressions over the raw election-returns text, `pdftotext -layout` with a separate parser, county codes taken from alphabetical order, and source checks (registration county rows add up to the PDF's Total row and party columns add to All Parties in both years; 2018 and 2022 county sums equal the DOS statewide totals). **7,737 checks across all 67 counties (2026 today, 2026 Nov 19 download, 2022 and 2018, plus statewide, fit and saturation figures), 0 mismatches; 10 of 10 source checks passed.** Nothing was published until both passes matched.

**(i) 2026 is unofficial.** Every 2026 number carries a \*. When the DOS certifies the 2026 results, this is re-run.

## Worked example: Montgomery County, Governor 2026\*

Montgomery has the largest removal of the 67 counties.

| Step | Value |
|---|---|
| Shapiro votes ÷ all votes in the Governor race | 286,437 ÷ 393,911 |
| S (Dem share of the race) | 72.72\* |
| Democratic registered ÷ all registered | 308,473 ÷ 628,331 |
| D | 49.09 |
| G = S − D | +23.62\* |
| Line value = 20.3523 × (49.09/100) + 8.7280 | 18.72 |
| Residual = G − line | +4.90\* |
| Full reversal = residual + 8.7280 | **13.63 pts** |
| Removal votes = 13.6304 ÷ 100 × 393,911 | **53,692** |
| Shapiro → injection off; Garrity → injection off | 286,437 → 232,745; 103,829 → 157,521 |

Of Montgomery's 53,692 votes, about 34,380 come from the offset and 19,311 from the county sitting above the line. Montgomery still goes to Shapiro with the injection removed. Do this for all 67 counties and add them up, and the Governor total is **481,942** votes.

## What this does and does not show

It shows where, and by how much, each county's Democratic share of the Governor vote sits above what Pennsylvania's own registration line predicts. It does not show why. Independents, other-party registrants and Republicans who cross over also vote for Democratic candidates, and this equation cannot separate them from anything else. Calling the removed votes "injected" is the hypothesis being tested. **Cast vote records (CVRs) may be blocked.** Testing whether any votes were added would need ballot-level records. The analyst has not obtained Pennsylvania cast vote records, and access to them may be blocked or refused, so ballot-level testing may not be possible.

---
[Home](Home) · [Full Reversal Analysis](Full-Reversal-Analysis) · [Methodology](Methodology-What-the-Analyst-Did) · [Historical Pattern and Saturation Hypothesis](Historical-Pattern-and-Saturation-Hypothesis)
