---
title: "Held Under: Is El Niño Causing Increased Avalanche Incidents in America?"
subtitle: "EDS 222: Statistics for Environmental Data Science"
description: "Do El Niño winters bring more fatal avalanches to the Sierra Nevada and the Rockies? A Poisson GLM analysis of avalanche, ENSO and snowfall data."
author:
  - name: Calvin Fu
    url: https://github.com/cuvlin
date: 2026-12-11
format:
  html:
    include-in-header:
      text: |
        <meta property="og:type" content="article">
        <meta property="og:title" content="Held Under: Is El Niño Causing Increased Avalanche Incidents in America?">
        <meta property="og:description" content="Do El Niño winters bring more fatal avalanches to the Sierra Nevada and the Rockies? A Poisson GLM analysis of avalanche, ENSO and snowfall data.">
        <meta property="og:image" content="https://cuvlin.github.io/eds222-finalproj/output/thumbnail.jpg">
        <meta property="og:url" content="https://cuvlin.github.io/eds222-finalproj/reports/blog-post.html">
        <meta name="twitter:card" content="summary_large_image">
---

# Held Under: Is El Niño Driving Avalanche Fatalities in the U.S.?

![Mount Tom in the Mammoth Lakes region](output/tom.JPG)

## About

This repository holds my final project for **EDS 222: Statistics for Environmental Data Science** at the UCSB Bren School (Master of Environmental Data Science).

The project asks one question:

> **Are avalanche fatalities in the U.S. positively correlated with El Niño phases of ENSO?**

El Niño winters usually bring more snow to the Sierra Nevada and the Rockies, and this winter is shaping up to be one of the strongest on record. The analysis combines Colorado Avalanche Information Center (CAIC) accident records, Niño 3.4 sea surface temperature (SST) anomalies, and yearly snowfall from weather stations in California, Colorado and New Mexico. It uses **Poisson generalized linear models (GLMs)** to test whether yearly fatal avalanche counts rise with the SST anomaly, after accounting for snowfall, state and skier visits.

The full write-up is a blog post: [Find it here](https://cuvlin.github.io/eds222-finalproj/reports/blog-post.html)

## Repository structure

```
eds222-finalproj
├── README.md
├── _quarto.yml              # Quarto project settings (renders the blog post to docs/)
├── proposal.qmd             # Project proposal
├── eda.qmd                  # Exploratory data analysis (California only)
├── analysis.html            # Rendered earlier analysis draft
├── reports
│   ├── blog-post.qmd        # Final blog post: data cleaning, models, results
│   └── mountain.scss        # Custom HTML theme for the rendered post
├── R
│   └── theme_mountain.R     # Project-wide ggplot2 theme and color palette
├── output                   # Images used in the blog post
│   ├── tom.JPG
│   ├── enso.JPG
│   └── DAG.JPG
├── docs                     # Rendered website (Quarto output)
│   ├── reports/blog-post.html
│   └── output/
└── data                     # Not tracked by git (see Data access)
```

## Data access

The `data/` folder is listed in `.gitignore`, so the raw data is **not included in this repository**. To run the code, download each dataset and save it in `data/` at the project root under the file name shown:

| Data | Source | File name in `data/` |
|---|---|---|
| Avalanche accidents (U.S.) | [Colorado Avalanche Information Center: Accident Statistics and Reporting](https://avalanche.state.co.us/accidents/statistics-and-reporting) | `CAIC_Accident_Data_Oct_2025.xlsx` |
| Niño 3.4 SST anomaly (HadISST1.1) | [NOAA Physical Sciences Laboratory](https://psl.noaa.gov/data/timeseries/month/DS/Nino34/) | `nino34.long.anom.csv` |
| Daily snowfall, Lee Vining, CA | [SC ACIS](https://scacis.rcc-acis.org/) | `ca_snowfall_data.csv` |
| Daily snowfall, Aspen 1 SW, CO (USC00050372) | [SC ACIS](https://scacis.rcc-acis.org/) | `co_snowfall_data.csv` |
| Daily snowfall, Taos, NM | [SC ACIS](https://scacis.rcc-acis.org/) | `nm_snowfall_data.csv` |
| Skier visits by state | [The Storm Skiing Journal](https://www.stormskiing.com/p/the-mightiest-us-ski-states-in-3) | Entered directly in `blog-post.qmd` |

SC ACIS exports start with a one-line station title above the column headers, so the code reads them with `read_csv(..., skip = 1)`. All file paths are built with `here::here()` from the project root.

## How to reproduce

1. Clone the repository and open it in RStudio (or set the working directory to the project root).
2. Download the data into `data/` as described above.
3. Install the R packages used:
   ```r
   install.packages(c("tidyverse", "here", "readxl", "lubridate", "janitor", "patchwork", "sf", "tmap"))
   ```
4. Render the blog post from the project root:
   ```bash
   quarto render
   ```
   The output is written to `docs/reports/blog-post.html`.

## Author

[Calvin Fu](https://github.com/cuvlin), Master of Environmental Data Science, UC Santa Barbara

## References

Colorado Avalanche Information Center. (n.d.). *Accident statistics and reporting*. Retrieved November 28, 2026, from https://avalanche.state.co.us/accidents/statistics-and-reporting

Mammoth Mountain Ski Area. (2025, December 28). *Mammoth Mountain avalanche incident: December 26, 2025*. https://www.mammothmountain.com/discover-mammoth/mammoth-blog/operations-update-dec-26

National Oceanic and Atmospheric Administration. (2026, June 10). *Understanding El Niño & ENSO*. https://www.noaa.gov/understanding-el-nino

NOAA Physical Sciences Laboratory. (n.d.). *Niño 3.4 SST index from HadISST1.1* [Data set]. Retrieved November 28, 2026, from https://psl.noaa.gov/data/timeseries/month/DS/Nino34/

Rayner, N. A., Parker, D. E., Horton, E. B., Folland, C. K., Alexander, L. V., Rowell, D. P., Kent, E. C., & Kaplan, A. (2003). Global analyses of sea surface temperature, sea ice, and night marine air temperature since the late nineteenth century. *Journal of Geophysical Research: Atmospheres, 108*(D14), 4407. https://doi.org/10.1029/2002JD002670

Regional Climate Centers. (n.d.). *SC ACIS* [Data set; daily snowfall for Lee Vining, CA; Aspen 1 SW, CO (USC00050372); and Taos, NM]. Applied Climate Information System. Retrieved November 28, 2026, from https://scacis.rcc-acis.org/

Winchester, S. (2025, March 27). *The mightiest U.S. ski states, in 3 charts*. The Storm Skiing Journal and Podcast. https://www.stormskiing.com/p/the-mightiest-us-ski-states-in-3

## Acknowledgements

This project was completed for EDS 222 in the Master of Environmental Data Science program at the UC Santa Barbara Bren School of Environmental Science & Management.

The ggplot2 theme (`R/theme_mountain.R`) and the Quarto HTML theme (`reports/mountain.scss`) were written with assistance from Claude (Anthropic, 2026). Anthropic. (2026). *Claude* (Opus 5.5) [Large language model]. https://claude.ai
