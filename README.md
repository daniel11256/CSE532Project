# CSE 532 - Forecasting Electricity Demand in Tetouan City
Reproducing the tables, figures, and findings.

This CSE 532 project forecasts electricity demand one hour ahead in three distribution zones in Tetouan City, Morocco. I compared two persistence baselines, linear regression, and random forest. Using yesterday’s demand at the hour being forecast improved linear regression in all three zones.

## Files

- [workbook.ipynb](workbook.ipynb) contains the Python analysis, figures, and model comparisons.
- [tetuan.csv](tetuan.csv) contains the 2017 demand and weather readings recorded every 10 minutes. Data from Salam and El Hibaoui, [UCI Machine Learning Repository](https://doi.org/10.24432/C5B034), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Run the notebook in VS Code

1. Download or clone the repository and open the folder in VS Code. Keep the notebook and CSV in the same folder.
2. Install the **Python** and **Jupyter** extensions from Microsoft. In your Python environment, install the packages:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn jinja2 ipykernel
   ```

3. Open `workbook.ipynb`, choose that Python environment under **Select Kernel**, and click **Run All**. VS Code runs the notebook directly, so opening JupyterLab separately is optional.
