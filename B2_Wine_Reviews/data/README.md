# B2 data — Wine Reviews (WineEnthusiast)

The notebook expects the **raw** file `data/winemag-data-130k-v2.csv` (129,971 rows, first column = row index).
Do not use a pre-cleaned copy: the notebook removes the 9,983 exact duplicates itself and also measures what happens
without de-duplication.

**Official source (needs a Kaggle API token):**
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```
**Copy used for the saved results** (TidyTuesday mirror of the same Kaggle file, 129,971 rows; SHA-256
`52af2643c8ac29f010f0cc629dfbdda1c74aa0f332d11762af9ef3de4e567ac9`):
```bash
curl -L -o data/winemag-data-130k-v2.csv https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2019/2019-05-28/winemag-data-130k-v2.csv
```
Source: Z. Thoutt, "Wine Reviews," Kaggle 2017 (scraped from winemag.com), CC BY-NC-SA 4.0.
