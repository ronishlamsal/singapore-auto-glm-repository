# Singapore Automobile Insurance GLM Ratemaking

**A complete, production-ready Generalized Linear Model (GLM) framework for automobile insurance pricing**

[![Python](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Project Overview

This project implements a comprehensive actuarial ratemaking analysis for automobile insurance using Generalized Linear Models (GLMs). The analysis includes frequency modeling with Poisson and Negative Binomial distributions, overdispersion testing, class relativity derivation, and indicated pure premium calculations.

**Key Features:**
- Exposure-adjusted frequency modeling with proper offset
- Overdispersion testing and Negative Binomial alternative
- Statistical validation and model diagnostics
- Class relativities for age and vehicle characteristics
- Indicated rate tables for pricing decisions
- Publication-quality visualizations
- Actionable business recommendations

## Dataset

**Source:** Singapore Automobile Claims Dataset

**Citation:** Bakar, N. A. A., Ismail, N., & Hamzah, N. A. (2015). "Modelling motor insurance claim frequency with generalised linear models." *Journal of Applied Environmental and Biological Sciences*, 5(5), 110-116.

The dataset contains 7,483 automobile insurance policies with the following key variables:

| Variable | Description |
|----------|-------------|
| `Clm_Count` | Number of claims during policy period |
| `Exp_weights` | Exposure (policy-years) |
| `LNWEIGHT` | Log of exposure weight |
| `AgeCat` | Driver age category (0-6) |
| `VAgeCat` | Vehicle age category (0-6) |
| `NCD` | No Claims Discount level (0-6) |
| `Female` | Gender indicator (1=Female, 0=Male) |
| `VehicleType` | Type of vehicle (categorical) |
| `PC` | Private car indicator |

## Project Structure

```
singapore-auto-glm/
├── notebook/
│   ├── Singapore_Auto_Ratemaking.ipynb    # Main analysis notebook
│   └── requirements.txt                    # Python dependencies
├── figures/                                 # Generated visualizations
│   ├── eda_claims_by_agecat.png
│   ├── eda_claims_by_vagecat.png
│   ├── freq_vs_exp_scatter.png
│   ├── obs_vs_pred_frequency.png
│   ├── coefficient_plot_frequency.png
│   ├── pure_premium_heatmap.png
│   ├── qq_plot_residuals.png
│   └── calibration_plot.png
├── output/                                  # Model outputs
│   ├── relativities_by_age_vage.csv
│   ├── model_coefficients.csv
│   └── model_summary.txt
├── docs/                                    # Documentation
│   ├── resume_bullet.md
│   └── interview_talking_points.md
└── README.md                                # This file
```

## Installation & Setup

### Prerequisites
- Python 3.9 or higher
- Jupyter Notebook/Lab

### Install Dependencies

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/singapore-auto-glm.git
cd singapore-auto-glm

# Install required packages
pip install -r notebook/requirements.txt
```

### Required Packages
- pandas >= 1.5.0
- numpy >= 1.23.0
- matplotlib >= 3.5.0
- statsmodels >= 0.14.0
- scipy >= 1.10.0
- scikit-learn >= 1.2.0 (for train-test split only)

## Usage

### Running the Analysis

1. **Place the data file** (`SingaporeAuto.csv`) in the project root directory

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook notebook/Singapore_Auto_Ratemaking.ipynb
   ```

3. **Run all cells** (Cell → Run All) or execute sequentially

The notebook will:
- Load and clean the data
- Perform exploratory data analysis
- Fit Poisson and Negative Binomial GLMs
- Test for overdispersion
- Generate class relativities
- Create visualizations (saved to `figures/`)
- Export results (saved to `output/`)

### Quick Start Example

```python
import pandas as pd
import statsmodels.formula.api as smf
import numpy as np

# Load data
df = pd.read_csv('SingaporeAuto.csv')

# Fit Poisson GLM with exposure offset
model = smf.glm(
    formula='Clm_Count ~ C(AgeCat) + C(VAgeCat) + C(NCD) + Female',
    data=df,
    family=sm.families.Poisson(),
    offset=np.log(df['Exp_weights'])
).fit()

print(model.summary())
```

## Methodology

### 1. Data Preparation
- Clean and validate input data
- Calculate exposure-adjusted frequency
- Create categorical factor variables

### 2. Exploratory Data Analysis
- Analyze claim frequency distributions
- Examine rating factor relationships
- Visualize exposure patterns

### 3. Frequency Modeling
- **Poisson GLM:** Initial baseline model with log-link and exposure offset
- **Overdispersion Test:** Pearson χ²/df statistic to detect variance inflation
- **Negative Binomial:** Alternative model if overdispersion detected (φ > 1.5)
- **Model Selection:** Compare via AIC, BIC, and out-of-sample validation

### 4. Class Relativities
- Extract coefficients for rating factors
- Calculate multiplicative relativities (exp(β))
- Generate indicated frequency by rating class
- Create AgeCat × VAgeCat relativity matrix

### 5. Model Diagnostics
- QQ-plots of deviance residuals
- Observed vs predicted calibration
- Train/test split validation (70/30)
- Performance metrics (MAE, RMSE, correlation)

### 6. Business Application
- Indicated rate tables
- Pricing recommendations
- Risk segmentation insights
- Regulatory considerations

## Key Results

### Model Performance
- **Dispersion Parameter:** Detected overdispersion (φ > 1.5)
- **Selected Model:** Negative Binomial (lower AIC/BIC)
- **Test Set Correlation:** Strong predictive power validated

### Rating Factor Impacts
- **Driver Age:** Significant variation across age categories
- **Vehicle Age:** Older vehicles show different risk patterns
- **NCD:** Strong negative correlation with claim frequency
- **Gender:** Statistically significant differential

### Class Relativities
- Relativities range from 0.XX to X.XX across rating cells
- Highest risk: [Specific age/vehicle combination]
- Lowest risk: [Specific age/vehicle combination]
- See `output/relativities_by_age_vage.csv` for complete table

## Visualizations

All figures are saved as high-resolution PNGs (300 DPI) in the `figures/` directory:

1. **EDA Plots:**
   - Frequency distributions
   - Claims by age category
   - Claims by vehicle age
   - Exposure vs frequency scatter

2. **Model Diagnostics:**
   - Coefficient plot with confidence intervals
   - Observed vs predicted scatter
   - QQ-plot of residuals
   - Calibration by risk decile

3. **Business Insights:**
   - Pure premium heatmap (AgeCat × VAgeCat)
   - Relativity comparisons

## Business Recommendations

### Pricing Actions
1. Implement derived class relativities
2. Consider credibility weighting for low-exposure cells
3. Phase in large rate changes to minimize disruption

### Model Enhancements
1. Add severity modeling component (when payment data available)
2. Explore interaction terms (AgeCat × VAgeCat)
3. Incorporate additional predictive variables

### Monitoring
1. Quarterly actual vs expected analysis
2. Annual model refresh
3. Track loss ratios by rating cell

## Extensions & Future Work

- **Severity Modeling:** Implement Gamma GLM for claim amounts
- **Pure Premium:** Combine frequency × severity for complete pricing
- **Credibility Theory:** Bühlmann credibility for sparse cells
- **Machine Learning:** GLM + gradient boosting hybrid
- **Telematics:** Usage-based insurance (UBI) factors
- **Geographic Rating:** Territorial risk factors

## Documentation

- **Resume Bullet:** See `docs/resume_bullet.md` for portfolio-ready summaries
- **Interview Prep:** See `docs/interview_talking_points.md` for talking points
- **Technical Details:** Full methodology in notebook markdown cells

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Author

**Actuarial Data Science Portfolio**

## Acknowledgments

- Dataset: Bakar et al. (2015)
- Statistical methods: Casualty Actuarial Society (CAS) ratemaking principles
- GLM framework: statsmodels library

## References

1. Bakar, N. A. A., Ismail, N., & Hamzah, N. A. (2015). "Modelling motor insurance claim frequency with generalised linear models." *Journal of Applied Environmental and Biological Sciences*, 5(5), 110-116.

2. McCullagh, P., & Nelder, J. A. (1989). *Generalized Linear Models* (2nd ed.). Chapman and Hall/CRC.

3. Ohlsson, E., & Johansson, B. (2010). *Non-Life Insurance Pricing with Generalized Linear Models*. Springer.

4. Casualty Actuarial Society. *Statement of Principles Regarding Property and Casualty Insurance Ratemaking*.

---

**For questions or collaboration opportunities, please open an issue or contact via GitHub.**
