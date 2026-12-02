# Forecast methods

**What:** pick and build a forecast method that fits the line being forecast, and know how accurate it is likely to be.

**When:** the request is a forecast, budget, plan or reforecast.

**Fills:** `build.md` sections 1, 5 and 7.

## Pick the method

| Method | How | Fits |
|---|---|---|
| **Run-rate plus known changes** | Recent actuals, plus or minus changes you know about (hires, contracts, price changes) | Stable lines, short horizons. The most common FP&A method |
| **Driver-based** | Forecast the drivers (units × price, heads × cost per head), then calculate | Lines with clear operational drivers. Good for scenarios |
| **Trend and seasonality** | Use the history's trend and its seasonal pattern | Lines with a stable history of 2+ years |
| **Statistical / ML** | Regression, exponential smoothing, ARIMA | Large, rich history. Needs testing against simpler methods |
| **Bottom-up** | Built from inputs by each owner (for example, by sales rep) | Budgets, when owner buy-in matters |

**Start simple.** A forecast method should beat a naive one (for example, "same as last year") before it is trusted (AI view, verify).

## Build rules

- **Inputs on the Inputs sheet,** each labelled with source and owner (`style/spreadsheets.md`).
- **Actuals and forecast clearly marked** in column headers: Act / Fcst.
- **Every assumption** has a source, an owner and a date.
- **Known changes listed one by one,** not buried in a growth %.

## Accuracy

- **Back-test:** how would this method have done on the last 6 to 12 months?
- **Measures:**
  - **MAPE** (mean absolute % error) for size of error.
  - **Bias** (average of forecast minus actual) for direction. Is it always too high or too low?
- **Track forecast vs. actual** every period once the forecast is in use.

## Uncertainty

Give a range, not just a point, using `sensitivity-and-scenarios.md`. Numeric ranges keep trust better than vague words (van der Bles et al. 2020).

## Source

- AFP FP&A guidance on driver-based planning.
- Forecast accuracy measures (MAPE, bias) are standard practice.
- Hyndman and Athanasopoulos, *Forecasting: Principles and Practice* (open textbook), for statistical methods and benchmarking against naive forecasts.
