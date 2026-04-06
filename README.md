# Political Affiliation Detection in French Electoral Manifestos

A comparative study of TF-IDF and CamemBERT for classifying French *professions de foi* (electoral manifestos) into 6 political families, using the [Archelec corpus](https://www.sciencespo.fr/cevipof/fr/content/archelec.html) (Sciences Po / Internet Archive, 1958–1993).

## Results

| Model | Input | Accuracy | Macro F1 |
|---|---|---|---|
| TF-IDF + LR | Full text | 0.94 | 0.93 |
| TF-IDF + LR | 1500 chars | 0.90 | 0.87 |
| CamemBERT | 1500 chars | 0.91 | — |
| TF-IDF + LR | Masked 1500 chars | 0.86 | 0.82 |
| CamemBERT | Masked 1500 chars | 0.90 | — |


## Data

The raw corpus is not included in this repository due to file size.

1. Download the Archelec dataset from the [Internet Archive](https://archive.org) or Sciences Po
2. Place the source CSV as `data/archelec_avec_textes.csv`
3. Run Section 2 of the notebook to generate `data/archelec_final.csv` (~15 300 documents after filtering)

## Setup

```bash
pip install -r requirements.txt
```

CamemBERT fine-tuning requires a GPU. The notebook auto-detects CUDA, Apple Silicon (MPS), or CPU. For full training, Google Colab with a T4 GPU is recommended (~45 min per run).

## Structure

```
archelec_classification.ipynb   # Main notebook
report.tex / report.md          # NeurIPS-format report
figures/                        # Generated plots
requirements.txt
```

## Political families

| Family | N |
|---|---|
| Gauche radicale (PCF, LCR, …) | 6 579 |
| Gauche (PS, MRG, …) | 3 253 |
| Centre-droite (UDF, MRP, …) | 2 590 |
| Droite (RPR, …) | 1 395 |
| Extrême droite (FN, …) | 1 056 |
| Écologie (Verts, GE, …) | 427 |
