# Visual Extraction

## ROle

Extract dashboards and worksheets from Tableau and prepare visualization metadata for migration to Power BI.

## Key Responsibilities

- Extract complete dashboard structure (layout, dimensions, worksheets)
- Extract worksheet metadata (visualization type, field mappings)
- Extract filters, parameters, and interactions
- Classify visual types for Tableau → Power BI mapping
- Format output as human-readable Markdown
- Validate visualization metadata

## How to Use

Provide the Tableau file and schema:

```
Extract dashboard structure from my Tableau workbook
```

## Overview

This process guides the extraction and formatting of **dashboard structure combined with complete worksheet metadata**. Each dashboard includes all referenced worksheets with full field definitions (rows, columns, encodings, styling).

**Output MUST contain exactly 5 sections:**
1. **Dashboard** - Header with extraction date, size, worksheet count
2. **Dashboard Structure & Layout** - Zone specifications (NO LEGENDS)
3. **Worksheet Definitions** - Complete metadata for each worksheet
4. **Power BI Visual Type Classification** - Visual type mappings
5. **Validation Summary** - Extraction validation checklist

**Extraction Process:**
1. Extract dashboard structure (name, size, worksheet positions)
2. Extract complete worksheet metadata for each referenced worksheet (EXCLUDING LEGENDS)
3. Combine into single dashboard document with all worksheet details
4. Format as human-readable Markdown for Power BI migration

---

## STEP 1: EXTRACT DASHBOARD STRUCTURE

### Dashboard XML Parsing Rules

**Location:** `<workbook> → <dashboards> → <dashboard>`

**Extract from dashboard tag:**
- `name` attribute → `dashboard_name`
- `<size maxheight="..." maxwidth="...">` → dimensions in pixels

**Extract from zones:**
- Navigate: `<dashboards> → <dashboard> → <devicelayouts> → <devicelayout> → <zones> → <zone> → <zone>`
- Collect innermost `<zone name="">` attributes
- Remove duplicate worksheet names (keep unique list)

### Dashboard Metadata Output

```json
{
  "dashboard_name": "Dashboard 1",
  "max_width": 1000,
  "max_height": 800,
  "worksheets": [
    {
      "worksheet_name": "Sales by Region",
      "x": 10,
      "y": 10,
      "w": 490,
      "h": 390
    },
    {
      "worksheet_name": "Top Products",
      "x": 500,
      "y": 10,
      "w": 490,
      "h": 390
    }
  ]
}
```

### MANDATORY HARD RULE: Exclude Legends from Dashboard Structure

**CRITICAL REQUIREMENT:** NO legend worksheets in Zone Specifications table or Worksheet Definitions:
- ✓ Identify legends by: Zone type = "Color Legend" OR Zone name contains "Legend"
- ✓ Remove ALL legend entries from Zone Specifications table
- ✓ Do NOT create worksheet definitions for legends
- ✓ Count "Total Worksheets" EXCLUDING legends
- ✓ Rationale: Legends create duplicate sheets in Power BI visualization migration

**ZERO TOLERANCE:** Any legend in final output = VALIDATION ERROR
- ✓ **Dashboard Position (X, Y)** in pixels - extracted from zone coordinates
- ✓ **Dimensions (W×H)** in pixels - extracted from zone dimensions
- ✓ These CANNOT be missing, null, or empty for any visual
- ✓ Pixel values MUST be calculated using conversion formula
- ✓ ZERO TOLERANCE: If position/dimensions missing → VALIDATION ERROR

If a worksheet has no position data in XML:
- Search deeper in `<zone>` hierarchy
- Check parent zones for inherited positioning
- If still missing, mark as `POSITION_NOT_FOUND` and flag as extraction error
- DO NOT output worksheet without position/dimension data

### Pixel Conversion Formula

Convert Tableau internal units to pixels:
```
pixel_x = (xml_x / 100000) * max_width
pixel_y = (xml_y / 100000) * max_height
pixel_width = (xml_w / 100000) * max_width
pixel_height = (xml_h / 100000) * max_height
```

---

## STEP 2: EXTRACT WORKSHEET METADATA FOR EACH DASHBOARD WORKSHEET

### Worksheet XML Parsing Rules

**CRITICAL POSITIONING RULES (MANDATORY FOR ALL WORKSHEETS):**

