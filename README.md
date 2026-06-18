# Solar Farm Project Finance Model

## Project Overview

This project is a renewable energy project finance model for a 10 MW solar farm, built in Microsoft Excel. The model assesses whether a solar project is financially viable based on electricity generation, PPA revenue, capital expenditure, operating costs, debt financing, cash flow forecasts, investment returns, sensitivity analysis, and model checks.

The model is designed to demonstrate practical Excel financial modelling ability in a renewable energy and infrastructure finance context.

---

## Excel Workbook

The completed Excel model is available in this repository:

**[Download the Excel Model](Solar_Farm_Project_Finance_Model.xlsx)**

---

## Key Model Outputs

| Metric | Base Case Result |
|---|---:|
| Project NPV | £3.70m |
| Project IRR | 13% |
| Equity NPV | £1.93m |
| Equity IRR | 19% |
| Minimum DSCR | 1.40x |
| Average DSCR | 1.95x |

Under the base-case assumptions, the project generates positive Project NPV, positive Equity NPV, an Equity IRR of around 19%, and a minimum DSCR of 1.40x. This indicates that the project is financially viable under the assumptions used.

---

## Model Structure

The workbook is structured into the following sections:

- Cover
- Inputs
- Revenue Forecast
- CAPEX and OPEX
- Debt Schedule
- Cash Flow Forecast
- Returns Summary
- Sensitivity Analysis
- Model Checks

---

## Key Features

The model includes:

- 20-year project life forecast
- 10 MW solar farm capacity assumption
- Capacity factor, degradation, and PPA pricing assumptions
- Annual electricity generation forecast
- Revenue forecast based on MWh generation and PPA price
- CAPEX and OPEX modelling
- Debt schedule with opening balance, interest expense, principal repayment, total debt service, and closing debt balance
- Project free cash flow calculation
- Equity cash flow calculation
- Project NPV and Project IRR
- Equity NPV and Equity IRR
- Debt Service Coverage Ratio calculation
- Minimum and average DSCR
- Downside, base case, and upside sensitivity scenarios
- Model checks for funding balance, debt repayment, revenue validity, Project NPV, Equity IRR, and DSCR risk

---

## Sensitivity Analysis

The model includes two sensitivity/scenario analyses.

### Equity IRR Sensitivity

| Scenario | PPA Price | CAPEX per MW | Equity IRR |
|---|---:|---:|---:|
| Downside | £63/MWh | £880,000 | 12.77% |
| Base Case | £70/MWh | £800,000 | 18.88% |
| Upside | £77/MWh | £720,000 | 26.60% |

### Minimum DSCR Sensitivity

| Scenario | Debt Percentage | Interest Rate | Minimum DSCR |
|---|---:|---:|---:|
| Downside | 75% | 8.00% | 1.10x |
| Base Case | 65% | 6.50% | 1.40x |
| Upside | 55% | 5.00% | 1.83x |

---

## Tools Used

- Microsoft Excel
- Financial modelling formulas
- Project finance logic
- Scenario analysis
- Sensitivity analysis
- Model checks

---

## Screenshots

### Cover

![Cover](Cover.png)

### Inputs

![Inputs](Inputs.png)

### Revenue Forecast

![Revenue Forecast](Revenue.png)

### Debt Schedule

![Debt Schedule](Debt_Schedule.png)

### Cash Flow Forecast

![Cash Flow Forecast](Cash_Flow.png)

### Returns Summary

![Returns Summary](Returns_Summary.png)

### Sensitivity Analysis

![Sensitivity Analysis](Sensitivity.png)

### Model Checks

![Model Checks](Model_Checks.png)

---

## Purpose

The purpose of this project is to demonstrate practical Excel financial modelling ability in a renewable energy project finance context. It combines physical energy generation assumptions with commercial pricing, cost modelling, debt financing, cash flow analysis, investment return metrics, and model validation checks.

---

## Limitations and Future Improvements

This is a simplified base-case project finance model. Future versions could include:

- Tax and depreciation
- Construction period drawdowns
- Debt sculpting
- Debt service reserve account
- Working capital
- Merchant power price exposure
- Inflation-linked revenue structures
- Panel replacement costs
- More detailed operating assumptions

---

## Status

Completed Excel project finance model with uploaded workbook, screenshots, sensitivity analysis, and model checks.
