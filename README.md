# Portfolio-Tracker
A multi-asset portfolio tracker for stocks, ETFs and gold
Item	------>Method / assumption
Purpose:	Data-driven long-only portfolio optimization using five years of monthly prices.
Source:	Uploaded Portfolio Prices.xlsx; daily last-price observations converted to month-end prices.
Window:	Nov 2021 to Nov 2026; 60 monthly return observations.
Expected return:	Geometric annualized return (CAGR) used for optimization; arithmetic annualized mean also reported.
Risk:	Sample standard deviation of monthly returns × SQRT(12).
Cash:	Modeled as a constant 4.5% annual return because no historical cash series was supplied.
Constraints:	Long-only; weights sum to 100%; maximum 35% per asset.
Important:	Historical estimates are backward-looking and do not guarantee future performance.
