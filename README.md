# Recreational Boating Safety: Frequency vs. Severity

## The question
Do the most frequent primary contributing factors in recreational boating incidents also account for the most deaths? This matters because boating safety education and prevention efforts need to consider both how often incidents occur and their consequences.

## The data
- Source: [U.S. Coast Guard Recreational Boating Statistics 2025](https://uscgboating.org/statistics/accident_statistics.php), Table 5, page 23 (COMDTPUB P16754.39).
- Sharing terms: Page 2 permits copying and distribution in the interest of boating safety.
- Scope: 30 primary contributing-factor records, five source fields, national aggregate data for calendar year 2025.

## Tools and methodology
Microsoft Excel-compatible workbook, formulas, summary tables and bar charts. The source table was transcribed into a structured dataset with AI assistance. Subtotals were excluded to avoid double counting. Extracted totals were checked against the published national totals: 3,890 incidents, 568 deaths and 2,119 injuries. Incident shares and deaths per 100 reported incidents were calculated. Unknown and Other were retained in totals but excluded from named-factor rankings.

## Findings
- Operator inattention was the most frequent primary contributing factor, accounting for 788 incidents (20.3% of all reported incidents) and 44 deaths.
- Alcohol use ranked eighth among named factors by incident count (187), but first by deaths (70). That is 37.4 deaths per 100 reported incidents, compared with 5.6 for operator inattention.
- Operation-of-boat factors accounted for 2,246 incidents (57.7% of the national total).

These findings suggest that prevention efforts should consider both incident frequency and consequences, rather than prioritizing incident counts alone. Operator attention and alcohol-related boating safety are reasonable areas for further examination.

![Dashboard comparing incident and death counts](dashboard.png)

## Limitations and next steps
The Coast Guard notes that nonfatal incidents are substantially underreported (pp. 15–16). The data describe reported incidents, not all boating activity. Deaths per 100 incidents is a descriptive ratio, not the probability of a fatal incident, because an incident may involve multiple deaths. The data do not establish exposure-adjusted risk or causal effects of prevention programs. Unknown primary factors account for 123 deaths and remain in the national totals. A next step would be to compare multiple years and incorporate exposure data where available, accounting for changes in reporting policy.

## Repository files
- `boating-safety-analysis.xlsx` — source data, calculated metrics, category summaries and dashboard.
- `boating-safety-data.csv` — extracted source records.
- `dashboard.png` — dashboard preview.
- `source-report.pdf` — original Coast Guard report.

Independent academic portfolio project; not an official Coast Guard analysis. Review and verify the analysis before relying on it for decisions.
