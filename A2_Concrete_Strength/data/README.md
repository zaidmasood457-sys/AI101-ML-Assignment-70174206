# A2 data — Concrete Compressive Strength (UCI id 165)

The notebook expects `data/concrete.csv` with columns
`cement, slag, ash, water, superplastic, coarseagg, fineagg, age, strength` (1030 rows).

**Option 1 (automatic).** If the file is missing, the notebook downloads the dataset with `ucimlrepo`
(`fetch_ucirepo(id=165)`) and writes `data/concrete.csv` itself.

**Option 2 (the exact copy used for the saved results).** The saved outputs were produced with the copy at
https://raw.githubusercontent.com/stedy/Machine-Learning-with-R-datasets/master/concrete.csv
(SHA-256 `d7d8bd087f832935e902bcb2687667238cac3fe06799677a93ca2f46dce8db02`). It has the same 1030 rows and summary
statistics as the UCI file, but stores strength rounded to 2 decimals, so results computed from the UCI original can differ
in the last decimal places. Download it into this folder to reproduce the reported numbers exactly:

```bash
curl -L -o data/concrete.csv https://raw.githubusercontent.com/stedy/Machine-Learning-with-R-datasets/master/concrete.csv
```

Source: I-C. Yeh, "Concrete Compressive Strength," UCI ML Repository, 1998, https://doi.org/10.24432/C5PK67 (CC BY 4.0).