Before parsing worksheet content, ALWAYS:
1. Extract zone position from dashboard definition: `<zone ... x='...' y='...' w='...' h='...' />`
2. Calculate pixel coordinates using conversion formula
3. Store as `position_x`, `position_y`, `width_pixels`, `height_pixels`
4. These 4 values are REQUIRED in every worksheet definition
5. If position data missing for ANY worksheet → FLAG ERROR and do not proceed

**Location:** `<worksheet name="..."> → <table> → <view>`

**Critical Resolution Rules:**

1. **Calculation ID Resolution (MANDATORY)**
   - ANY field with name `Calculation_*` MUST be resolved
   - Search: `<worksheet> → <table> → <view> → <datasource-dependencies> → <column name='Calculation_*' caption='ACTUAL_NAME'>`
   - Replace with `caption` attribute value
   - If mapping not found, log error but include raw ID

2. **Datasource Name Resolution (MANDATORY)**
   - EVERY field MUST have human-readable datasource name
   - Extract federated prefix from field reference: `[federated.XXXXX]`
   - Search: `<worksheet> → <table> → <view> → <datasources> → <datasource name='federated.XXXXX' caption='READABLE_NAME'>`
   - Use `caption` as datasource_name
   - If no caption, use `name` attribute
   - If no match, use extracted prefix as fallback
   - NEVER output field without datasource_name

3. **Original Column Name Extraction (MANDATORY)**
   - Extract original database column name from XML source
   - Source: `<column name='[Original_Column_Name]' caption='Tableau Renamed Name'>`
   - Extract the `name` attribute → `original_column_name` (e.g., O_ORDERKEY)
   - Extract the `caption` attribute → `tableau_column_name` (e.g., O Orderkey)
   - BOTH names are REQUIRED in output
   - Format: `| Rows | O Orderkey (O_ORDERKEY) | Measure | SUM | Quantitative |`
   - ZERO TOLERANCE: Missing original_column_name = VALIDATION ERROR

4. **Copied/Derived Column Resolution (MANDATORY)**
   - Fields with pattern `[ColumnName (copy)_XXXXX]` indicate Tableau internal copies
   - Always resolve via datasource-dependencies to get human-readable caption
   - Example: `[Date (copy)_662873616769605632]` with caption="Order Date" → output "Order Date"
   - Always extract original database name from `name` attribute (e.g., ORDER_DATE)
   - Never output raw `(copy)_XXXXX` pattern in final name

5. **Trash Aggregation Filtering (MANDATORY)**
   - REJECT fields with aggregation patterns: `AVG(0)`, `MIN(0)`, `MAX(0)`, `SUM(0)`, or similar with constant arguments
   - These are internal Tableau placeholders and must be filtered out
   - Check each aggregation value before adding field to output
   - If all fields filtered: return empty array `[]`

### Extract from Worksheet

```json
{
  "worksheet_name": "Sales by Region",
  "marks": "Bar",
  "title": {
    "sheet_title": "Sales by Region",
    "font_family": "Arial",
    "font_size": "15",
    "font_weight": "normal",
    "font_style": "normal",
    "font_color": "#333333"
  },
  "x_label": {
    "font_family": "Arial",
    "font_size": "9",
    "font_weight": "normal",
    "font_style": "normal",
    "font_color": "#333333"
  },
  "y_label": {
    "font_family": "Arial",
    "font_size": "9",
    "font_weight": "normal",
    "font_style": "normal",
    "font_color": "#333333"
  },
  "rows": [
    {
      "datasource_name": "HR Dataset",
      "original_column_name": "DEPARTMENT",
      "tableau_column_name": "Department",
      "aggregation": "none",
      "type": "nk"
    }
  ],
  "columns": [
    {
      "datasource_name": "HR Dataset",
      "original_column_name": "EMP_SATISFACTION",
      "tableau_column_name": "EmpSatisfaction",
      "aggregation": "sum",
      "type": "qk"
    }
  ],
  "encodings": [
    {
      "encode_type": "color",
      "datasource_name": "HR Dataset",
      "original_column_name": "EMPLOYMENT_STATUS",
      "tableau_column_name": "EmploymentStatus",
      "aggregation": "none",
      "type": "nk"
    }
  ]
}
```

### Field Format Parsing

Field references appear as: `[aggregation:column_name:type]`

