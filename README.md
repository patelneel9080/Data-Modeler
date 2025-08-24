# Power BI Data Model Summary

## 📌 Schema Type

The schema implemented follows a **Snowflake Schema**.\
- Fact tables (e.g., `Sales Table`, `Return Table`) store transactional
data.\
- Dimension tables (e.g., `Date Table`, `Region Table`, `Product Table`,
`Customer Table`) provide descriptive attributes.\
- Snowflake design was chosen to reduce redundancy and normalize
hierarchical structures (e.g., Region → Country → State → City).

## 🔗 Relationship Rationale & Filter Flow

-   Relationships are primarily \*\*one-to-many (1:\*)\*\*, with
    dimension tables filtering fact tables.\
-   Cross-filter direction was set to **single** wherever possible to
    avoid ambiguity.\
-   Bidirectional filters were enabled only when required (e.g., certain
    lookup scenarios).\
-   Inactive relationships were simulated for scenarios such as
    analyzing return reasons using `Return Table`.

## ⚡ Issues Encountered & Resolutions

-   **Non-unique key error**: Occurred when trying to link fact tables
    directly.
    -   ✅ Resolved by ensuring surrogate keys were used from dimension
        tables instead of direct text fields.
-   **Percentage formatting issue**: Discounts showed as 1000% instead
    of 10%.
    -   ✅ Fixed by dividing values by 100 and formatting the field as
        Percentage.
-   **Missing Data Category option for Product**: Power BI does not
    provide "Product" as a Data Category.
    -   ✅ Workaround: Left as Uncategorized, since Product fields don't
        require geospatial mapping.

## ✅ Verification Step

-   Used **Matrix Tables** to validate data integrity:
    -   Sales grouped by Product Category and Region.\
    -   Return reasons by Fiscal Year.\
    -   Revenue by Customer Segment.

------------------------------------------------------------------------

📄 Prepared as part of the Power BI Data Modeling exercise.
