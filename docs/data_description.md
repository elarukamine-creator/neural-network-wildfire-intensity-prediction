# Data Description

## Source
NASA FIRMS (Fire Information for Resource Management System), MODIS (MOD14/collection 6) active-fire detections. Two files are included: an archive file and a near-real-time (NRT) file.

## Cleaned dataset
`data/cleaned_data.xlsx` — 66,335 rows, 14 attributes, produced by cleaning the raw CSVs in Excel.

## Attributes
| Field | Meaning |
|---|---|
| latitude / longitude | Fire detection location |
| brightness | Brightness temperature (fire intensity proxy) |
| scan / track | Satellite scan geometry |
| acq_date / acq_time | Acquisition date and UTC time |
| satellite | Platform (e.g., Terra) |
| instrument | Sensor (MODIS) |
| confidence | Detection confidence |
| version | Processing version |
| bright_t31 | Brightness temperature at 31 µm |
| **frp** | **Fire Radiative Power — target variable** |
| daynight | Day (D) / Night (N) indicator |

## Target
**FRP (Fire Radiative Power)** — the radiative energy output of a detected fire; used as the regression target (intensity), not a measure of future fire occurrence.

## Caution
`brightness` and `bright_t31` are radiometric quantities physically tied to FRP for the same detection. Including them as inputs makes FRP prediction partly self-correlated; interpret accuracy accordingly (see the README's Interpretation section).