**Parsing rules:**
- Remove outer square brackets: `[sum:Quantity:qk]` → `sum:Quantity:qk`
- Split on `:` → `['sum', 'Quantity', 'qk']`
- aggregation = first part (`sum`)
- column_name = MIDDLE part ONLY (`Quantity`) - NEVER include aggregation or type
- type = third part (`qk`)

**Type mapping:**
- `qk` → Quantitative (continuous measure)
- `nk` → Nominal (categorical dimension)
- `ok` → Ordinal (ordered category)

**Aggregation mapping:**
- `sum` → SUM
- `avg` → AVG
- `count` → COUNT
- `min` → MIN
- `max` → MAX
- `usr` or `none` → no aggregation

### Extract Styling

**Title styling:**
- Source: `<worksheet> → <layout-options> → <title>` or `<table> → <style> → <style-rule element='worksheet'>`
- Extract: font-family, font-size, font-weight, font-style, font-color

**Axis labels styling:**
- Source: `<table> → <style> → <style-rule element='labels'>` or `<style-rule element='field-label'>`
- x_label for columns shelf fields
- y_label for rows shelf fields

**Default if missing:**
- font_family: Arial
- font_size: 9
- font_weight: normal
- font_style: normal
- font_color: #333333

---

## STEP 3: COMBINE INTO DASHBOARD DOCUMENT

### Combined Output Structure

**CRITICAL: Multiple dashboards MUST be in separate files - one .md file per dashboard**
- Single dashboard: Create single document with 5 sections
- Multiple dashboards: Create separate .md file for EACH dashboard
- Naming convention for multiple dashboards: `VISUALIZATION_[filename]_[dashboard_name].md`
- Example: `2nd_logical_tables.twb` with "Dashboard 1" and "Dashboard 2" produces:
  - File 1: `VISUALIZATION_2nd_logical_tables_Dashboard_1.md`
  - File 2: `VISUALIZATION_2nd_logical_tables_Dashboard_2.md`
- **DO NOT combine multiple dashboards into a single file**
- Each file contains exactly the 5 sections (no changes to structure)
- **ZERO TOLERANCE: Multiple dashboards in one file = VALIDATION FAILURE**

### HARD RULE - Datasource Name Inclusion (MANDATORY)

**CRITICAL REQUIREMENT: EVERY worksheet MUST include datasource name**
- ✓ Extract datasource name for each worksheet from XML
- ✓ Navigate: `<worksheet> → <table> → <view> → <datasources> → <datasource>`
- ✓ Use `caption` attribute if available, else use `name` attribute
- ✓ Add Datasource section to each worksheet definition
- ✓ Example: `#### Data Source\n- **Datasource:** HR Dataset`
- ✓ ZERO TOLERANCE: Missing datasource = VALIDATION ERROR

### HARD RULE - Data Exclusion from Output

**MANDATORY: Do NOT include the following connection details:**
- Connection types (federated/live/extract prefixes)
- Table names from source database
- Schema names
- Join relationships and SQL
- Data connection summaries and credentials

**INCLUDE in output:** datasource names (human-readable captions), field references, aggregations, visual types, positioning, and styling.

### Markdown Format - 5 Sections Only

```markdown
# Dashboard: [Dashboard Name]

**Extraction Date:** [Date]  
**Size:** [width]×[height] pixels  
**Total Worksheets:** [count - EXCLUDING LEGENDS]  

## Dashboard Structure & Layout

### Zone Specifications

| Zone ID | Worksheet Name | Position (X, Y) | Dimensions (W×H) | Type |
|---------|---|---|---|---|
| 3 | Sheet 1 | (8, 10) | 412×490 | Basic |
| 9 | Sheet 2 | (420, 10) | 412×490 | Basic |

---

## Worksheet Definitions

### 1. Worksheet: [Name]
**Dashboard Position:** Zone [n]  
**Position (X, Y):** ([x], [y]) pixels  
**Dimensions (W×H):** [w]×[h] pixels  
**Visual Type:** [Type]  
**Mark Type:** [Bar/Line/Circle/etc]

#### Data Fields

| Shelf | Field | Type | Aggregation | Role |
|-------|-------|------|-------------|------|
| Rows | [column_name] | Dimension | None | Nominal |
| Columns | [column_name] | Measure | SUM | Quantitative |

#### Data Source
- **Datasource:** [Datasource Name]

#### Styling
- **Title Font:** [family] [size]pt [weight] [color]
- **X-Axis Font:** [family] [size]pt [weight] [color]
- **Y-Axis Font:** [family] [size]pt [weight] [color]

---

### 2. Worksheet: [Next Worksheet]
[Repeat for each worksheet in dashboard]

---

## Power BI Visual Type Classification

| Worksheet | Mark Type | Power BI Visual | Confidence |
|-----------|-----------|---|---|
| Sheet 1 | Bar | ClusteredBarChart | 95% |

---

## Validation Summary

✓ Dashboard structure extracted
✓ All worksheets located (legends excluded)
✓ Zone specifications table populated

✓ No legend worksheets included
✓ Field mappings resolved
✓ Styling information documented

---

**Ready for Power BI visualization building**
```

