# C3 data — Flickr8k

The notebook expects, inside this `data/` folder:
* `Flicker8k_Dataset/` — the 8,091 JPEG images (note the original folder spelling "Flicker"),
* `Flickr8k.token.txt` — the captions (`<image>#<n>\t<caption>`, 40,460 lines; 5 refer to an image that is not in the archive).

**Option 1 (copy used for the saved results; Flickr8k release mirrored by J. Brownlee on GitHub):**
```bash
curl -L -O https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_Dataset.zip
curl -L -O https://github.com/jbrownlee/Datasets/releases/download/Flickr8k/Flickr8k_text.zip
unzip -q Flickr8k_Dataset.zip && unzip -q Flickr8k_text.zip
```
**Option 2 (Kaggle `adityajn105/flickr8k`, the link in the assignment):** the same 8,091 images and 40,455 captions, but
the folder is called `Images/` and captions are in `captions.txt` (CSV). Rename `Images` to `Flicker8k_Dataset` and convert
`captions.txt` to the token format, or adapt the two paths in Section 2 of the notebook.

Citation: M. Hodosh, P. Young, J. Hockenmaier, "Framing image description as a ranking task," JAIR 47, 2013.
The images are for research use only (Flickr terms); do not commit them to GitHub.
