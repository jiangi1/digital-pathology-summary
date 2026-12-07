# Digital Pathology Summary: Path2Space & HistoPLUS

Summary website for the Lui Lab's AI digital pathology work on breast cancer H&E slides (UC San Diego Moores Cancer Center).

**Live site:** https://jiangi1.github.io/digital-pathology-summary/

## What's here
- `index.html`: one-page summary (pipelines, cohort, an example Path2Space output, fibroblast results by race/ethnicity and SES, TMA core extraction, next steps)
- `img/`: aggregate figures only

## Data note
This repo holds **group-level summary figures only**. Do not commit patient-level files (prediction CSVs, demographic metadata, Study IDs, slide images) here.

## Updating the site
1. Replace or add PNGs in `img/` and edit `index.html`.
2. `git add . && git commit -m "update" && git push`. GitHub Pages republishes in about a minute.