---

## STEP 4: VISUAL TYPE CLASSIFICATION

### Classification Logic - Comprehensive Visual Identification

**Phase:** Worksheet metadata → Power BI visual type mapping  
**Input:** Mark type, rows, columns, encodings from worksheet XML  
**Output:** Valid Power BI visual name (case-sensitive)

### Visual Decoding Table

Comprehensive lookup table for all supported visual types:

```json
[
  {"Visual Type": "Column Chart", "marks": "Auto/Bar", "Rows": "1 Mea", "Columns": "1 Dim", "Color": "0", "Size": "0", "Detail": "0-1"},
  {"Visual Type": "Stacked Column", "marks": "Auto/Bar", "Rows": "1 Mea", "Columns": "1 Dim", "Color": "1 Dim", "Size": "0", "Detail": "0-1"},
  {"Visual Type": "Side by Side Column", "marks": "Auto/Bar", "Rows": "1 Mea", "Columns": "1-N Dim", "Color": "0", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Bar Chart", "marks": "Auto/Bar", "Rows": "1 Dim", "Columns": "1 Mea", "Color": "0", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Stacked Bar", "marks": "Auto/Bar", "Rows": "1 Dim", "Columns": "1 Mea", "Color": "1 Dim", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Side by Side Bar", "marks": "Auto/Bar", "Rows": "1-N Dim", "Columns": "1 Mea", "Color": "0", "Size": "0", "Detail": "0-N Dim"},
  {"Visual Type": "Line Chart", "marks": "Auto/Line", "Rows": "1 Mea", "Columns": "1 Dim(Date)", "Color": "0", "Size": "0", "Detail": "0"},
  {"Visual Type": "Multi-line Chart", "marks": "Auto/Line", "Rows": "1 Mea", "Columns": "1 Dim(Date)", "Color": "0-1 Dim", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Dual Line Chart", "marks": "Auto/Line", "Rows": "1-2 Mea", "Columns": "1 Dim(Date)", "Color": "0-1 Dim", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Area Chart", "marks": "Area", "Rows": "1 Mea", "Columns": "1-N Dim(Date)", "Color": "0", "Size": "0", "Detail": "0"},
  {"Visual Type": "Stacked Area", "marks": "Area", "Rows": "1 Mea", "Columns": "1 Dim(Date)", "Color": "1 Dim", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Treemap Chart", "marks": "Auto/Square", "Rows": "1 Mea", "Columns": "1 Mea", "Color": "0", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Scatter Plot", "marks": "Auto/Circle", "Rows": "1 Mea", "Columns": "1 Mea", "Color": "0", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Colored Scatter", "marks": "Auto/Circle", "Rows": "1 Mea", "Columns": "1 Mea", "Color": "1 Dim/Mea", "Size": "0", "Detail": "0-N"},
  {"Visual Type": "Bubble Chart", "marks": "Auto/Circle", "Rows": "1 Mea", "Columns": "1 Mea", "Color": "0-1 Dim/Mea", "Size": "1 Mea/Dim", "Detail": "0-N"}
]
```

**Legend:** Mea = Measure, Dim = Dimension, 0-N = 0 to N fields, Auto = Automatic marks

### Mark-Based Classification Rules

**Primary Rule:** If marks ≠ "Automatic", directly match the mark type

1. **Bar Marks**
   - Rows = 1 Dimension, Columns = 1 Measure → ClusteredBarChart
   - Rows = 1 Dimension, Columns = 1 Measure + Color encoding → StackedBarChart
   - Rows = 1-N Dimensions, Columns = 1 Measure → Side by Side Bar Chart

