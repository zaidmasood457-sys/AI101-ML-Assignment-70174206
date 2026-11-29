# B1 data — Real or Fake Job Posting Prediction (EMSCAD)

The notebook expects `data/fake_job_postings.csv` (17,880 rows × 18 columns, 866 fraudulent).

**Official source (needs a Kaggle API token):**
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```
**Copy used for the saved results** (identical 17,880 rows and 866 frauds; SHA-256
`cec194ca0185a973d9c339d7d83c43d80fb65b2efdcd5f5a7a12c80c85cae3e2`):
```bash
curl -L -o data/fake_job_postings.csv https://raw.githubusercontent.com/abbylmm/fake_job_posting/main/data/fake_job_postings.csv
```
Citation: S. Vidros et al., "Automatic detection of online recruitment frauds," Future Internet 9(1):6, 2017.
