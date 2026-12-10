# SOCIOLENS – Data Model and Architecture

## 1. Introduction

This document describes the data architecture and modelling approach used in the SOCIOLENS Power BI project.

The project integrates Census of India 2011 datasets for Perambalur District, Tamil Nadu, to support demographic and household-level analysis.

The data model was designed to support geographical filtering, residence-based comparisons and analytical calculations across multiple census indicators.

## 2. Data Sources

The project uses two primary census datasets.

### 2.1 Primary Census Abstract (PCA)

The PCA dataset provides demographic and population-related information.

It is used for analysing:

- Total Population.
- Male Population.
- Female Population.
- Total Households.
- Rural and Urban Population.
- Administrative-level population distribution.

### 2.2 Household Amenities Dataset

The Household Amenities dataset provides information about household living conditions.

It contains indicators related to:

- Housing conditions.
- Household lighting sources.
- Drinking water sources.
- Drinking water accessibility.

These indicators form the foundation of the Household & Living Conditions dashboard page.

## 3. Data Model Components

The Power BI model contains the following tables.

### 3.1 Primary Fact Tables

**PCA_Perambalur_2011**

Contains population, demographic and household-count information.

**Household_Amenities_Perambalur_2011**

Contains household amenity indicators and their corresponding geographical and residence-level information.

### 3.2 Dimension Tables

**Dim_Geography**

Provides geographical attributes used for administrative-level and area-based filtering.

**Dim_Residence**

Supports residence-based filtering, including Total, Rural and Urban.

**Dim_Age_Group**

Provides age-group classification in the model.

### 3.3 Supporting Tables

**Measure_table**

Used to organise analytical measures in the Power BI model.

**Water Source Categories**

A disconnected calculated table used to display multiple drinking-water source measures through a single dynamic SWITCH measure.

The disconnected table does not require a physical relationship with the fact tables.

## 4. Data Modelling Approach

The project uses a dimensional modelling approach.

The two primary analytical tables are connected to shared geographical and residence dimensions rather than being directly connected to each other.

The important relationship paths are:

- Dim_Geography → PCA_Perambalur_2011
- Dim_Geography → Household_Amenities_Perambalur_2011
- Dim_Residence → PCA_Perambalur_2011
- Dim_Residence → Household_Amenities_Perambalur_2011

The relationships use geographical and residence identifiers.

Single-direction filtering is used for the shared dimensions to filter the corresponding analytical tables.

This approach avoids an unnecessary direct fact-to-fact relationship and supports consistent geographical and residence-based analysis.

## 5. Data Integration and Key Matching

Geographical integration relies on the `GeoKey` field.

Residence-based integration uses `Residence_Type`.

During data validation, the PCA and Household Amenities datasets were checked for matching geographical and residence-level records.

An exact matching test was performed using:

- GeoKey
- Residence_Type

The validation identified:

- 257 PCA records in the first dataset.
- 246 exact matching records in Household Amenities.
- 11 unmatched PCA records.

All 11 unmatched records were identified as Village-level records.

Fuzzy matching initially indicated a complete match, but exact matching was used to identify the actual coverage difference.

The unmatched records were retained for investigation rather than being deleted or artificially matched.

## 6. Household-Weighted Analytical Architecture

Household amenity percentages are aggregated using household-weighted calculations.

The PCA dataset provides the household counts, while the Household Amenities dataset provides the corresponding category percentages.

The calculation follows this general pattern:

Weighted Percentage =

Sum of (Household Count × Category Percentage)

divided by

Total Household Count

The DAX implementation uses geographical and residence-level context to retrieve the appropriate household counts from the PCA dataset.

This approach ensures that areas with different household populations contribute proportionately to the aggregated result.

## 7. Interactive Filtering Architecture

The dashboard supports geographical and residence-based exploration.

### Geographical Filtering

Users can explore supported administrative levels and geographical areas.

### Residence Filtering

Users can compare:

- Total
- Rural
- Urban

The shared dimension tables help maintain consistent filtering across the two primary analytical datasets.

## 8. Drinking Water Sources – Dynamic Measure Architecture

The drinking-water visual uses a disconnected category table named `Water Source Categories`.

A DAX SWITCH measure, `Water Source (%) - Selected`, selects the corresponding weighted measure based on the selected category.

This design allows ten drinking-water source indicators to be displayed through one chart instead of placing ten individual measures directly into the visual.

The approach improves chart readability and makes the visual easier to maintain.

## 9. Data Validation

Data validation included:

- Checking geographical identifiers.
- Comparing geographical and residence-level records.
- Validating population KPIs against expected census values.
- Checking household-weighted percentages.
- Testing rural, urban and total selections.
- Testing geographical filter behaviour.
- Checking category totals and percentage calculations.

The model was tested at district and sub-district levels, along with available residence selections.

Village-level Total residence filtering remains a known issue requiring further validation.

## 10. Architecture Limitations

- Eleven Village-level PCA records do not have exact matching geographical and residence-level records in the Household Amenities dataset.
- The Village and Total selection produces blank results in the current dashboard, while Village and Rural/Urban selections return results.
- Some lower-level geographical calculations require additional validation.
- The model uses historical Census 2011 information and does not represent current conditions.

## 11. Conclusion

The SOCIOLENS data architecture integrates demographic and household amenity datasets through shared geographical and residence dimensions.

The modelling approach supports interactive analysis, household-weighted calculations and geographical comparisons.

The project demonstrates the application of dimensional modelling, data integration, relationship management and DAX-based analytical logic within Power BI.

---

**Project:** SOCIOLENS – Interactive Household & Demographic Analytics Dashboard

**Data Source:** Census of India 2011

**Platform:** Microsoft Power BI

**Primary Analytical Tables:** PCA_Perambalur_2011 and Household_Amenities_Perambalur_2011