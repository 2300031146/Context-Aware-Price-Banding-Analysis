# Context-Aware Price Banding

## Project Overview

This project introduces a dynamic pricing segmentation framework using percentile-based price bands. Instead of fixed thresholds, products are classified according to their position within the current pricing distribution.

## Objective

To create dynamic price bands based on:

* 30th Percentile Price
* 70th Percentile Price

The thresholds automatically recalculate when users apply filters such as category, subcategory, or brand.

## Methodology

### Low Price

Products below the 30th percentile.

### Medium Price

Products between the 30th and 70th percentiles.

### High Price

Products above the 70th percentile.

## DAX Measures Created

* P30 Price
* P70 Price
* Dynamic Price Band Logic
* Filter Context-Based Percentile Calculations

## Dashboard Components

* 30th Percentile Price KPI
* 70th Percentile Price KPI
* Price vs Rating Scatter Plot
* Product Price Analysis Table
* Category/Subcategory Slicers
* Dynamic Price Band Insights Page

## Key Findings

* Price boundaries changed automatically when filters were applied.
* Different categories exhibited significantly different pricing distributions.
* Dynamic segmentation provided more relevant insights than fixed pricing thresholds.

## Why Static Price Bands Fail

Fixed price bands can produce misleading conclusions because pricing structures vary across product categories. A product considered premium in one category may be relatively inexpensive in another category.

## Business Insights

Dynamic percentile-based pricing adapts to changing product mixes and market segments. This enables more accurate product benchmarking, pricing analysis, and strategic decision-making.

## Conclusion

Context-Aware Price Banding provides a scalable and realistic approach to product segmentation. By incorporating filter context into percentile calculations, businesses can generate category-specific insights and improve pricing strategies.
