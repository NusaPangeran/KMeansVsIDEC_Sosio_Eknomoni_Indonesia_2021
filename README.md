# K-Means vs IDEC: Clustering Indonesian Regional Socio-Economic Indicators (2021)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25373485.svg)](https://doi.org/10.5281/zenodo.25373485)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NusaPangeran/KMeansVsIDEC_Sosio_Eknomoni_Indonesia_2021/blob/main/KMeansVsIDEC_Sosio_Eknomoni_Indonesia_2021.ipynb)

Code for the paper **"Comparing K-Means and Improved Deep Embedded Clustering on Indonesian Regional Socio-Economic Indicators"** (International Journal of Artificial Intelligence and Digital Transformation, 2026).

## Overview
Following the CRISP-DM methodology, this experiment compares K-Means and Improved Deep Embedded Clustering (IDEC) on five socio-economic indicators of 514 Indonesian regencies and municipalities (BPS-Statistics Indonesia, 2021): poverty percentage, regional GDP, life expectancy, mean years of schooling, and per capita expenditure.

The notebook covers:
- Preprocessing (log(1+x) for skewed features, Z-score standardization)
- Cluster cardinality selection (K = 2..10) with WCSS, Silhouette, Davies-Bouldin, Calinski-Harabasz
- K-Means (K-Means++, n_init = 50, random_state = 42)
- IDEC (autoencoder 5-32-16-2, pretraining, joint fine-tuning)
- Multi-seed ARI stability, Kruskal-Wallis tests, and a 3x3 IDEC sensitivity grid (27 runs)

## Dataset
Socio-Economic of Indonesia in 2021 (Danny Theodore, compiled from BPS):
https://www.kaggle.com/datasets/dannytheodore/socio-economic-of-indonesia-in-2021

The dataset is not redistributed in this repository. Download it from Kaggle and place the CSV file in the location expected by the notebook (see the data loading cell).

## How to run
**Option 1: Google Colab (recommended)**
1. Click the "Open in Colab" badge above.
2. Upload the dataset CSV to the Colab session.
3. Run all cells (Runtime > Run all).

**Option 2: Local**
```bash
git clone https://github.com/NusaPangeran/KMeansVsIDEC_Sosio_Eknomoni_Indonesia_2021.git
cd KMeansVsIDEC_Sosio_Eknomoni_Indonesia_2021
pip install -r requirements.txt
jupyter notebook KMeansVsIDEC_Sosio_Eknomoni_Indonesia_2021.ipynb
```

## Citation
If you use this code, please cite the archived version:
https://doi.org/10.5281/zenodo.25373485

## License
MIT License. See [LICENSE](LICENSE).
