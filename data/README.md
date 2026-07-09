# Datasets

This directory ships **`extracted_fingerless.zip`** — the **LMA Effort** dataset
(Kim, Neff, Lee; ACM TAP 2022) with the finger joints removed, giving the
**22-joint** skeleton the released checkpoints were trained on. On the first run,
`reproduce.py` extracts it and builds the dataset cache `lma_effort.pkl` here (the
extracted folder and the cache are not tracked in git; the zip is).

The original **LMA Effort Database** is released under **CC0 1.0** (public-domain
dedication, https://doi.org/10.7910/DVN/UHBESG), so this finger-removed derivative
is redistributed here under the same terms. Per the dataset authors' request:
*"The data used in this project was obtained from https://doi.org/10.7910/DVN/UHBESG."*

`reproduce.py` requires this 22-joint skeleton; if a dataset with a different
joint count is substituted, it stops with a clear message.

Datasets used in the paper and where to obtain them:

- **LMA Effort Dataset** — Kim et al., ACM TAP 2022. https://doi.org/10.1145/3473041
- **Bandai-Namco Research Motion Dataset 2** — Kobayashi et al., 2023.
  https://github.com/BandaiNamcoResearchInc/Bandai-Namco-Research-Motiondataset
- **Folk Dance Motion Capture** — Aristidou et al., JOCCH 2015.
  http://dancedb.cs.ucy.ac.cy/

Each dataset keeps its own license; see the respective source for terms.