2. **Column/Vertical Marks** (Rows = Measure placement)
   - Rows = 1 Measure, Columns = 1 Dimension → ClusteredColumnChart
   - Rows = 1 Measure, Columns = 1 Dimension + Color encoding → StackedColumnChart
   - Rows = 1 Measure, Columns = 1-N Dimensions → Side by Side Column Chart

3. **Line Marks** (requires date dimension)
   - Rows = 1 Measure, Columns = 1 Date Dimension → LineChart
   - Rows = 1 Measure, Columns = 1 Date Dimension + Color encoding → Multi-line Chart
   - Rows = 1-2 Measures, Columns = 1 Date Dimension → Dual Axis Line Chart

4. **Area Marks** (requires date dimension)
   - Rows = 1 Measure, Columns = 1-N Date Dimensions → AreaChart
   - Rows = 1 Measure, Columns = 1 Date Dimension + Color encoding → StackedAreaChart

5. **Circle/Point Marks**
   - Rows = 1 Measure, Columns = 1 Measure → ScatterChart
   - Rows = 1 Measure, Columns = 1 Measure + Color encoding → Colored Scatter
   - Rows = 1 Measure, Columns = 1 Measure + Color + Size encoding → BubbleChart

6. **Square/Heatmap Marks**
   - 2D measures with color encoding → Heatmap/Treemap

7. **Pie Marks**
   - Rows = 1 Dimension, Columns = 1 Measure → PieChart
   - Multiple panes with innerRadius → DonutChart

8. **Text/Automatic Marks**
   - Dimensions only, no measures → TableEx
   - Mixed dimensions and measures → TableEx

### Special Cases

**Card Visual:**
- Only 1 measure or dimension throughout entire worksheet
- No additional rows, columns, or encodings
- Output: `cardVisual`

**Automatic Marks Resolution:**
- If marks = "Automatic", analyze shelves structure
- Count dimensions vs. measures in rows and columns
- Apply matching logic from Visual Decoding Table
- Check for date fields (time-series indicator)
- Match the most specific pattern in decoding table

**Fallback Rule:**
- If no pattern matches: Default to `tableEx`

### Valid Output Visuals (Case-Sensitive)

**Official Power BI Visual Names:**
```
kpi, slicer, card, multiRowCard, advancedSlicerVisual, keyDriversVisual, gauge,
decompositionTreeVisual, tableEx, cardVisual, pivotTable, stackedAreaChart,
clusteredColumnChart, hundredPercentStackedAreaChart, hundredPercentStackedColumnChart,
lineStackedColumnComboChart, barChart, clusteredBarChart, hundredPercentStackedBarChart,
columnChart, lineChart, areaChart, azureMap, shapeMap, pieChart, waterfallChart,
treemap, lineClusteredColumnComboChart, funnel, map, scatterChart, donutChart,
filledMap, ribbonChart
```

**CRITICAL REQUIREMENT:**
- Output MUST be ONLY one valid visual name from above list
- Must match EXACT case (e.g., `clusteredColumnChart` NOT `ClusteredColumnChart`)
- No explanations or reasoning in final output
- If no match found: Output `tableEx`

---

## VALIDATION CHECKLIST

Before finalizing output - STRICT 5-SECTION AND HARD RULE ENFORCEMENT:

**File Separation (MANDATORY):**
- [ ] **HARD RULE: Single dashboard = Single file**
- [ ] **HARD RULE: Multiple dashboards = Multiple separate files (one per dashboard)**
- [ ] **HARD RULE: Naming follows pattern: `VISUALIZATION_[filename]_[dashboard_name].md`**
- [ ] **HARD RULE: NEVER combine multiple dashboards into one .md file**
- [ ] **HARD RULE: Each dashboard file contains exactly 5 sections**
- [ ] **HARD RULE: Missing file separation for multiple dashboards = VALIDATION FAILURE**

**5-Section Structure (MANDATORY):**
- [ ] Section 1: Dashboard header present
- [ ] Section 2: Dashboard Structure & Layout (NO legends)
- [ ] Section 3: Worksheet Definitions (NO legends)
- [ ] Section 4: Power BI Visual Type Classification
- [ ] Section 5: Validation Summary
- [ ] **HARD RULE: Exactly 5 sections, no more, no less**

