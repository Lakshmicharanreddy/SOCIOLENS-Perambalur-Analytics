# SOCIOLENS – Analytical Methodology

## 1. Introduction

This document explains the analytical methods and calculation approaches implemented in the SOCIOLENS Power BI dashboard.

The project uses Census of India 2011 data for Perambalur District, Tamil Nadu.

The analysis focuses on population indicators and household amenities, using Power Query, data modelling and DAX measures to transform census information into interactive visualisations.

## 2. Analytical Approach

The analytical process follows these major stages:

1. Data preparation and transformation.
2. Geographical and residence-level data integration.
3. Data modelling and relationship configuration.
4. Development of DAX measures.
5. Household-weighted percentage calculations.
6. Validation of analytical results.
7. Interactive dashboard development.

The objective is to produce meaningful geographical comparisons while maintaining consistency in the underlying calculations.

## 3. Population Analysis

The Population Overview page contains five major indicators:

- Total Population.
- Total Households.
- Rural Population.
- Urban Population.
- Sex Ratio.

Population measures are developed using the PCA dataset.

The analysis also includes:

- Population distribution across sub-districts.
- Rural versus urban population comparison.
- Male versus female population comparison.
- Geographical population exploration.

### Population Validation

The following population values were used as reference points during validation.

| Geographical Area | Population |
|---|---:|
| Perambalur District | 565,223 |
| Kunnam | 254,124 |
| Perambalur Sub-District | 162,356 |
| Veppanthattai | 148,743 |
| Rural Population | 468,060 |
| Urban Population | 97,163 |

The district, rural, urban and sub-district population results were checked against the expected Census 2011 values.

## 4. Household-Weighted Percentage Calculations

One of the important analytical decisions in this project was the use of household-weighted percentages.

The Household Amenities dataset contains category percentages, while the PCA dataset provides the corresponding household counts.

A simple average of geographical percentages can produce misleading aggregate results because geographical areas may have substantially different household counts.

Therefore, weighted aggregation was used.

### 4.1 Weighted Percentage Formula

\[
\text{Weighted Percentage} =
\frac{\sum(H_i \times P_i)}
{\sum H_i}
\]

Where:

- \(H_i\) = Total households in geographical area \(i\).
- \(P_i\) = Percentage for the selected household category in area \(i\).

### 4.2 Example

Consider two hypothetical villages:

| Village | Households | Electricity Coverage |
|---|---:|---:|
| Village A | 100 | 80% |
| Village B | 900 | 60% |

Simple average:

\[
\frac{80+60}{2}=70\%
\]

Weighted calculation:

\[
\frac{(100\times80)+(900\times60)}
{100+900}=62\%
\]

The weighted result is 62%, which reflects the household distribution across both villages.

This approach ensures that geographical areas contribute proportionately to the overall household result.

### 4.3 DAX Implementation Approach

The weighted measures use the following calculation pattern:

1. Identify the geographical and residence-level combinations.
2. Retrieve the relevant household category percentage from the Household Amenities dataset.
3. Retrieve the corresponding household count from the PCA dataset.
4. Multiply the household count by the category percentage.
5. Aggregate the weighted values.
6. Divide by the corresponding total household count.

The implementation uses DAX functions including:

- `SUMMARIZE`
- `SUMX`
- `CALCULATE`
- `MAX`
- `REMOVEFILTERS`
- `TREATAS`
- `DIVIDE`

Geographical and residence context is explicitly applied when retrieving household counts.

This prevents the calculation from relying on an unintended direct relationship between the two fact tables.

## 5. Housing Conditions Analysis

Three weighted measures were developed:

- Good Housing (%).
- Livable Housing (%).
- Dilapidated Housing (%).

These measures help examine the distribution of household housing conditions.

The results were compared against district-level reference percentages.

The reference values were approximately:

| Housing Category | Reference Percentage |
|---|---:|
| Good Housing | 70.10% |
| Livable Housing | 28.00% |
| Dilapidated Housing | 2.00% |

