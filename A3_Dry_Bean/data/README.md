# A3 data — Dry Bean Dataset (UCI id 602)

The notebook expects `data/Dry_Bean_Dataset.csv` with the official UCI columns
(`Area, Perimeter, MajorAxisLength, MinorAxisLength, AspectRation, Eccentricity, ConvexArea, EquivDiameter, Extent,
Solidity, roundness, Compactness, ShapeFactor1–4, Class`), 13,611 rows.

**Option 1 (automatic).** If the file is missing, the notebook downloads it with `ucimlrepo` (`fetch_ucirepo(id=602)`)
and writes the CSV itself.

**Option 2 (manual).** Download `DryBeanDataset.zip` from https://archive.ics.uci.edu/dataset/602/dry+bean+dataset,
open `Dry_Bean_Dataset.xlsx` and save it as `data/Dry_Bean_Dataset.csv`.

The saved outputs were produced with a copy whose 13,611 rows and class counts match the UCI file exactly
(SHA-256 of the CSV used: `9f68fd85256ad6113dd6939f616c1699e72e5cc2d3af985ac42b4b506f73a322`).

Source: M. Koklu, I. A. Ozkan, "Dry Bean," UCI ML Repository, 2020, https://doi.org/10.24432/C50S4B (CC BY 4.0).