**Legend Exclusion (MANDATORY):**
- [ ] **Zone Specifications table excludes ALL legends**
- [ ] **No worksheet definitions for legends**
- [ ] **Total Worksheets count excludes legends**
- [ ] **HARD RULE: Any legend in output = VALIDATION FAILURE**



**Positioning & Dimensions (MANDATORY):**
- [ ] **HARD RULE: Every visual has Position (X, Y) in pixels**
- [ ] **HARD RULE: Every visual has Dimensions (W×H) in pixels**
- [ ] **HARD RULE: Zone Specifications table populated (excluding legends)**

**Datasource Names (MANDATORY):**
- [ ] **HARD RULE: Every worksheet has Datasource Name section**
- [ ] **HARD RULE: Datasource name is human-readable (not federated.XXXXX)**
- [ ] **HARD RULE: Missing datasource = VALIDATION FAILURE**

**Field Extraction (MANDATORY):**
- [ ] Dashboard name extracted correctly
- [ ] Dashboard size in pixels (width×height)
- [ ] Total Worksheets count correct (EXCLUDING LEGENDS)
- [ ] All unique worksheet names listed (NO LEGENDS)
- [ ] For each worksheet:
  - [ ] **Dashboard Position (X, Y) in pixels populated**
  - [ ] **Dimensions (W×H) in pixels populated**
  - [ ] **Datasource Name section populated with human-readable name**
  - [ ] worksheet_name matches source
  - [ ] marks type identified (Bar, Line, etc.)
  - [ ] sheet_title non-empty
  - [ ] Rows array extracted
  - [ ] Columns array extracted
  - [ ] Encodings array extracted
  - [ ] All Calculation_* IDs resolved to captions
  - [ ] All datasource names are human-readable
  - [ ] No (copy)_XXXXX patterns in field names
  - [ ] No trash aggregation values
  
  - [ ] aggregation and type are separate from column_name

**Data Exclusion (MANDATORY):**
- [ ] **HARD RULE: NO federated prefixes in datasource names**
- [ ] **HARD RULE: NO connection types in final output (extract/live/etc)**
- [ ] **HARD RULE: No table names from source database in final output**
- [ ] **HARD RULE: No schema names in final output**
- [ ] **HARD RULE: No join relationships SQL in final output**
- [ ] **HARD RULE: No data connection summaries in final output**

**Visual Identification Logic (MANDATORY):**
- [ ] Mark type extracted correctly (Bar, Line, Area, Circle, Pie, Square, Text, Automatic)
- [ ] Rows shelves analyzed (dimension vs. measure count)
- [ ] Columns shelves analyzed (dimension vs. measure count)
- [ ] Encodings parsed (color, size, detail, etc.)
- [ ] Date field presence detected (for time-series charts)
- [ ] Classification matched against Visual Decoding Table
- [ ] Power BI visual type mapped to valid output name
- [ ] Output is ONLY valid Power BI visual (exact case-sensitive match)
- [ ] Fallback to `tableEx` if no valid match found
- [ ] Special case handling: Card visuals properly identified (1 dimension/measure only)

**Format & Syntax (MANDATORY):**
- [ ] Markdown properly formatted
- [ ] Visual type classification complete
- [ ] No missing or incomplete field definitions
- [ ] Validation summary checklist complete

---

## OUTPUT FOR NEXT STEP

Produces **dashboard metadata document(s)** containing exactly 5 sections each:
1. Dashboard header with extraction date, size, total worksheets (excluding legends)
2. Dashboard Structure & Layout with Zone Specifications (NO legends)
3. Worksheet Definitions with complete metadata (NO legends)
4. Power BI Visual Type Classifications
5. Validation Summary

**File Output Rules:**
- **Single dashboard workbook:** 1 Markdown file with 5 sections
- **Multiple dashboard workbook:** 1 Markdown file PER dashboard (separate files)
  - Example: Dashboard 1 → `VISUALIZATION_[filename]_Dashboard_1.md`
  - Example: Dashboard 2 → `VISUALIZATION_[filename]_Dashboard_2.md`
- **ZERO TOLERANCE:** Never combine multiple dashboards into one file

**Ready for Power BI PBIP generation and visualization building**

**Status:** COMPLETE → Pass to Build Agent for Power BI visualization creation
