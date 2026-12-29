<h1 align="center">Hi, I'm Henning 👋</h1>

<p align="center">
  <strong>Applied Statistics · Financial Econometrics · Machine Learning</strong><br>
  I build tools to forecast how assets move together and test what those forecasts tell us about portfolio risk.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/henning-siept-dinkela/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge"></a>
  <a href="https://pypi.org/project/pybekks/"><img alt="pybekks on PyPI" src="https://img.shields.io/badge/PyPI-pybekks-087F80?style=for-the-badge&logo=pypi&logoColor=white"></a>
  <a href="https://github.com/BlankerHans/Neural-BEKK/blob/main/neural_bekk_masterthesis_dinkela.pdf"><img alt="Master's thesis PDF" src="https://img.shields.io/badge/Master%27s_thesis-PDF-475569?style=for-the-badge"></a>
</p>

## About me

I studied economics before earning my **M.Sc. in Applied Statistics** at the University of Göttingen. I work in banking, where my experience spans business intelligence and risk management.

My bachelor’s thesis asked whether Bitcoin functions as money. These days, I'm more interested in what happens to a portfolio when several markets move sharply at once.

## Featured projects

| Project | What I built | Methods & tools |
| --- | --- | --- |
| [**pybekks**](https://github.com/BlankerHans/pybekks) | A Python package for fitting BEKK-GARCH models and forecasting covariance matrices, with a C++20 core. | Python, C++, Eigen |
| [**Neural-BEKK**](https://github.com/BlankerHans/Neural-BEKK) | An out-of-sample comparison of classical, recurrent and hybrid models for forecasting Value at Risk and Expected Shortfall. | PyTorch, R |
| [**Blink Detection & Gaze Prediction**](https://github.com/BlankerHans/blink_detection) | A University of Göttingen project using deep learning to detect blinks and predict where a person is looking. | Deep learning |
| [**Bitcoin volatility**](https://github.com/BlankerHans/bachelor_thesis) | An empirical study of Bitcoin as money using an autoregressive distributed lag model to examine volatility. | Python, R |

### Can a neural network improve a risk forecast?

In my [master’s thesis](https://github.com/BlankerHans/Neural-BEKK#main-findings), three hybrid models had the lowest average loss in the main experiment. But the 90% model confidence set still contained almost every model I tested. That gap between **ranking first** and **convincingly beating a benchmark** is what keeps me interested in forecast evaluation.

## Technical Skills

| Area | Skills |
| --- | --- |
| Programming languages | Python, R, C++20, SQL |
| Financial econometrics | Volatility modelling, covariance forecasting, VaR and Expected Shortfall backtesting |
| Machine learning | Neural networks (PyTorch), gradient boosting (LightGBM, XGBoost), model evaluation (scikit-learn) |
| Data analysis & reporting | Polars, pandas, Power BI |
| Numerical computing | NumPy, Eigen |
| Development tools | Git, Jupyter |

<details>
<summary><strong>Try pybekks · Forecast five covariance matrices</strong></summary>

Install with `pip install pybekks` and run this example with simulated returns.

```python
import numpy as np
from pybekks import BEKKSpec, bekk_fit

returns = np.random.default_rng(42).standard_normal((2000, 2))
fit = bekk_fit(returns, BEKKSpec("bekk"), qml_se=True)
print(fit.forecast(horizon=5).Sig_t)
```

</details>
