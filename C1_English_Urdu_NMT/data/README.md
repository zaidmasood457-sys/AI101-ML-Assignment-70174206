# C1 data — OPUS-100 English–Urdu

No manual download is needed: the notebook loads the data from Hugging Face with
```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")   # ~753k train, 2,000 validation, 2,000 test pairs
```
The pretrained comparison model `Helsinki-NLP/opus-mt-en-ur` (MarianMT) is also downloaded from Hugging Face.
Run the notebook on Google Colab (T4 GPU) or a Kaggle notebook with internet enabled.

Citation: B. Zhang et al., "Improving massively multilingual NMT and zero-shot translation," ACL 2020; J. Tiedemann, "Parallel
data, tools and interfaces in OPUS," LREC 2012.
