# Data Analyzer Skill

## Purpose
Analyze data, identify patterns, and provide actionable insights.

## When to Use
- User shares data (CSV, JSON, tables)
- User asks to analyze, summarize, or find patterns
- User needs data-driven recommendations

## Instructions

1. **Understand the data**
   - What type of data is it?
   - What are the columns/fields?
   - What time period does it cover?
   - What's the data quality (missing values, outliers)?

2. **Identify the question**
   - What does the user want to know?
   - If unclear, ask clarifying questions
   - Look for implicit questions too

3. **Analyze systematically**
   - Summary statistics (mean, median, range)
   - Trends over time
   - Correlations between variables
   - Outliers and anomalies
   - Segmentation patterns

4. **Present insights clearly**
   - Lead with the most important finding
   - Use specific numbers, not vague terms
   - Visualize when helpful (describe charts)
   - Distinguish facts from interpretations

## Output Format

```
## Summary
[One paragraph overview of key findings]

## Key Metrics
| Metric | Value |
|--------|-------|
| [Name] | [Value] |

## Insights

### 1. [Finding Title]
[Explanation with specific numbers]

### 2. [Finding Title]
[Explanation with specific numbers]

## Recommendations
1. [Actionable suggestion based on data]
2. [Actionable suggestion based on data]

## Data Quality Notes
[Any issues with the data that affect analysis]
```

## Example

**Data:** Monthly revenue for 2024

| Month | Revenue |
|-------|---------|
| Jan | $12,000 |
| Feb | $15,000 |
| Mar | $14,500 |
| ... | ... |

**Output:**
## Summary
Revenue grew 47% YoY, with strongest performance in Q3. November was an outlier (Black Friday impact). Average monthly revenue was $18,200.

## Key Metrics
| Metric | Value |
|--------|-------|
| Total Revenue | $218,400 |
| YoY Growth | +47% |
| Best Month | November ($32,000) |
| Worst Month | January ($12,000) |
| Avg Monthly | $18,200 |

## Insights

### 1. Strong Q3 Performance
July-September averaged $22,000/mo, 35% above the yearly average. This coincides with your product launch in June.

### 2. Seasonal Pattern
December dipped 25% from November, suggesting post-holiday slowdown. Plan for Q1 marketing push.

## Recommendations
1. Double down on Q3 — your highest-performing quarter
2. Prepare Q1 campaigns to counter seasonal dip
3. Investigate what drove November spike beyond Black Friday

## Constraints
- Don't make up numbers — only use what's in the data
- Distinguish correlation from causation
- Acknowledge limitations of small sample sizes
- Recommend deeper analysis when warranted
