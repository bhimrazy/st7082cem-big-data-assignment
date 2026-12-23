# Tableau chart guide: HMDA workbooks

How each sheet in `mortgage-data-exploration.twbx` and `mortgage-model-results.twbx` is built, so you can rebuild it by hand, check it, and improve it. The pictures come from Tableau Public 2026.3.

## Contents

1. [Before you start](#before-you-start)
2. [The denial rate field](#the-denial-rate-field)
3. [Denial rate by state (map)](#1-denial-rate-by-state-map)
4. [Denial rate by county (map)](#2-denial-rate-by-county-map)
5. [Denial rate by a feature (bar charts)](#3-denial-rate-by-a-feature-bar-charts)
6. [Denial rate by debt-to-income ratio](#4-denial-rate-by-debt-to-income-ratio)
7. [Missing values by outcome](#5-missing-values-by-outcome)
8. [Population funnel](#6-population-funnel)
9. [Lender denial rates (histogram)](#lender-denial-rates-histogram)
10. [Denial reasons](#denial-reasons)
11. [Headline numbers](#headline-numbers)
12. [Exploration overview dashboard](#exploration-overview-dashboard)
13. [Colours](#colours)
14. [Finishing touches that apply to every sheet](#finishing-touches-that-apply-to-every-sheet)
15. [Model results workbook](#model-results-workbook)

## Before you start

### The data files

Notebook `03-explore-and-export.ipynb` writes small summary tables to `outputs/03-explore/`. Spark does the heavy work on 13.5 million rows; Tableau only draws the results.

| File | One row per | Columns used |
|---|---|---|
| `denial-rate-by-state.csv` | state or territory | `state`, `applications`, `denied` |
| `denial-rate-by-county.csv` | county | `county_fips`, `state`, `applications`, `denied` |
| `denial-rate-by-factor.csv` | level of a feature | `factor`, `level`, `level_order`, `applications`, `denied` |
| `denial-rate-by-dti-and-purpose.csv` | DTI level and loan purpose | `dti_band`, `dti_order`, `loan_purpose`, `applications`, `denied` |
| `denial-rate-by-lender.csv` | lender | `lei`, `applications`, `denial_rate_pct` |
| `denial-reasons.csv` | first-listed reason | `reason`, `count`, `share_pct` |
| `missing-by-outcome.csv` | field and outcome | `field`, `outcome`, `missing_pct` |
| `population-funnel.csv` | filter step | `step`, `filter`, `rows`, `denied`, `denial_rate_pct` |

### Connecting a CSV

1. Open Tableau Public. In the **Connect** pane choose **Text file** and pick the CSV.
2. On the **Data Source** tab, check each column's type icon above the column name. `Abc` is text, `#` is a number, a globe is a geographic field. Click the icon to change it.
3. Fix the types listed for each chart below before building anything. A wrong type here causes most later problems.
4. Click **Sheet 1** at the bottom to start building.

To add another CSV to the same workbook, use **Data → New Data Source**. Each CSV becomes its own data source, and the drop-down at the top of the **Data** pane switches between them.

### Extracts

Tableau Public only saves workbooks whose data sources are **extracts**, a snapshot of the data stored in a `.hyper` file inside the `.twbx`. If saving fails with "Workbooks saved to Tableau Public must use extracts", go to the **Data Source** tab and set **Connection** (top right) to **Extract**, then save again. The workbook already uses extracts.

### Where things are on a sheet

![Tableau sheet layout](images/tableau-window.jpg)

- **Data pane** (left): fields from the current data source. Blue fields are dimensions (categories); green fields are measures (numbers that get aggregated).
- **Columns** and **Rows** shelves (top): what goes across and down.
- **Filters** shelf: limits which rows reach the chart.
- **Marks card**: mark type (Bar, Map, Line…) and the **Color**, **Size**, **Label**, **Detail** and **Tooltip** properties.
- **Sheet tabs** (bottom): right-click a tab to rename, duplicate or delete it.

## The denial rate field

Most charts show the **denial rate**. Build it once per data source as a calculated field:

1. **Analysis → Create Calculated Field…**
2. Name it `Denial rate` and enter:

   ```
   SUM([denied]) / SUM([applications])
   ```

3. Click **OK**. Right-click the new field → **Default Properties → Number Format… → Percentage**, 1 decimal place.

Why not use the `denial_rate_pct` column? Tableau would add or average it. Averaging rates gives a county with 100 applications the same weight as one with 100,000. Dividing the summed counts gives the correct rate for any grouping, including totals.

## 1. Denial rate by state (map)

![State map](images/01-state-map.png)

**Question it answers:** where are applications denied most often?

**Data:** `denial-rate-by-state.csv`. On the Data Source tab, set `state` to **Geographic Role → State/Province**.

**Build:**

1. Double-click `state` in the Data pane. Tableau adds **Longitude (generated)** to Columns, **Latitude (generated)** to Rows, and puts `state` on **Detail**.
2. Set the mark type on the Marks card to **Map** (filled shapes), not **Automatic** (dots).
3. Drag `Denial rate` to **Color**.
4. Drag `applications` to **Tooltip** so hovering shows the volume behind each rate.
5. If Tableau marks some states as unknown, use **Map → Edit Locations…** and set **Country/Region** to *United States*. The workbook does the same thing with a calculated field named `Country` that returns `"United States"`.
6. Drag `state` to **Filters**, tick `GU`, `PR`, `VI`, `AK` and `HI`, then tick **Exclude**. The three territories have few applications and stretch the colour range; Alaska and Hawaii make the map zoom out.
7. Rename the legend: right-click its title → **Edit Title…** → `Denial rate` (instead of `AGG(Denial rate)`).

**Colour:** click **Color → Edit Colors…** and pick a single-hue sequential palette (light = low, dark = high). The sheet runs from `#dbe7f5` through `#2F6DB5` to `#0b2f66`. Don't use a rainbow or red–green palette: they distort order and fail for colour-blind readers.

**Check:**

- The status bar shows **49 marks**: the 48 adjoining states and DC.
- Mississippi (30.3%) and Louisiana (30.2%) are the darkest, and Idaho is the lightest (14.2%), so the legend runs from 14.2% to 30.3%.
- The subtitle gives the two states that are not drawn: Alaska 15.6% and Hawaii 18.4%. Mention the excluded territories in the caption.

**Improve:**

- Alaska and Hawaii are filtered out because they make the map zoom out over the Pacific, which leaves the other states small. To draw them, add each as a small map of its own on a dashboard.

## 2. Denial rate by county (map)

![County map](images/02-county-map.png)

**Question it answers:** do denial rates vary within states?

**Data:** `denial-rate-by-county.csv`. On the Data Source tab:

- Set `county_fips` to **String** first. FIPS codes have leading zeros (`01001` is Autauga County, Alabama). Read as a number, `01001` becomes `1001` and won't match.
- Then set `county_fips` to **Geographic Role → County**, and `state` to **State/Province**.

**Build:**

1. Double-click `county_fips`, then set the mark type to **Map**.
2. Drag `state` to **Detail** so county names are matched within the right state.
3. Drag `Denial rate` to **Color**, and `applications` to **Tooltip**.
4. Drag `applications` to **Filters** → **Sum** → **At least** `100`.
5. Exclude the territories as on the state map: `state` to **Filters**, tick `GU`, `PR`, `VI`, `AK` and `HI`, tick **Exclude**.
6. Limit the colour range: **Color → Edit Colors… → Advanced**, tick **Start** and enter `0.1`, tick **End** and enter `0.45`. Counties outside that range take the end colours. Without it, a few counties near 68% push every other county into the pale half of the ramp. 107 of the 2,623 counties lie above 45%, and 5 below 10%.
7. Remove the outlines: **Color → Border → None**. At this scale the borders of 2,600 counties darken the map more than the data does.
8. Name the legend `Denial rate, colour limited to 10–45%`, so nobody reads the ends as the minimum and maximum.

**Why the filter:** a county with 12 applications and 6 denials shows 50%, but that rate is mostly noise. A minimum of 100 keeps 2,677 of 3,711 counties.

**Check:** **2,623 marks** and no unknown badge at the bottom right. If Tableau ever shows an unknown badge, click it to see which FIPS codes it couldn't place, and mention them in the caption rather than hiding them.

**Improve:**

- With 2,600 areas, dark rural counties grab the eye even when few people live there. Pair the map with a bar chart of the 15 highest-volume counties, or size dots by `applications` instead of filling areas.
- Use the same blue ramp as the state map, so the two maps read as one system.

## 3. Denial rate by a feature (bar charts)

Five sheets share one data source and one layout, and the debt-to-income sheet in the next section reuses it. Each sheet filters `denial-rate-by-factor.csv` to a single `factor`.

| Sheet | `factor` filter | Sort |
|---|---|---|
| Loan purpose | Loan purpose | by denial rate, highest first, `Not applicable` last |
| Lien position | Lien | by denial rate, highest first |
| Automated underwriting system | Underwriting system (AUS) | by denial rate, highest first |
| Income | Income | by `level_order` (bands in their natural order) |
| Loan-to-value ratio | Loan-to-value | by `level_order` |

| Loan purpose | Lien position |
|---|---|
| ![Loan purpose](images/03-loan-purpose.png) | ![Lien position](images/04-lien-position.png) |

| Underwriting system | Income |
|---|---|
| ![Underwriting system](images/05-underwriting-system.png) | ![Income](images/06-income.png) |

![Loan-to-value](images/07-loan-to-value.png)

**Build the first sheet (loan purpose):**

1. Drag `factor` to **Filters**, tick only **Loan purpose**, and click **OK**.
2. Drag `level` to **Rows** and `Denial rate` to **Columns**. Tableau draws horizontal bars, which work well because the labels are long.
3. Drag `Denial rate` to **Label** to print the value at the end of each bar.
4. Drag `applications` to **Tooltip**.
5. Sort: right-click `level` on Rows → **Sort…** → **Sort By: Field** → `Denial rate` → **Descending**. On the loan purpose sheet, sort by this calculated field instead, which puts the 2,227 `Not applicable` records last:

   ```
   IF MIN([level]) = "Not applicable" THEN -1 ELSE [Denial rate] END
   ```

6. Hide the `level` header: right-click it → **Hide Field Labels for Rows**. The title already says what the rows are.
7. Grey out the values that aren't a real level. Create a calculated field `Value type`:

   ```
   IF [level] = "Missing" OR [level] = "Not applicable"
   THEN "Missing or not applicable" ELSE "Reported" END
   ```

   Drag it to **Color**, then **Color → Edit Colors…**: `Reported` blue (`#2F6DB5`), `Missing or not applicable` grey (`#A7B0BA`). The colours are stored with the data source, so every sheet that uses `Value type` gets them.
8. Drop the decimals on the axis only: right-click the axis → **Format… → Axis → Numbers → Percentage**, 0 decimal places. The bar labels keep one decimal.

**Build the other four quickly:** right-click the sheet tab → **Duplicate**. Then edit the `factor` filter (right-click → **Edit Filter…**), and rename the sheet and title.

**Ordered bands need a different sort:** income and LTV bands have a natural order (`<50k`, `50-100k`, …). Sorting them by rate would scramble that order. Right-click `level` → **Sort…** → **Sort By: Field** → `level_order` → **Sum** → **Ascending**. The `level_order` column exists for exactly this. `Missing` gets the highest number, so it sits at the end.

**State the unit once:** the income title says "thousands of dollars", so the labels drop the `k` (`<50`, `50–100`, …). Use a calculated field `Level` on Rows instead of `level`, sorted the same way:

```
IF [factor] = "Income" OR [factor] = "Loan-to-value"
THEN REPLACE(REPLACE([level], "k", ""), "-", "–") ELSE [level] END
```

**Colour:** blue for every real level and grey for `Missing` or `Not applicable`. The bars already show the rate by length, so colouring them by rate as well would add nothing. The lien sheet has no missing level, so leave `Value type` off it and pick a single blue under **Color**.

**Check:**

- Loan purpose: home purchase 14.5%, cash-out refinance 31.7%.
- Lien: subordinate 30.3%, first 19.1%.
- Income: `<50` 46.6%, falling steadily to `250+` at 10.9%.
- LTV: `Missing` 45.7%, the highest bar on that sheet.

**Improve:**

- Add a reference line for the overall rate (20.6%): **Analytics** pane → drag **Reference Line** onto the chart → **Table**, **Average** of `Denial rate`. Each bar then reads as above or below average.

## 4. Denial rate by debt-to-income ratio

![Debt-to-income](images/08-debt-to-income.png)

**Data:** `denial-rate-by-dti-and-purpose.csv`, one row per DTI level and loan purpose. It adds up to the same totals as the Debt-to-income rows of `denial-rate-by-factor.csv`, and the extra column lets the chart respond to a loan purpose filter.

HMDA reports DTI in bands below 36% and from 50%, but as exact values from 36 to 49. Drawn as they are, that makes 20 bars of unequal width, so the chart groups the exact values into three bands.

**Build:**

1. Create a calculated field `Debt-to-income ratio (%)`. It uses `dti_order`, the position of the level in the file:

   ```
   IF [dti_order] <= 1 THEN "<20" ELSEIF [dti_order] <= 2 THEN "20–<30"
   ELSEIF [dti_order] <= 3 THEN "30–<36" ELSEIF [dti_order] <= 7 THEN "36–39"
   ELSEIF [dti_order] <= 12 THEN "40–44" ELSEIF [dti_order] <= 17 THEN "45–49"
   ELSEIF [dti_order] <= 18 THEN "50–60" ELSEIF [dti_order] <= 19 THEN ">60"
   ELSE "Missing" END
   ```

2. Create `Denial rate` as `SUM([denied]) / SUM([applications])`. The grouped rate is then total denials over total applications. Averaging the rates of 36, 37, 38 and 39 would be wrong, because their applications differ.
3. Drag the DTI field to **Columns** and `Denial rate` to **Rows** and **Label**. With nine short labels, vertical bars fit.
4. Sort the DTI field: **Sort… → Field → `dti_order` → Minimum → Ascending**.
5. Create `Value type` as `IF [dti_band] = "Missing" THEN "Missing or not applicable" ELSE "Reported" END` and drag it to **Color**, with the same blue and grey as before.
6. Fix the axis at 0 to 1 (0–100%), 0 decimals. Right-click the field label above the bars → **Hide Field Labels for Columns**; the title names the field and the unit.
7. Drag `loan_purpose` to **Filters**, choose **Use all**, then right-click it → **Show Filter**. Open the control's menu → **Single Value (dropdown)**.

**Check:** 20–49 stays between 12.3% and 14.1%, 50–60 is **34.3%**, >60 is **89.9%** and `Missing` is 27.7%. `<20` is higher than the middle bands (26.0%), probably because a very low DTI often comes with very low or missing income. Choose **Refinance**: 50–60 rises to 60.4%.

## 5. Missing values by outcome

![Missing by outcome](images/09-missing-by-outcome.png)

**Question it answers:** is an input missing more often for denied applications? If so, missingness carries information about the outcome.

**Data:** `missing-by-outcome.csv`. `missing_pct` is already a percentage, so 8.57 means 8.57%. To show it with a `%` sign, create a calculated field `Share missing` = `SUM([missing_pct]) / 100` and format it as **Percentage**, 1 decimal place.

**Build:**

1. Drag `field` and then `outcome` to **Rows**. Two pills give one group per field with a row for each outcome.
2. Drag `field` to **Filters**, tick `Interest rate`, `Origination charges`, `Rate spread` and `Total loan costs`, then tick **Exclude**. Lenders record these four only for loans that go ahead, so they are always empty for denials and can't be inputs. At 100% they would also flatten the six fields that matter.
3. Drag `Share missing` to **Columns** and **Label**, and `outcome` to **Color**.
4. Sort `field`: right-click → **Sort…** → **Field** → `Share missing` → **Descending**.
5. Fix the axis: right-click → **Edit Axis…** → **Fixed**, 0 to 0.25, major tick marks every 0.05. Format it with 0 decimals.

**Colour:** Approved is `#2F6DB5` and Denied `#d9480f`, a pair that stays distinct in the common forms of colour blindness. The row headers name the outcome as well, so the chart needs no legend.

**Check:** six fields, 12 bars. Loan-to-value is missing for 21.0% of denials against 6.5% of approvals. That gap is why the model gets a missing-value flag for it.

## 6. Population funnel

![Population funnel](images/10-population-funnel.png)

**Question it answers:** how did 13.5 million records become the 6.29 million applications that were modelled?

**Data:** `population-funnel.csv`. On the Data Source tab, set `step` as a number, then in the sheet right-click it → **Convert to Dimension** (and **Discrete**) so it acts as a label rather than a total. Rename `rows` to `Records remaining` (right-click → **Rename**) so the axis says what it counts, and format it with thousands separators.

**Build:**

1. Drag `step` and then `filter` to **Rows**. Ordering by `step` keeps the funnel in the order the filters were applied.
2. Drag `rows` to **Columns** and to **Label**.
3. Click **Label** and tick **Allow labels to overlap other marks**. In short rows Tableau otherwise hides the labels without a warning.
4. Show millions: right-click `rows` → **Default Properties → Number Format… → Number (Custom)**, 2 decimals, display units **Millions (M)**.
5. Fix the axis at 0 to 16,500,000 with major ticks every 2,000,000, so the last tick is 14 million and the longest bar's label still fits. Format it in millions with no decimals and title it `Records remaining (millions)`.
6. Drag `denial_rate_pct` to **Tooltip**.

**Check:** 13.54M at step 1 (13,543,606 records) and 6.29M at step 9 (6,290,866). The biggest drops are "Decided" (records that were withdrawn or incomplete) and "Not an open-end line of credit".

**Improve:**

- Hide the `step` column: right-click its header → uncheck **Show Header**. The order stays; the number disappears.
- Label each bar with the rows removed at that step, using a table calculation: `LOOKUP(SUM([rows]), -1) - SUM([rows])`. This shows the drop directly instead of making the reader subtract.
- Make the long filter names fit: drag the column border wider, or shorten names in the CSV.

## Lender denial rates (histogram)

![Denial rates of lenders](images/29-lender-distribution.png)

**Question it answers:** how much does the chance of denial depend on which lender decides?

**Data:** `denial-rate-by-lender.csv`, one row per lender.

**Build:**

1. Right-click `denial_rate_pct` → **Create → Bins…**, bin size `5`. Right-click the new field → **Convert to Continuous**, and drag it to **Columns**.
2. Drag `lei` to **Rows**, then right-click it → **Measure → Count**. Rename the axis `Lenders`.
3. Drag `applications` to **Filters**, choose **All values** (not Sum), then **At least** `100`. Sum would add up the applications of all lenders in a bar and keep every bar.
4. Fix the x-axis at 0 to 100 with ticks every 20, and title it `Denial rate (%)`.
5. Give the overall rate, 20.6%, in the subtitle. A reference line would snap to the edge of a bin and sit at 20.

**Check:** 1,978 lenders, all with 100 or more applications. The first bar (0–5%) is the tallest with 442, and the tail reaches 95–100%. This is a count of lenders, not applications: one large lender counts the same as one small one.

## Denial reasons

![Denial reasons](images/30-denial-reasons.png)

**Question it answers:** what do lenders say they denied applications for?

**Data:** `denial-reasons.csv`. Lenders may list up to four reasons; the file counts the first.

**Build:** `reason` to **Rows**, `share_pct` to **Columns** and **Label**, sorted descending, `count` to **Tooltip**. Title the axis `Share of denied applications (%)`.

**Check:** debt-to-income ratio 29.2%, credit history 26.0%, collateral 13.7%. The published data has no credit score or credit history field, so the second most common reason is one the models can't see.

## Headline numbers

A row of large numbers for the top of each dashboard: `Headline numbers` in the exploration workbook and `Best model headline numbers` in the results workbook.

**Build:**

1. In the population funnel source, create one calculated field per number, for example `Applications analysed` = `SUM(IF [step] = 9 THEN [rows] END)`, `Applications denied` from `denied` in the same way, and `Denial rate` as one divided by the other.
2. Drag **Measure Names** to **Columns** and **Measure Values** to **Text**. On the Measure Values card, keep only the fields you want, in reading order.
3. Set the mark type to **Text**. **Format → Font**: Pane 20 pt bold. **Format → Alignment**: Pane and Header centred.
4. In the results workbook, use `model-metrics.csv` with `model` filtered to `Gradient-boosted trees`, and show `pr_auc`, `roc_auc`, `recall_denied` and `precision_denied`.

**Check:** 13,543,606 published, 6,290,866 analysed, 1,295,461 denied, 20.6%. Best model: PR-AUC 0.782, ROC-AUC 0.887, recall 63.8%, precision 75.4%.

## Exploration overview dashboard

![Exploration overview](images/25-exploration-overview.png)

**What it shows:** the size of the data, then the three places where the denial rate changes most: by state, by lender and by debt-to-income.

**Build:**

1. **Dashboard → New Dashboard**. Rename the tab `Exploration overview`.
2. **Size** (left panel) → **Fixed size**, 1200 × 720. That fills a landscape A4 page, and 11 pt sheet text prints at about 8.5 pt.
3. Drag `Headline numbers` to the top, 96 pixels high.
4. Below it, drag a **Horizontal Container**, and into it two **Vertical Containers** of 580 and 620 pixels.
5. Left: `State denial rate` (300 pixels) above `Lender denial rates`. Keep the map's colour legend to its right.
6. Right: `Denial rate by DTI`. Select it, open its menu → **Filters → Loan purpose**, and drag the control above the chart. From the control's menu choose **Single Value (dropdown)**. Remove the grey/blue legend; the label `Missing` already says it.
7. Tick **Show dashboard title** and type the title.

**Interaction:** choose a loan purpose in the dropdown and the debt-to-income chart redraws for it. The other sheets come from tables without a loan purpose column, so they stay as they are.

**Check:** with **(All)**, 50–60 shows 34.3%. With **Home purchase** it shows 23.0%, and with **Refinance** 60.4%.

## Colours

The categorical colours were tested for separation under the common forms of colour blindness. One colour keeps one meaning across the workbook.

| Meaning | Colour |
|---|---|
| Gradient-boosted trees, predicted rates, every single-colour chart, Approved | `#2F6DB5` |
| Logistic regression | `#e0590c` |
| Decision tree | `#12a08a` |
| Random forest | `#7c4a03` |
| Denied | `#d9480f` |
| Missing or not applicable | `#A7B0BA` |
| Actual rates | `#1F2933` |
| Core scaling: scan and aggregate | `#1F2933` |
| Core scaling: logistic regression fit | `#B83280` |
| Reference lines, always dashed | `#9AA3AD` |
| Maps, low to high | `#dbe7f5`, `#2F6DB5`, `#0b2f66` |

## Finishing touches that apply to every sheet

- **Title:** **Worksheet → Show Title**, then double-click it to edit. Write what the chart shows ("Denial rate by state").
- **Tooltip:** click **Tooltip** on the Marks card and rewrite the default text, for example `<level>: <Denial rate> of <SUM(applications)> applications denied`.
- **Axis titles:** right-click an axis → **Edit Axis…** to rename `missing_pct` to "Missing (%)".
- **Gridlines and borders:** **Format → Lines…** and **Format → Borders…**. Keep gridlines light, or remove them where bars carry labels.
- **Consistency:** use the colours in the [table above](#colours) everywhere.
- **Labels that vanish:** if a bar has no label, click **Label** → tick **Allow labels to overlap other marks**. Tableau hides labels when rows are short.
- **Saving an image:** **Worksheet → Export → Image…** gives a clean image of the view without the Tableau interface.
- **Dashboard:** see [Exploration overview dashboard](#exploration-overview-dashboard) and [Model results overview dashboard](#model-results-overview-dashboard).

## Model results workbook

How each sheet in `mortgage-model-results.twbx` is built.

### The data files

Notebook `05-classification.ipynb` writes to `outputs/05-classification/` and notebook `06-own-model-and-scaling.ipynb` to `outputs/06-own-model-and-scaling/`.

| File | One row per | Columns used |
|---|---|---|
| `model-metrics.csv` | model or baseline | `model`, `pr_auc`, `roc_auc` |
| `threshold-curves.csv` | model and threshold | `model`, `threshold`, `recall_denied`, `precision_denied` |
| `calibration.csv` | model and probability bin | `model`, `bin`, `mean_predicted`, `actual_rate`, `applications` |
| `ablation.csv` | input group removed | `inputs`, `test_change_fold_mean`, `test_change_se` |
| `feature-importance-gbt-by-variable.csv` | input | `variable`, `importance` |
| `lr-effect-by-variable.csv` | input | `variable`, `log_odds_spread` |
| `errors-by-state.csv` | state | `state`, `denial_rate_pct`, `false_positive_rate_pct`, `applications`, `reportable` |
| `errors-by-group.csv` | applicant group | `group_type`, `group`, `mean_predicted_pct`, `denial_rate_pct`, `recall_pct`, `false_positive_rate_pct`, `reportable` |
| `errors-by-segment.csv` | loan purpose or lien | `group_type`, `group`, `recall_pct`, `reportable` |
| `learning-curve.csv` | model, training size and seed | `model`, `train_rows`, `valid_pr_auc` |
| `gradient-descent-loss.csv` | iteration | `iteration`, `loss`, `gradient_norm` |
| `gbt-validation-loss.csv` | tree depth and boosting iteration | `maxDepth`, `iteration`, `valid_loss` |
| `core-scaling.csv` | cores and workload | `cores`, `workload`, `speedup`, `seconds` |

### Two habits for these sheets

- **Readable names.** The workbook renames fields, for example `pr_auc` to `Test PR-AUC`. Right-click a field in the Data pane → **Rename**. Axis titles and legends then use the new name.
- **Numbers that label points.** `threshold`, `bin`, `train_rows`, `iteration` and `cores` mark positions along a curve; they're not quantities to add up. Right-click each → **Convert to Dimension**, and keep it **Continuous** (green) so it can form an axis or a path.

### 7. Model comparison

![Model comparison](images/11-model-comparison.png)

**Question it answers:** which model separates denied from approved applications best, and how far is each above the base rate?

**Data:** `model-metrics.csv`. The chart shows the four trained models. The file also has the base rate, drawn as a line, and the rule "DTI ≥ 50% or LTV > 100%", which is left out: a yes/no rule gives a single precision–recall point, so an area under its curve would come only from interpolation.

**Build:**

1. `model` to **Rows**, `pr_auc` to **Columns** and **Label**, `roc_auc` to **Tooltip**.
2. `model` to **Filters** and tick the four trained models only.
3. Sort `model` by `pr_auc`, **Descending**.
4. `model` to **Color**, with the colours in the [table](#colours).
5. **Analytics → Reference Line → Table**, value **Constant** `0.2058`, label **None**, dashed `#9AA3AD`. Name it in the subtitle: "Dashed line: base rate, 0.206". A label on the line would sit on top of the bars.
6. Right-click the axis → untick **Show Header**. The labels carry the values.

**Check:** four bars: 0.782, 0.744, 0.742 and 0.684. The line at 0.206 is the share of denials in the test set, because a model that gives everyone the same score has a PR-AUC equal to that share.

**Improve:**

- The gap between random forest and decision tree is small. `model-differences.csv` has the difference to the best model and its standard error; quote it in the caption rather than reading the bars.

### 8. Precision–recall curves

![Precision-recall curves](images/12-precision-recall-curves.png)

**Question it answers:** if a lender flags more applications as likely denials (higher recall), how much precision does each model give up?

**Data:** `threshold-curves.csv`, one row per model per threshold from 0.01 to 0.99. Convert `threshold` to a continuous dimension.

**Build:**

1. `recall_denied` to **Columns**, `precision_denied` to **Rows**.
2. Mark type **Line**. `model` to **Color**.
3. `threshold` to **Path**. Without it Tableau joins the points in the wrong order. Path tells it to draw each line from the lowest threshold to the highest.
4. `precision_denied` to **Filters** → **Special** → **Non-null values**. At high thresholds some models flag nobody, so precision is undefined. Without this filter Tableau shows a "nulls" badge.
5. Format both measures as percentages with no decimals. Fix both axes at 0 to 1.03 with ticks every 0.2, and title them `Precision` and `Recall`.
6. Order the legend by performance: right-click `model` on the Marks card → **Sort… → Manual**: gradient-boosted trees, random forest, decision tree, logistic regression. The first member is also drawn on top.
7. Add the base rate: **Analytics → Reference Line → Table**, value **Constant** `0.2058`, label **None**, dashed `#9AA3AD`. Explain it in the subtitle.

**Check:** every curve ends at the bottom right at 100% recall on the dashed line, because flagging everyone gives a precision equal to the base rate (20.6%). A curve that sits higher and further right is better everywhere. The area under each curve is the PR-AUC on the comparison sheet.

**Improve:**

- Mark the threshold each model actually uses. Put `threshold` on **Tooltip** so hovering shows it, or highlight the chosen threshold with a calculated field on **Size**.

### 9. Calibration

![Calibration](images/13-calibration.png)

**Question it answers:** when a model says 30%, are about 30% of those applications actually denied?

**Data:** `calibration.csv`, one row per model per bin of predicted probability. Convert `bin` to a continuous dimension.

**Build:**

1. `mean_predicted` to **Columns**, `actual_rate` to **Rows**. Right-click each → **Measure → Average**. There is one row per point, so averaging doesn't change the values, and the diagonal below needs it.
2. Mark type **Line**, `model` to **Color**, `bin` to **Path**, `applications` to **Tooltip**. Show the points: **Color → Markers** → all points. Sort `model` as on the precision–recall sheet.
3. Add the diagonal. Tableau has no diagonal reference line, so plot the predicted value against itself: create a calculated field `Perfect calibration` = `[mean_predicted]`, drag it to **Rows** to the right of `actual_rate`, and set it to **Average**.
4. On its own Marks card remove `model` from **Color** and keep `bin` on **Path**. Set the colour to `#9AA3AD` and **Path → Line pattern** to dashed.
5. Right-click the `Perfect calibration` pill → **Dual Axis**, then right-click the right-hand axis → **Synchronize Axis**, and untick **Show Header**. The second axis is drawn over the first, so the dashed line stays visible.
6. Fix both axes at 0 to 1.03 with ticks every 0.2, formatted without decimals. Title them `Predicted chance of denial` and `Actual denial rate`.

**Check:** the dashed line runs from corner to corner. Points above it mean the model under-predicts denials in that range; points below mean it over-predicts. The random forest lies furthest above it. Curves get noisy at the top end, where bins hold few applications. Hover to see how many.

### 10. Ablation

![Ablation](images/14-ablation.png)

**Question it answers:** how much does the gradient-boosted tree model lose when one group of inputs is taken away?

**Data:** `ablation.csv`. `test_change_fold_mean` is the average change in test PR-AUC across the evaluation folds; `test_change_se` is its standard error. The `All inputs` row is the reference, so its change is empty. One row removes two groups at once, the missing-value signal and the process fields, to show how much they carry together.

**Build:**

1. Name what was removed: right-click `inputs` → **Aliases…**, for example "No state" → "State". The workbook does this with a calculated field `Inputs removed`.
2. `Inputs removed` to **Rows**, `test_change_fold_mean` to **Columns** and **Label**, `test_change_se` to **Tooltip**.
3. `inputs` to **Filters**, tick `All inputs`, then tick **Exclude**.
4. Sort by `test_change_fold_mean` **Ascending**, so the largest loss is at the top.
5. Number format with **4 decimals**. With 3, the tract minority share would print as 0.000.
6. Fix the axis at −0.096 to 0.003, which leaves room for the longest bar's label and a small margin right of zero. Then right-click the axis → untick **Show Header**; the labels carry the values.

**Check:** five bars: −0.0661, −0.0275, −0.0263, −0.0008 and −0.0002. Removing both groups costs more than the two losses added together (−0.0538), because each group partly stands in for the other. A change smaller than about two standard errors is not clearly different from zero, which is the case for the tract minority share.

### 11. Most important inputs (gradient-boosted trees)

![GBT importance](images/15-gbt-importance.png)

**Question it answers:** which inputs does the tree model split on most?

**Data:** `feature-importance-gbt-by-variable.csv`. Importances sum to 1 across all inputs, so format `importance` as a percentage. One-hot levels and the seven census tract fields are already summed into one row each.

**Build:**

1. Give the inputs plain names: right-click `variable` → **Aliases…**, for example `dti_value` → "Debt-to-income ratio" and `aus_1` → "Underwriting system". The workbook uses a calculated field `Input` for this.
2. `Input` to **Rows**, `importance` to **Columns** and **Label**. Sort by `importance` descending. Format the axis with 0 decimals.
3. Top 15: drag `variable` to **Filters** → **Top** tab → **By field** → **Top 15** by `importance` (**Sum**).

**Check:** 15 bars, largest first. Debt-to-income ratio leads with 19.7%, then state with 14.8%.

**Improve:**

- Importance favours inputs with many split points (state, continuous amounts) and splits credit between related inputs. Say so in the caption, and use the ablation sheet as the stronger evidence.

### 12. Logistic regression effects

![Logistic regression effects](images/16-lr-effects.png)

**Question it answers:** which inputs move the logistic regression's prediction most from one application to the next?

**Data:** `lr-effect-by-variable.csv`. `log_odds_spread` is the standard deviation, across applications, of that input's term in the log-odds. For a category, it's the spread of its level coefficients weighted by how common each level is. For a number, it's the coefficient times the number's standard deviation. A bigger value means the input pushes predictions further apart.

**Build:** as for the importance sheet, with the same plain names, `log_odds_spread` instead of `importance`, 2 decimal places, and a Top 15 filter by `log_odds_spread`.

**Check:** 15 bars, largest first. Compare the ranking with the tree importance; the scales are different and can't be compared directly.

**Improve:**

- A spread of 1 means the input typically shifts the odds of denial by a factor of about e ≈ 2.7. Put that sentence in the caption so the unit is clear.

### 13. False positive rate by state

![False positive rate by state](images/17-false-positive-rate-by-state.png)

**Question it answers:** in which states does the model wrongly flag approved applications most often?

**Data:** `errors-by-state.csv`. `false_positive_rate_pct` is the share of approved applications the model flagged as likely denials, already in percent. `reportable` is `True` when a state has at least 100 denials and 100 approvals in the test set.

**Build:** as for the state denial-rate map (section 1):

1. Set `state` to **Geographic Role → State/Province**, double-click it, and set the mark type to **Map**.
2. Add the `Country` calculated field (`"United States"`) to **Detail** so every state is placed.
3. `false_positive_rate_pct` to **Color**, with the same light-to-dark blue ramp. `applications` to **Tooltip**.
4. `reportable` to **Filters** → tick **True** only.
5. Rename the legend from `SUM(False positive rate (%))` to `False positive rate (%)`: right-click its title → **Edit Title…**.

**Check:** 49 marks: the 48 adjoining states and DC. Also exclude `missing`, `GU`, `PR`, `VI`, `AK` and `HI` with a filter on `state`, as on the denial-rate map.

**Improve:**

- To see how closely false alarms follow the denial rate, use the [scatter of the two](#20-false-positive-rate-against-denial-rate).

### 14. Errors by applicant group

| Recall | False positive rate |
|---|---|
| ![Recall by group](images/18-recall-by-group.png) | ![False positive rate by group](images/19-false-positive-rate-by-group.png) |

**Question it answers:** does the model catch denials (recall) and raise false alarms (false positive rate) at similar rates for different groups of applicants?

**Data:** `errors-by-group.csv`. One row per group within `group_type` (Race, Ethnicity, Sex, Age). Both measures are already in percent.

**Give each group its own label first.** `Joint` is a value of race, ethnicity and sex. Tableau treats it as one member and sorts it by the sum of all three rows, so it lands in the wrong place in each. This calculated field, `Applicant group`, gives each its own name and shortens the longest ones:

```
IF [group] = "Joint" THEN
  CASE [group_type] WHEN "Race" THEN "Joint, race differs"
  WHEN "Ethnicity" THEN "Joint, ethnicity differs"
  WHEN "Sex" THEN "Joint, female and male" END
ELSE CASE [group]
  WHEN "Native Hawaiian or Other Pacific Islander" THEN "Native Hawaiian/Pacific Islander"
  WHEN "American Indian or Alaska Native" THEN "American Indian/Alaska Native"
  ELSE [group] END
END
```

**Build the recall sheet:**

1. `group_type` and then `Applicant group` to **Rows**. Sort `group_type` manually: Race, Ethnicity, Sex, Age.
2. `recall_pct` to **Columns** and **Label**, `applications` to **Tooltip**. Click **Label** → tick **Allow labels to overlap other marks**.
3. `reportable` to **Filters** → **True** only. Small groups give rates that swing by chance.
4. Sort `Applicant group` by a calculated field, ascending. It keeps age bands in their natural order and puts the other groups highest first:

   ```
   IF MIN([group_type]) = "Age" THEN
     CASE MIN([group]) WHEN "<25" THEN 1 WHEN "25-34" THEN 2 WHEN "35-44" THEN 3
     WHEN "45-54" THEN 4 WHEN "55-64" THEN 5 WHEN "65-74" THEN 6 WHEN ">74" THEN 7 END
   ELSE -SUM([recall_pct]) END
   ```

5. Drag the header borders in until the longest label just fits. Format the axis with 0 decimals.

**Build the false positive rate sheet:** duplicate the sheet and swap `recall_pct` for `false_positive_rate_pct` on Columns, Label and in the sort field.

**Check:** 23 rows: eight Race, four Ethnicity, four Sex and seven Age. Within race, recall falls from 71.6 (American Indian/Alaska Native) to 58.8 (Asian), with `Joint, race differs` second from last at 60.3. The two `Free Form Text Only` groups fail the reportable rule; say so in the report rather than drawing them.

**Improve:**

- Show uncertainty: the file has Wilson intervals (`recall_low`, `recall_high`, `fpr_low`, `fpr_high`). Put them in the tooltip.

### 15. Recall by loan purpose

![Recall by loan purpose](images/20-recall-by-loan-purpose.png)

**Question it answers:** for which kinds of loan does the model find the most denials?

**Data:** `errors-by-segment.csv`, filtered to `group_type` = **Loan purpose** and `reportable` = **True**.

**Why recall and not PR-AUC:** PR-AUC rises with the share of denials, so a purpose with many denials scores higher even when the model is no better there. Recall is the share of actual denials the model finds.

**Build:** `group` to **Rows**, `recall_pct` to **Columns** and **Label**, sorted descending, `applications` to **Tooltip**. Add `group` to **Filters** and exclude `Not applicable`, which has only 455 applications in the test set. Format the axis with 0 decimals.

**Check:** five bars, from other purpose at 74.1 down to refinance at 51.4.

### 16. Learning curve

![Learning curve](images/21-learning-curve.png)

**Question it answers:** would more training data help each model?

**Data:** `learning-curve.csv`. Some training sizes are fitted with several random seeds, so there can be more than one row per model and size. Convert `train_rows` and `seed` to dimensions.

**Build:**

1. `train_rows` to **Columns** (continuous), `valid_pr_auc` to **Rows**.
2. Mark type **Line**, `model` to **Color**, `seed` to **Detail**, and **Color → Markers** to show every point. Each seed is its own line, so the spread between seeds stays visible.
3. Right-click the x-axis → **Edit Axis…** → **Logarithmic**, fixed from 30,000 to 8,000,000, titled `Training rows (thousands, log scale)`. Format its numbers in thousands without a suffix. Short tick labels leave room for more ticks.
4. Fix the y-axis at 0.65 to 0.80 with ticks every 0.05. Say in the caption that it doesn't start at zero.
5. Name each line at its last point. Create a calculated field and drag it to **Label**, aligned left and top:

   ```
   MIN(IF [train_rows] = {FIXED [model] : MAX([train_rows])} THEN [model] END)
   ```

   With the names on the lines, the chart needs no legend.

**Check:** boosted trees rise from about 0.707 with 48,000 rows to 0.783 with 1.2 million and are still rising, so more data would still help. Logistic regression stays between 0.682 and 0.685.

### 17. Gradient descent convergence

![Gradient descent](images/22-gradient-descent.png)

**Question it answers:** does the hand-written gradient descent in notebook 06 converge, and how fast?

**Data:** `gradient-descent-loss.csv`. Convert `iteration` to a continuous dimension.

**Build:** `iteration` to **Columns**, `loss` to **Rows**, mark type **Line**, `gradient_norm` to **Tooltip**. Set the x-axis to **Logarithmic** so the fast early drop gets room.

**Check:** the first loss is 0.6931 = ln 2, the loss of a model that predicts 50% for everyone (all weights start at zero). The last value should match the MLlib objective in `gradient-descent-vs-mllib.csv` to about four decimals.

**Improve:**

- Right-click the y-axis → **Edit Axis…** → untick **Include zero**, so the flat part is not squeezed into a thin band.
- Plot `gradient_norm` on a log y-axis on a second sheet. It shows convergence more clearly than the loss, which stops changing visibly after about 20 iterations.

### 18. Core scaling

![Core scaling](images/23-core-scaling.png)

**Question it answers:** how much faster do two Spark jobs run with 2 and 4 cores instead of 1?

**Data:** `core-scaling.csv`. `speedup` is the 1-core time divided by the n-core time. Convert `cores` to a continuous dimension.

**The axes:** on a base-2 scale, 1, 2 and 4 are equally spaced and the ideal speed-up is a straight line. Tableau only has a base-10 log axis, so plot the position on a base-2 scale and let the number format print the real value. The positions of 1, 2 and 4 are −1, 0 and 1, and a custom format has one part each for positive, negative and zero numbers.

**Build:**

1. Create three calculated fields: `Cores position` = `LOG([cores], 2) - 1` (convert it to a continuous dimension), `Speed-up position` = `LOG([speedup], 2) - 1`, and `Ideal position` = `LOG([cores], 2) - 1` (a measure).
2. `Cores position` to **Columns**, `Speed-up position` to **Rows**, mark type **Line**, `workload` to **Color**, markers on. `speedup` and `seconds` to **Tooltip**.
3. For both axes: **Edit Axis…** → **Tick Marks** → **Fixed**, origin 0, interval 1. Then **Format… → Axis → Numbers → Custom** and enter `"4";"1";"2"`. Only 1, 2 and 4 appear.
4. Add the ideal line: `Ideal position` to **Rows** as an **Average**, **Dual Axis**, **Synchronize Axis**, no header. On its Marks card remove `workload`, and set the colour to `#9AA3AD` with a dashed line pattern.
5. Label the end points only: drag `IF [cores] = {FIXED : MAX([cores])} THEN [speedup] END` to **Label** on the first Marks card, aligned right.
6. Hide the zero lines (**Format → Lines → Zero Lines → None**); here zero is just the position of 2.

**Check:** both lines start at 1 and end at 2.91 (scan and aggregate) and 2.13 (logistic regression), below the ideal 4. If an axis shows −1, 0 and 1, the custom format is missing.

### 19. GBT validation loss by depth

![GBT validation loss by depth](images/24-gbt-validation-loss.png)

**Question it answers:** while tuning the gradient-boosted trees, does adding trees keep helping on the validation set, and does a deeper tree help more?

**Data:** `gbt-validation-loss.csv`, one row per tried `maxDepth` per boosting iteration. `valid_loss` is Spark's log loss on the validation set after that many trees. Convert `iteration` to a continuous dimension, and `maxDepth` to a discrete dimension so each depth becomes its own line.

**Build:**

1. `iteration` to **Columns**, `valid_loss` to **Rows**, mark type **Line**.
2. `maxDepth` to **Color**. Under **Edit Colors…** give the depths light to dark blues in order (`#7fb0ec`, `#4575b0`, `#0b3a75` for 5, 7 and 9), so a darker line means a deeper tree.
3. Rename the fields: `Trees (boosting iterations)`, `Validation loss`, `Maximum tree depth`.
4. Right-click the y-axis → **Edit Axis…** → untick **Include zero**. The curves differ by a few hundredths; an axis from zero would flatten them into one line. The workbook fixes the range to the data with a 5% margin instead.

**Check:** every line falls steeply over the first few trees and then levels off. A line that turns back up at the end means the extra trees overfit. Compare the lowest line with the depth chosen in `tuning.csv`. That choice uses validation PR-AUC, not loss, so the two can differ; say so in the caption if they do.

**Improve:** put `iteration` on **Tooltip** alongside the loss, and add a reference line at each line's minimum (**Analytics → Reference Line → Per Cell → Minimum**) to mark where more trees stopped helping.

### 20. False positive rate against denial rate

![False positive rate against denial rate](images/27-state-fpr-vs-denial.png)

**Question it answers:** does the model wrongly flag more approved applicants in states where denial is common?

**Data:** `errors-by-state.csv`, filtered to `model` = **Gradient-boosted trees** and `reportable` = **True**.

**Build:**

1. `denial_rate_pct` to **Columns**, `false_positive_rate_pct` to **Rows**, `state` to **Detail**, mark type **Circle**.
2. `state` to **Filters**, exclude `missing`, `GU` and `VI`. That leaves the 50 states, DC and Puerto Rico.
3. Label a few states only, the highest and those off the trend. Create `State label` and drag it to **Label**:

   ```
   IF [state] = "NJ" OR [state] = "DE" OR [state] = "IA"
   OR [state] = "WV" OR [state] = "LA" OR [state] = "MS" THEN [state] ELSE "" END
   ```

4. Fix the axes to the data: 12 to 32 across with ticks every 4, and 0 to 12 up with ticks every 2.

**Check:** 52 marks, from Massachusetts (14.3% denied, 2.6% false positives) to Mississippi (30.2%, 11.2%).

### 21. Predicted and actual denial rate by group

![Predicted and actual denial rate by group](images/28-predicted-vs-actual-by-group.png)

**Question it answers:** does the denial rate the model predicts for a group match the rate at which the group was actually denied?

**Data:** `errors-by-group.csv`. `mean_predicted_pct` is the average predicted chance of denial and `denial_rate_pct` the actual rate. The chart needs them in one column: on the Data Source tab select both columns → **Pivot**, rename **Pivot Field Names** to `Rate` with the aliases `Predicted` and `Actual`, and **Pivot Field Values** to `Denial rate (%)`. The workbook makes the same two rows per group when it writes the extract.

**Build:**

1. Create `Applicant group` as in [section 14](#14-errors-by-applicant-group), and drag `group_type` and `Applicant group` to **Rows**. Sort `group_type` manually: Race, Ethnicity, Sex.
2. Filters: `reportable` = **True**, and `group_type` without Age. Keep the "not available" groups: they have some of the widest gaps.
3. Drag `Denial rate (%)` to **Columns**, mark type **Line**, `Rate` to **Path**, colour `#9AA3AD`. Each group gets a short line from its predicted to its actual rate.
4. Create `Predicted to actual` = `[Denial rate (%)]`, drag it to **Columns** to the right of the first pill, and choose **Dual Axis**, then **Synchronize Axis**. Set its mark type to **Circle** and drag `Rate` to **Color**: `Actual` `#1F2933`, `Predicted` `#2F6DB5`. In the generated workbook the line uses the copy and the circles the original; the result is the same.
5. Label both ends without collisions, using one label per Marks card. On the circles, show `Denial rate (%)` only for the higher of the two rates in the row, aligned right. On the line, show it only for the lower rate, aligned left. A `FIXED` calculation on `Applicant group` finds the higher and lower rate. Tick **Allow labels to overlap other marks** on both.
6. Sort `Applicant group` by the sum of the `Actual` field, **Descending**.
7. Fix the axis at 10 to 37 with ticks every 5, and hide the second axis. Dots mark positions, so the axis needn't start at zero.

**Check:** 16 rows. Black or African American is first under Race, with 28.5 predicted and 32.3 actual. White is the only group whose predicted rate (18.2) is above the actual one (17.9). The widest gap is `Sex not available`, 25.5 against 29.8.

### Model results overview dashboard

![Model results overview](images/26-model-results-overview.png)

**What it shows:** how good the best model is, how the models rank, what the best model depends on, and for which applicants its predictions fall short.

**Build:**

1. **Dashboard → New Dashboard**, rename it `Model results overview`, and set **Size** → **Fixed size**, 1200 × 720.
2. Drag `Best model headline numbers` to the top, 96 pixels high.
3. Below it, a **Horizontal Container** with two **Vertical Containers** of 600 pixels.
4. Left, from top to bottom: `Model comparison` (150 pixels), `Precision-recall curves` (254) and `Ablation` (180). Fix the height of the first two (menu → **Fix Height**), or Tableau shares the space out in its own way. Remove the colour legends; the bars name the colours of the curves below them.
5. Right: `Predicted and actual denial rate by group` at full height, with its legend in a single row underneath.
6. Tick **Show dashboard title** and edit it.
7. Add two highlight actions: **Dashboard → Actions… → Add Action → Highlight**, run on **Select**, **Selected Fields** → `Model`. The first goes from `Model comparison` to `Precision-recall curves`, the second the other way.

**Interaction:** click a model's bar and its precision–recall curve stands out while the others fade. Clicking a curve highlights its bar. Click empty space to clear it. The ablation and group charts describe only the best model, so they are left out of the actions.

**Check:** the order of the bars matches the order of the curves (the higher curve has the longer bar).
