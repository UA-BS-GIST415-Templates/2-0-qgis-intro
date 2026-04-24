# Assignment: Introduction to QGIS
## Worth: 30 Points

## Prerequisites

- **QGIS 3.28 LTR or later** installed on your workstation — [Download QGIS](https://qgis.org/en/site/forusers/download.html)
  - Always install the **Long Term Release (LTR)** version for stability. As of 2025 this is QGIS 3.28 or 3.34. Do not install QGIS 2.x — the interface and tools are significantly different.
- Optional warm-up: [QGIS for Absolute Beginners (32 min)](https://www.youtube.com/watch?v=kCnNWyl9qSE)

## Overview

In the world of open source GIS, documentation is distributed across many sources and quality varies widely. Tutorials may be written for older software versions, use slightly different menu paths, or reference plugins that have been renamed or moved. Part of becoming a competent open source GIS professional is developing the skill to adapt instructions written for one context to your actual software version.

This assignment uses the **QGIS Tutorials** site ([qgistutorials.com](http://www.qgistutorials.com)), a Creative Commons-licensed collection of step-by-step QGIS tutorials maintained by Ujaval Gandhi. You will follow five tutorials to build foundational QGIS skills: making a print layout map, filtering attribute data, applying vector symbology, importing CSV coordinates, and performing a table join.

## Deliverables

Submit a Pull Request merging a branch named `assignment` into `master`. Your branch must contain all five screenshots:

| File | Points | Tutorial |
|------|--------|----------|
| `screencap-japan-map.png` | 6 pts | Tutorial 1 |
| `screencap-populated-capitals.png` | 6 pts | Tutorial 2 |
| `screencap-powerplants.png` | 6 pts | Tutorial 3 |
| `screencap-csv-map.png` | 6 pts | Tutorial 4 |
| `screencap-county-population.png` | 6 pts | Tutorial 5 |

## Assignment

### Step 0 — Create Your Working Branch

Clone this repository using GitHub Desktop (if you have not already). Create a new branch named `assignment` and do all your work there. When finished, submit a Pull Request to merge `assignment` → `master`.

### Tutorial 1 — Making a Map (Print Layout)

Follow: [qgistutorials.com/en/docs/3/making_a_map.html](http://www.qgistutorials.com/en/docs/3/making_a_map.html)

This tutorial walks you through creating a professional map of Japan using QGIS's Print Layout composer, including adding a title, legend, scale bar, and north arrow.

**Deliverable:** Export or screenshot your final map at the last step and save it as `screencap-japan-map.png`.

> **QGIS 3.28+ note:** The Print Layout interface is largely the same as described in the tutorial. If you see `New Print Layout` instead of `New Print Composer`, that is the updated name — the functionality is identical.

### Tutorial 2 — Working with Attribute Data

Follow: [qgistutorials.com/en/docs/3/working_with_attributes.html](http://www.qgistutorials.com/en/docs/3/working_with_attributes.html)

This tutorial covers opening attribute tables, filtering features using the `Select by Expression` tool, and exporting selected features. You will identify world capitals with populations over 1 million.

**Deliverable:** Take a screenshot of your QGIS workspace at the final step showing the filtered populated capitals and save it as `screencap-populated-capitals.png`.

### Tutorial 3 — Basic Vector Styling

Follow: [qgistutorials.com/en/docs/3/basic_vector_styling.html](http://www.qgistutorials.com/en/docs/3/basic_vector_styling.html)

This tutorial covers applying categorized and graduated symbology to a vector layer. You will style a global power plant dataset by fuel type using distinct colors.

**Deliverable:** Take a screenshot of your final styled map and save it as `screencap-powerplants.png`.

### Tutorial 4 — Importing Spreadsheets and CSV Files

Follow: [qgistutorials.com/en/docs/3/importing_spreadsheets_csv.html](http://www.qgistutorials.com/en/docs/3/importing_spreadsheets_csv.html)

This tutorial covers adding a CSV file containing latitude/longitude coordinates as a point layer in QGIS — a very common task when working with GPS data, city datasets, or field-collected data.

**Deliverable:** Take a screenshot of your QGIS workspace at the final step showing the imported points on the map and save it as `screencap-csv-map.png`.

### Tutorial 5 — Performing Table Joins

Follow: [qgistutorials.com/en/docs/3/performing_table_joins.html](http://www.qgistutorials.com/en/docs/3/performing_table_joins.html)

This tutorial covers joining tabular data (e.g., a CSV of census population data) to a spatial layer (e.g., US county boundaries) using a shared attribute key — the spatial equivalent of a VLOOKUP.

**Deliverable:** Take a screenshot of the joined attribute table in QGIS at the final step showing the population data joined to the county layer and save it as `screencap-county-population.png`.

> **QGIS 3.28+ note:** The DB Manager dialog referenced in older versions of this tutorial has been updated. If the tutorial instructs you to use DB Manager for the join, use **Layer Properties → Joins** instead, which is the current approach in QGIS 3.x.

## Submission

When you have all five screenshots:
1. Add them to the `assignment` branch in your local repository
2. Commit with a message like `Add all five QGIS intro screenshots`
3. Push to GitHub and open a Pull Request from `assignment` → `master`
4. Do not merge — leave the PR open for instructor review
