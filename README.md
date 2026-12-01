# EX-KAN for Explainable Real Estate Forecasting

**From prediction to explanation for price–volume dynamics in real estate market**

EX-KAN uses recent prices and transaction volumes to forecast both series in Australian suburbs. It uses model derivatives to show how each lagged input influences a predicted price.

Dat Le, Sutharshan Rajasegarar, Wei Luo, Thanh Thi Nguyen and Maia Angelova. *Interface Focus*, 16(3), 20250069 (2026).

[Published article](https://royalsocietypublishing.org/rsfs/article/16/3/20250069/483121/From-prediction-to-explanation-for-price-volume) · [DOI 10.1098/rsfs.2025.0069](https://doi.org/10.1098/rsfs.2025.0069) · [Open full text](https://publications.aston.ac.uk/id/eprint/49441/1/From_prediction_to_explanation_for_price_volume_dynamics_in_real_estate_market.pdf)

## Method walkthrough

![EX-KAN aligns monthly data, builds six price and six volume lags, learns nonlinear features, forecasts three horizons and computes price elasticities.](ex-kan-method.gif)

EX-KAN combines six price lags and six volume lags for each suburb-month and evaluates forecasts at 3, 6 and 12 months. Jacobian derivatives are converted to elasticities, which describe the local percentage response of predicted price to a 1% change in one lagged input, holding the other inputs fixed. The analysis compares these model sensitivities across horizons and price regimes.

## Data

This repository contains the two processed matrices described in Section 4.1 of the paper and a schematic walkthrough of the method. The loading example below checks the alignment and restores the monthly index.

| File | Contents |
| --- | --- |
| [price_cleaned.csv](price_cleaned.csv) | Monthly real estate price observations |
| [volume_cleaned.csv](volume_cleaned.csv) | Monthly transaction-volume observations |

Each file has 256 monthly rows and the same 1,826 suburb columns in the same order. Dates are implicit in the row order, from January 2003 through April 2024.

### Load the aligned series

Clone or download the repository, install pandas with `python -m pip install pandas`, and run this from the repository root.

```python
import pandas as pd

price = pd.read_csv("price_cleaned.csv")
volume = pd.read_csv("volume_cleaned.csv")

if price.shape != (256, 1826) or volume.shape != price.shape:
    raise ValueError("Unexpected dimensions for the monthly suburb panels")

if not price.columns.equals(volume.columns):
    raise ValueError("Price and volume suburb columns do not match")

months = pd.period_range("2003-01", "2024-04", freq="M", name="month")
price.index = months
volume.index = months

print(price.iloc[:3, :3])
print(volume.iloc[:3, :3])
```

## Citation

Cite the article when using the dataset or method. GitHub can export the reference from [CITATION.cff](CITATION.cff).

```bibtex
@article{le2026exkan,
  author  = {Le, Dat and Rajasegarar, Sutharshan and Luo, Wei and
             Nguyen, Thanh Thi and Angelova, Maia},
  title   = {From prediction to explanation for price--volume dynamics in real estate market},
  journal = {Interface Focus},
  year    = {2026},
  volume  = {16},
  number  = {3},
  pages   = {20250069},
  doi     = {10.1098/rsfs.2025.0069},
  url     = {https://doi.org/10.1098/rsfs.2025.0069}
}
```