Small differences in aggregated results can occur due to weighting, data coverage and rounding.

## 6. Household Lighting Analysis

Six weighted measures were developed:

1. Electricity (%).
2. Kerosene (%).
3. Solar Energy (%).
4. Other Oil (%).
5. Other Sources (%).
6. No Lighting (%).

These indicators help examine the historical distribution of household lighting sources.

The district-level category percentages were checked for consistency.

The combined result was approximately 99.97%, with minor differences attributable to rounding.

## 7. Drinking Water Sources Analysis

Ten weighted measures were developed:

1. Tap Treated (%).
2. Tap Untreated (%).
3. Tubewell / Borehole (%).
4. Handpump (%).
5. Covered Well (%).
6. Uncovered Well (%).
7. Tank / Pond / Lake (%).
8. River / Canal (%).
9. Spring (%).
10. Other Water Sources (%).

### Dynamic Chart Implementation

Instead of placing ten individual measures directly into the chart, a disconnected calculated table named `Water Source Categories` was created.

A DAX `SWITCH` measure named `Water Source (%) - Selected` dynamically returns the corresponding weighted measure based on the selected category.

This approach allows all ten categories to be displayed in a single horizontal bar chart with readable category labels.

It also preserves smaller percentage categories rather than excluding them from the analysis.

## 8. Water Accessibility Analysis

Three weighted measures were developed:

- Within Premises (%).
- Near Premises (%).
- Away From Premises (%).

These indicators examine the location of drinking-water sources relative to household premises.

The three categories were validated at the district-level Total residence selection, with their combined percentage equalling 100%.

## 9. Data Validation and Testing

Validation was performed throughout the development process.

### 9.1 Population Validation

- District population was checked against the reference value of 565,223.
- Rural and urban population values were checked.
- All three sub-district population values were verified.
- Geographical filtering was tested.

### 9.2 Household Percentage Validation

- Housing condition measures were checked.
- Lighting category totals were examined.
- Drinking-water category totals were checked.
- Water accessibility categories were checked.
- Weighted calculations were tested across available geographical and residence selections.

### 9.3 Interactive Validation

The dashboard was tested using:

- District selection.
- Sub-district selection.
- Available lower administrative levels.
- Total residence selection.
- Rural residence selection.
- Urban residence selection.

The visuals and measures were checked for changes when filters were applied.

## 10. Analytical Limitations

The following limitations must be considered when interpreting the results.

### 10.1 Historical Data

The analysis uses Census of India 2011 data. Therefore, the results describe historical conditions rather than present-day household conditions.

### 10.2 Incomplete Village-Level Matching

During exact geographical key validation, 11 PCA records were found without matching records in the Household Amenities dataset.

All 11 unmatched records belonged to the Village administrative level.

Consequently, household amenity analysis does not have complete matching village-level coverage.

### 10.3 Village and Total Filter Behaviour

Village-level results are available for Rural and Urban selections, but the Total residence selection currently produces blank results.

This behaviour requires further investigation before Village-level Total results can be interpreted.

### 10.4 Rounding Differences

Some household category percentages may not sum to exactly 100% because of rounding in the original census data and aggregated calculations.

### 10.5 Descriptive Analysis

The project identifies patterns and differences in historical census indicators.

It does not establish causal relationships, predict future conditions or independently evaluate government programme effectiveness.

## 11. Conclusion

The SOCIOLENS analytical methodology combines demographic calculations, household-weighted percentages, geographical filtering and dynamic DAX measures.

The project demonstrates how appropriate aggregation methods and data modelling decisions can improve the reliability and interpretability of census-based analysis.

By applying these techniques, the dashboard provides a structured way to explore population distribution and household living conditions across Perambalur District.

---

**Project:** SOCIOLENS – Interactive Household & Demographic Analytics Dashboard

**Data Source:** Census of India 2011

**Analytical Platform:** Microsoft Power BI

**Key Techniques:** DAX, Weighted Aggregation, Dimensional Modelling, Geographical Analysis and Interactive Visualisation
