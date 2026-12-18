
## Requirements

- **Python 3.12** 
- **Jupyter Notebook** 
- **Libraries**:`numpy`, `scipy`, `pandas`, `matplotlib`, `plotly`, `wfdb`, `statsmodels`, `pingouin`,

## Setup

```bash
git clone [https://github.com/ariannabriuglia/BRS-estimation-by-the-sequence-method-with-delayed-signals.git](https://github.com/ariannabriuglia/BRS-estimation-by-the-sequence-method-with-delayed-signals.git)
cd BRS-estimation-by-the-sequence-method-with-delayed-signals
pip install numpy scipy pandas matplotlib plotly wfdb statsmodels pingouin jupyter
```

## Dataset

The dataset folder is already included in the repository (`physiologic-response-to-changes-in-posture-1.0.0/`). Make sure the data path variable at the top of the notebook points to this folder if you move it.

link: https://physionet.org/content/prcp/1.0.0/

## Run

Launch Jupyter and open `Project.ipynb`, then run all cells

## Documentation

This project was developed based on the following reference paper:

  - Martínez-García, P., Lerma, C., & Infante, O. (2012). Baroreflex sensitivity estimation by the sequence method with delayed signals. Clinical Autonomic Research, 22(6), 289-297: https://doi.org/10.1007/s10286-012-0173-7 