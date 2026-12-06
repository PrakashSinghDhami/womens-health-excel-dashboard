# Women's Health Access Dashboard (Excel)

**Goal:** Compare India's states/UTs on women's health and empowerment indicators and find where access to menstrual hygiene is lowest.

**Dataset:** NFHS-5 (2019-21) State & UT Fact Sheets, Ministry of Health and Family Welfare / IIPS (official). "Total" column used.

**Tools:** Excel (INDEX-MATCH, VLOOKUP, RANK, AVERAGEIFS, CORREL, IF flags, charts, PivotTables, Slicers)

## Key findings
- Simple average of states/UTs for hygienic period protection (women 15-24) is **83.8%**; India's official overall figure is 77.3% (population-weighted, so it differs)
- Highest: **Puducherry (99.1%)**. Lowest: **Bihar (58.8%)**, then Madhya Pradesh (60.5%) and Meghalaya (64.9%)
- **9 states/UTs** are more than 10 points below average: Bihar, Madhya Pradesh, Meghalaya, Gujarat, Assam, Chhattisgarh, Tripura, Uttar Pradesh, Jammu & Kashmir
- By region: **South 93.6%**, North 88.3%, West 85.2%, North-East 78.9%, East 74.5%, **Central 67.3%**
- Schooling and hygiene use have a strong positive correlation (**r = 0.75**; correlation, not proof of cause)

![By region](images/01_region_hygiene.png)
![Schooling vs hygiene](images/02_schooling_vs_hygiene.png)
![Flagged states](images/03_flagged_states.png)

## Recommendations
1. Prioritise awareness and low-cost sanitary product access in the 9 flagged states
2. Pair menstrual health programmes with girls' schooling, given the strong link with education
3. Use mobile phones (reach is above 50% in most states) for health messaging

## Files
| File | What it is |
|---|---|
| `Womens_Health_Dashboard_FILLED.xlsx` | Completed workbook: Raw_Data, Clean_Data (formulas), Dashboard, Region_Map, Notes |
| `Womens_Health_Dashboard_TEMPLATE.xlsx` | Blank template of the same workbook |
| `nfhs_state_values.csv` | The 36 x 6 values extracted from the fact sheets |

## What is built into the workbook
- `INDEX/MATCH` and `VLOOKUP` to map each state to its region
- `RANK` for state ranking, gap vs average, and an IF flag "Needs attention" (threshold cell `Clean_Data!N2`)
- `AVERAGEIFS` for region averages and `CORREL` for schooling vs hygiene
- Dashboard sheet with KPI cells and 2 charts

## Add PivotTables + Slicers (do this in Excel, ~20 minutes)
1. Click any cell in `Clean_Data` > Insert > PivotTable > New Worksheet
2. **Pivot 1:** Rows = Region, Values = Average of hygiene column
3. **Pivot 2:** Rows = Flag, Values = Count of State, Filter = Region
4. **Pivot 3:** Rows = State, Values = hygiene (sort largest to smallest); use a "Top 10" filter for top / bottom states
5. Click a pivot > PivotTable Analyze > Insert Slicer > pick `Region`; connect it to all pivots (Report Connections)
6. Save the file, add a screenshot of the finished Dashboard sheet to `images/` and to this README

## Data notes
- Indicators used: women 15-24 using hygienic methods during menstruation; all women 15-49 anaemic; institutional births; women with 10+ years schooling; women with a bank account they use; women with a mobile phone they use
- "National average" in the dashboard is the simple average of states/UTs, not weighted by population
- 'NCT Delhi' in the PDF is written as 'Delhi'
