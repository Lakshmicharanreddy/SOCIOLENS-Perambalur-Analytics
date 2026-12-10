# SOCIOLENS – Interactive Household & Demographic Analytics Dashboard

An interactive Power BI analytics project exploring population distribution, household conditions and access to essential amenities in Perambalur District, Tamil Nadu, using Census of India 2011 data.

## 1. Project Overview

SOCIOLENS is a data analytics project designed to transform census datasets into an interactive decision-support dashboard.

The project brings together population and household amenity indicators to help users explore geographical differences, compare rural and urban conditions, and understand historical household living conditions.

## 2. Project Objectives

- Analyse population distribution across administrative levels.
- Compare rural and urban population characteristics.
- Examine household housing conditions.
- Understand household lighting sources.
- Analyse drinking water sources.
- Evaluate the accessibility of drinking water.
- Enable interactive geographical exploration through Power BI.

## 3. Data Sources

The project uses Census of India 2011 data for Perambalur District, Tamil Nadu.

Primary datasets:
- Primary Census Abstract (PCA).
- Household Amenities and Assets data.

The datasets were prepared and integrated using geographical and residence dimensions.

## 4. Dashboard Pages

### Page 1 – Population Overview

Key indicators:
- Total Population
- Total Households
- Rural Population
- Urban Population
- Sex Ratio

Visualisations:
- Population by Sub-District.
- Rural vs Urban Population.
- Male vs Female Population.
- Geographical map of Perambalur sub-districts.

### Page 2 – Household & Living Conditions

Four analytical sections:

**Housing Conditions**
- Good Housing
- Livable Housing
- Dilapidated Housing

**Household Lighting**
- Electricity
- Kerosene
- Solar Energy
- Other Oil
- Other Sources
- No Lighting

**Drinking Water Sources**
- Tap Treated
- Tap Untreated
- Tubewell / Borehole
- Handpump
- Covered Well
- Uncovered Well
- Tank / Pond / Lake
- River / Canal
- Spring
- Other Sources

**Water Accessibility**
- Within Premises
- Near Premises
- Away From Premises

## 5. Interactive Features

- Administrative-level filtering.
- Geographical area selection.
- Rural, Urban and Total residence filtering.
- Interactive charts and geographical exploration.
- Dynamic analytical measures.

## 6. Analytical Methodology

The project uses household-weighted percentages to calculate aggregated household indicators.

Weighted percentages account for differences in household counts across geographical areas.

This avoids giving equal importance to areas with substantially different numbers of households.

The dashboard uses DAX measures and a dimensional data model to support geographical and residence-based analysis.

## 7. Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modelling
- Data Cleaning and Transformation
- Census Data Analysis

## 8. Potential Applications

The dashboard can support exploratory analysis for:

- District-level planning.
- Housing-condition assessment.
- Electricity-access analysis.
- Drinking-water source assessment.
- Household amenity comparisons.
- Rural and urban development research.

The dashboard identifies historical patterns that may warrant further investigation. It does not independently determine policy interventions.

## 9. Limitations

- The analysis uses Census 2011 data and does not represent current conditions.
- Eleven village-level PCA records do not have exact matching geographical keys in the Household Amenities dataset.
- Village-level Total residence results require further validation.
- The analysis is descriptive and does not provide predictive forecasts.
- Census indicators do not independently establish the causes of observed living conditions.

## 10. Project Files

The repository contains:

- Power BI dashboard (.pbix).
- Dashboard screenshots.
- Project documentation.

## 11. Author

**N. Lakshmi Charan Reddy**

B.Tech – Computer Science and Engineering (Data Science & AI)

Project: SOCIOLENS – Interactive Household & Demographic Analytics Dashboard

---

*Data Source: Census of India 2011 | Perambalur District, Tamil Nadu.*