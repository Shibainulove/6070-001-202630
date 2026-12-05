# MSSP 6070 · Assignment 4: Exploratory Data Analysis of UFO Sighting Reports

Exploratory analysis of the data set for my Final Project: 96,429 reports of sightings filed with the National UFO Reporting Center (NUFORC) between 1925 and May 2023. The case asks what a civilian reporting archive measures (the sky, or the people who report and the form they fill in) as evidence for the design of a public reporting system.

Author: Qingan Xu · December 2026

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Shibainulove/6070-001-202630/blob/main/Assignments/Fourth/Xu_Assignment4_UFO_Sightings.ipynb)

## Files

| File | What it is |
| --- | --- |
| `Case Study Report - UFO Sighting Reports - Qingan Xu.docx` | Written case study report. It summarizes the data and its limitations, answers the five required questions, and recommends how a team designing a public reporting system should use the archive. Every number and figure in it comes from the notebook. |
| `Xu_Assignment4_UFO_Sightings.ipynb` | Analysis notebook. It runs in Google Colab with no setup and answers the five required questions: means and standard deviations, normality, visualizations, outliers, and other patterns. |
| `ufo_sightings.csv` | One row per report (96,429 rows × 12 columns): time, place, shape, duration and a short summary |
| `places.csv` | One row per place named in a report (14,417 rows × 10 columns): coordinates, time zone, population and elevation from GeoNames |
| `day_parts_map.csv` | Sunrise, sunset and twilight times that the publisher used to label each report's time of day (26,409 rows × 12 columns). The notebook loads it only to document it. |

## Running the notebook

Open it in Colab with the badge above and choose *Runtime → Run all*. If the data files are not next to the notebook, the notebook downloads them from this repository (which must stay public) or, failing that, from the TidyTuesday repository, and checks each file's SHA-256 fingerprint.

## A known error in the published data

The `duration_seconds` column converts single quantities of hours as if they were days, so "1 hour" is stored as 86,400 seconds. This affects 5,452 reports. The notebook documents the error, traces it to the publisher's cleaning script and corrects it (Section 3.4). The CSV files here are unchanged copies of the published files.

## Data source

Data Science Learning Community. "UFO Sightings Redux." *TidyTuesday*, 20 June 2023, https://github.com/rfordatascience/tidytuesday/tree/main/data/2023/2023-06-20. Reports from the National UFO Reporting Center (https://nuforc.org), with place data from GeoNames and sunrise and sunset times from sunrise-sunset.org.

Harmon, Jon. "01_ufo-data.qmd." *apis*, GitHub, 15 June 2023, https://github.com/jonthegeek/apis/blob/main/01_ufo-data.qmd (the script that cleaned the reports).
