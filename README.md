# Artificial Neural Networks Lab

Ten practical ANN labs using Python, NumPy, scikit-learn and Matplotlib. Each lab includes a Jupyter notebook, saved results and visualizations.

| Lab | Topic |
| --- | --- |
| 01 | Artificial neuron from scratch |
| 02 | Random, Xavier and He initialization |
| 03 | Forward propagation with NumPy |
| 04 | MSE, MAE and binary cross-entropy |
| 05 | Wine quality classification |
| 06 | Student exam performance prediction |
| 07 | Banknote authentication |
| 08 | Energy consumption prediction |
| 09 | Heart disease classification |
| 10 | Network intrusion detection |

## Run locally

Install Python 3.10 or newer, then run:

    python -m pip install -r requirements.txt
    python -m jupyter notebook

Open a notebook inside its lab folder and run the cells in order. Each folder includes a text or HTML output report and graphs. Dataset files are bundled where required.

Lab 06 uses synthetic student data. Lab 05 defines quality scores of 6 or above as the positive class. Lab 09 is an educational example and must not be used for clinical decisions.

## Dataset credits

- Cortez et al. [Wine Quality](https://doi.org/10.24432/C56S3T), UCI Machine Learning Repository.
- Lohweg, V. [Banknote Authentication](https://doi.org/10.24432/C55P57), UCI Machine Learning Repository.
- Candanedo, L. [Appliances Energy Prediction](https://doi.org/10.24432/C5VC8G), UCI Machine Learning Repository.
- Janosi et al. [Heart Disease](https://doi.org/10.24432/C52P4X), UCI Machine Learning Repository.
- [ISCX NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html), Canadian Institute for Cybersecurity, University of New Brunswick. Files obtained from the [defcom17 mirror](https://github.com/defcom17/NSL_KDD).
- M. Tavallaee, E. Bagheri, W. Lu and A. Ghorbani, “A Detailed Analysis of the KDD CUP 99 Data Set,” CISDA, 2009.

The UCI datasets are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The notebooks select and preprocess data for the exercises. NSL-KDD redistribution requires the citations above.
