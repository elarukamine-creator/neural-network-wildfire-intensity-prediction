# Data Notes — File Sizes & GitHub

## Large file warning
`fire_archive_M6_156000.csv` is ~94 MB. GitHub specifics:
- GitHub **blocks** any single file over **100 MB** on a normal push.
- GitHub **warns** on files over **50 MB**.

This file is under the hard limit but over the warning threshold, so committing it directly is allowed but not ideal.

## Recommended options (pick one)
1. **Sample only (simplest):** commit `fire_archive_M6_sample.csv` (first 2,000 rows) and `cleaned_data.xlsx`, and **`.gitignore` the full raw CSVs**. Link to NASA FIRMS for the full download.
2. **Git LFS:** track the large CSVs with [Git Large File Storage](https://git-lfs.com/) so the repo stays light:
   ```
   git lfs install
   git lfs track "data/fire_archive_M6_156000.csv" "data/fire_nrt_M6_156000.csv"
   git add .gitattributes
   ```
3. **External hosting:** keep the CSVs in a release asset or cloud link and reference them from the README.

## NASA FIRMS attribution
NASA FIRMS data is public. Cite NASA FIRMS / MODIS (MOD14, Collection 6) when redistributing.

## Note for website upload
`fire_archive_M6_156000.csv` (~94 MB) is **not** included in this folder because GitHub's browser uploader rejects files over 25 MB. The model can be reproduced from `cleaned_data.xlsx`. To add the full raw archive later, use Git LFS (option 2 above) or attach it as a Release asset.
