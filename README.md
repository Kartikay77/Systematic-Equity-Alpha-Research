# Systematic Equity Alpha Research

An end-to-end quantitative equity research framework for cross-sectional stock selection, combining traditional financial factors, SEC fundamental data, machine learning, walk-forward backtesting, market-neutral portfolio optimization, Fama-French factor attribution, transaction cost modeling, and survivorship bias assessment.

## 1. Research Objective

This project investigates whether economically motivated equity factors and machine learning models can generate persistent, out-of-sample predictive signals for systematic long/short equity portfolios.

The research addresses the following questions:

- Do momentum, reversal, volatility, liquidity, value, and quality factors predict future cross-sectional equity returns?
- Can machine learning improve upon traditional factor-based stock selection?
- Do fundamental financial variables provide incremental predictive value?
- How do portfolio neutrality constraints affect investment performance?
- Are observed returns robust to transaction costs, market regimes, and historical universe restrictions?
- Does estimated alpha remain statistically significant after controlling for systematic risk exposures and multiple hypothesis testing?

## 2. Research Highlights

| Research Component | Scope |
|---|---:|
| Equity research universe | 40 US equities |
| Research period | 2015–2026 |
| Initial stock-month observations | 5,720 |
| Historically eligible stock-month observations | 5,694 |
| Historical membership snapshots | 765 |
| Historical membership observations | 72,079 |
| Historical constituent ticker symbols | 792 |
| SEC annual fundamental records | 561 |
| Companies with SEC fundamental records | 36 |
| Cross-sectional alpha factors | 9 |
| Stock selection models | 3 |
| Portfolio construction methodologies | 3 |
| Completed out-of-sample months | 117 |
| Transaction cost scenarios | 36 |
| Fundamental feature ablation configurations | 36 |
| Bootstrap iterations for IC inference | 5,000 |

Historical membership data covers a substantially broader universe than the available 40-stock pricing sample.

## 3. Research Architecture

```mermaid
flowchart TD
    A[Historical Equity Prices] --> D[Data Ingestion and Validation]
    B[SEC Fundamental Data] --> D
    C[Historical Index Membership] --> D
    D --> E[Financial Feature Engineering]
    E --> F[Cross-Sectional Factor Ranking]
    F --> G[Traditional Factor Model]
    F --> H[Ridge Regression]
    F --> I[Gradient Boosting]
    G --> J[Walk-Forward Validation]
    H --> J
    I --> J
    J --> K[Long/Short Portfolio Construction]
    K --> L[Risk and Neutrality Constraints]
    L --> M[Transaction Cost Modeling]
    M --> N[Performance Evaluation]
    N --> O[Statistical Significance Testing]
    N --> P[Fama-French Attribution]
    N --> Q[Robustness and Bias Assessment]
    O --> R[Research Findings]
    P --> R
    Q --> R
```

## 4. Data Sources

| Data Source | Purpose |
|---|---|
| [Yahoo Finance](https://finance.yahoo.com/) | Historical adjusted equity prices, trading volumes, and market benchmark data |
| [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | Annual financial statements and filing-date information |
| [Kenneth French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html) | Fama-French risk factors and momentum attribution |
| [Historical S&P 500 Constituents](https://github.com/fja05680/sp500) | Historical index membership and survivorship bias assessment |

### Data Processing

- Historical equity price ingestion and validation.
- Missing-value and duplicate-record assessment.
- Monthly cross-sectional panel construction.
- Historical index membership alignment.
- SEC filing-date-aware fundamental data integration.
- Cross-sectional feature normalization using percentile ranks.
- Forward-return alignment with explicit signal and execution dates.

## 5. Cross-Sectional Alpha Factor Engineering

Nine economically motivated factors were constructed across five major factor categories.

| Category | Factor | Economic Motivation |
|---|---|---|
| Momentum | 12–1 Month Momentum | Persistence in intermediate-term returns |
| Momentum | 6–1 Month Momentum | Recent intermediate-term price trends |
| Reversal | 1-Month Reversal | Short-term price correction |
| Risk | Low Volatility | Low-risk equity anomaly |
| Liquidity | Dollar Volume Proxy | Trading liquidity and investability |
| Value | Book-to-Price | Relative valuation against book equity |
| Value | Earnings Yield | Earnings relative to market valuation |
| Quality | Return on Equity | Corporate profitability and capital efficiency |
| Quality | Gross Profitability | Operating profitability relative to assets |

Fundamental variables are derived from SEC financial filings and aligned with their estimated public availability dates to reduce look-ahead bias.

### Factor Predictive Power

![Factor Predictive Power](Media/03_factor_predictive_power.png)

Individual factors are evaluated using out-of-sample cross-sectional Spearman Rank Information Coefficients (Rank IC).

The results demonstrate heterogeneous predictive performance across factors, highlighting the importance of empirical validation rather than assuming that established factor premiums will persist in every sample.

## 6. Machine Learning and Alpha Modeling

Three complementary stock selection approaches are implemented and benchmarked.

### Traditional Factor Model

- Cross-sectional percentile ranking.
- Equal-weight composite factor scores.
- Economically interpretable stock selection.

### Ridge Regression

- Regularized linear return prediction.
- Estimation of relationships between financial features and forward returns.
- Improved control of coefficient instability and multicollinearity.

### Histogram-Based Gradient Boosting

- Nonlinear machine learning return prediction.
- Modeling of feature interactions.
- Comparison against traditional and regularized linear approaches.

## 7. Walk-Forward Backtesting

A chronological walk-forward methodology is implemented to approximate the information available at each historical portfolio formation date.

Key design features:

- Minimum 24 completed monthly observations for model training.
- Rolling training windows of up to 60 months.
- Monthly out-of-sample predictions and portfolio rebalancing.
- Prior-trading-day signal generation.
- Month-end portfolio execution.
- Forward-return label availability checks.
- Exclusion of incomplete forward-return periods.

### Cumulative Net Returns

![Cumulative Net Returns](Media/01_cumulative_net_returns.png)

### Portfolio Drawdown

![Portfolio Drawdown](Media/02_portfolio_drawdown.png)

These figures represent an initial exploratory backtest using a fixed ticker sample. Subsequent research incorporates fundamental data, portfolio neutrality constraints, and historical membership restrictions.

## 8. Portfolio Construction and Risk Management

Three systematic long/short portfolio construction methodologies are evaluated.

| Portfolio Methodology | Description |
|---|---|
| Dollar Neutral | Balances long and short dollar exposure |
| Beta Neutral | Reduces estimated systematic market beta exposure |
| Sector and Beta Neutral | Controls both sector concentration and estimated market beta |

The framework incorporates:

- Cross-sectional stock ranking.
- Long/short portfolio formation.
- Portfolio gross exposure controls.
- Rolling market beta estimation.
- Sector exposure constraints.
- Portfolio weight optimization.
- Turnover measurement.
- Drawdown and volatility analysis.
- Transaction costs and short-borrowing assumptions.

Estimated neutrality constraints are evaluated at portfolio formation and do not guarantee zero realized market exposure.

## 9. Fundamental-Enhanced Alpha Research

SEC financial statement data is integrated into the price-based research framework to evaluate the incremental contribution of fundamental value and quality characteristics.

The research compares:

- Price-only factors.
- Price and fundamental factors.
- Traditional composite factor models.
- Regularized regression models.
- Nonlinear machine learning models.
- Alternative portfolio neutrality constraints.

![Fundamental Strategy Comparison](Media/04_fundamental_strategy_comparison.png)

The results indicate that fundamental information can improve some Ridge Regression configurations, although improvements are not consistent across all models and portfolio methodologies.

## 10. Historical Universe and Survivorship Bias

Historical S&P 500 membership data is used to investigate the limitations of selecting stocks retrospectively from a fixed universe.

### Retrospective Membership Selection Bias

![Membership Selection Bias](Media/05_membership_selection_bias.png)

The historical membership analysis identifies an average retrospective constituent exclusion rate of approximately **21.61%**.

This represents historical membership exclusion, not a direct estimate of return bias. It may also reflect ticker changes and other identifier inconsistencies.

### Historical Universe Coverage

![Historical Universe Coverage](Media/06_historical_universe_coverage.png)

The available 40-stock research sample covers approximately **7.9%** of the historical S&P 500 universe on average.

### Historical Membership-Restricted Backtest

![Historical Universe Backtest](Media/07_historical_universe_backtest.png)

Portfolio performance is compared between:

- A fixed equity research universe.
- A historical membership-restricted version of the available equity sample.

Historical membership filtering improves research realism but does not fully eliminate survivorship bias because comprehensive historical pricing and delisting-return data are unavailable.

## 11. Market Regime Analysis

Investment strategy performance is evaluated across different market environments using trailing market benchmark returns to classify bull and bear regimes.

![Market Regime Performance](Media/08_market_regime_performance.png)

This analysis examines:

- Strategy sensitivity to changing market conditions.
- Relative performance across bull and bear markets.
- Dependence on systematic market environments.
- Stability of investment signals across market regimes.

The number of observations differs across regimes, limiting the strength of regime-specific statistical conclusions.

## 12. Transaction Cost Sensitivity

Portfolio performance is stress-tested under four one-way transaction cost assumptions.

| Scenario | One-Way Transaction Cost |
|---|---:|
| Frictionless trading assumption | 0 bps |
| Base case | 10 bps |
| Moderate transaction costs | 25 bps |
| High transaction costs | 50 bps |

An annual short-borrowing cost assumption of 50 basis points is also incorporated.

![Transaction Cost Sensitivity](Media/09_transaction_cost_sensitivity.png)

The analysis demonstrates the importance of portfolio turnover and implementation costs when assessing the economic viability of systematic equity strategies.

## 13. Fundamental Factor Ablation

Feature-group ablation experiments isolate the incremental contribution of fundamental value and quality signals.

Four feature configurations are evaluated:

1. Price Only
2. Price + Value
3. Price + Quality
4. Price + Value + Quality

Across three models and three portfolio methodologies, this produces **36 experimental configurations**.

![Fundamental Factor Ablation](Media/10_fundamental_factor_ablation.png)

The exploratory results suggest that value features can improve certain regularized regression configurations, while additional quality features do not consistently improve performance.

## 14. Statistical Inference and Factor Attribution

The research framework incorporates statistical procedures to distinguish potential investment signals from sampling noise.

### Statistical Significance

- Spearman Rank Information Coefficient.
- Information Coefficient significance testing.
- Newey-West heteroskedasticity and autocorrelation-consistent standard errors.
- Moving-block bootstrap inference.
- 95% confidence intervals.
- Paired strategy return comparisons.
- Holm multiple hypothesis testing correction.

### Fama-French Factor Attribution

Portfolio returns are analyzed against established systematic risk factors.

| Factor | Description |
|---|---|
| MKT-RF | Market excess return |
| SMB | Size premium |
| HML | Value premium |
| RMW | Profitability premium |
| CMA | Investment premium |
| MOM | Momentum premium |

The regression framework estimates factor exposures and risk-adjusted alpha using HAC standard errors.

## 15. Final Out-of-Sample Results

The following results represent the fundamental-enhanced, historical membership-restricted research sample over 117 completed out-of-sample months.

| Model | Portfolio | Annualized Net Return | Annualized Volatility | Sharpe Ratio | Maximum Drawdown |
|---|---|---:|---:|---:|---:|
| Traditional Factor | Dollar Neutral | -5.45% | 9.19% | -0.56 | -45.78% |
| Traditional Factor | Beta Neutral | -2.75% | 6.90% | -0.37 | -31.99% |
| Traditional Factor | Sector & Beta Neutral | -1.44% | 5.80% | -0.22 | -26.00% |
| Ridge Regression | Dollar Neutral | **2.87%** | 12.23% | **0.29** | -19.60% |
| Ridge Regression | Beta Neutral | 0.37% | 7.66% | 0.09 | -15.22% |
| Ridge Regression | Sector & Beta Neutral | 0.45% | 4.91% | 0.12 | -18.29% |
| Gradient Boosting | Dollar Neutral | -2.78% | 8.08% | -0.31 | -31.13% |
| Gradient Boosting | Beta Neutral | -2.42% | 6.41% | -0.35 | -25.86% |
| Gradient Boosting | Sector & Beta Neutral | -0.83% | 4.50% | -0.16 | -12.71% |

All results are hypothetical historical research outcomes after modeled implementation costs, not realized investment returns.

## 16. Key Research Findings

- Ridge Regression demonstrated stronger historical performance than the traditional factor composite and nonlinear gradient boosting approaches within the evaluated sample.
- The fundamental-enhanced Ridge dollar-neutral portfolio generated an annualized net return of approximately **2.87%**.
- The exploratory price-plus-value Ridge dollar-neutral configuration generated an annualized net return of approximately **5.10%**.
- Portfolio neutrality constraints reduced volatility in several configurations, although they also changed return characteristics.
- Transaction costs materially reduced the economic attractiveness of higher-turnover strategies.
- Historical membership restrictions affected estimated strategy performance, demonstrating the importance of universe construction.
- Fundamental feature effectiveness varied across models and portfolio construction methodologies.
- None of the nine evaluated strategy improvements remained statistically significant after Holm multiple testing correction.
- No evaluated strategy demonstrated statistically significant factor-adjusted alpha after multiple testing correction.

The results do not establish persistent or investable alpha. They instead demonstrate the importance of rigorous validation, economic interpretation, implementation costs, and research reproducibility.

## 17. Research Limitations and Future Extensions

| Research Limitation | Future Extension |
|---|---|
| Limited 40-stock research universe | Expand coverage across US and global equities |
| Residual survivorship bias | Incorporate comprehensive point-in-time security data |
| Missing delisting returns | Integrate delisting-aware total-return datasets |
| Incomplete fundamental coverage | Expand annual and quarterly financial statement data |
| Approximate historical market capitalization | Incorporate verified historical shares outstanding |
| Static sector classifications | Introduce point-in-time industry classifications |
| Simplified transaction cost model | Incorporate market impact, bid-ask spreads, and liquidity constraints |
| Exploratory model comparisons | Introduce an untouched final holdout period |
| Limited alternative data | Explore NLP-based earnings call and financial filing signals |
| Limited statistical evidence | Extend research coverage and independent validation |

## Technology Stack

### Programming and Data Processing
- Python
- NumPy
- Pandas
- SciPy
- Requests

### Machine Learning
- Scikit-learn
- Ridge Regression
- Histogram-Based Gradient Boosting
- Feature Engineering
- Walk-Forward Model Validation

### Quantitative Finance
- Cross-Sectional Alpha Research
- Systematic Equity Investing
- Factor Investing
- Long/Short Portfolio Construction
- Portfolio Optimization
- Market Risk Modeling
- Fama-French Attribution
- Transaction Cost Modeling

### Statistical Research
- Statsmodels
- Spearman Rank Correlation
- Newey-West HAC Estimation
- Bootstrap Inference
- Multiple Hypothesis Testing
- Statistical Significance Analysis

### Visualization and Research Environment
- Matplotlib
- Jupyter Notebook
- Google Colab

## Repository Structure

```text
Systematic-Equity-Alpha-Research/
│
├── README.md
├── Systematic_Equity_Alpha_Research.ipynb
├── systematic_equity_alpha_research.py
│
└── Media/
    ├── 01_cumulative_net_returns.png
    ├── 02_portfolio_drawdown.png
    ├── 03_factor_predictive_power.png
    ├── 04_fundamental_strategy_comparison.png
    ├── 05_membership_selection_bias.png
    ├── 06_historical_universe_coverage.png
    ├── 07_historical_universe_backtest.png
    ├── 08_market_regime_performance.png
    ├── 09_transaction_cost_sensitivity.png
    └── 10_fundamental_factor_ablation.png
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Kartikay77/Systematic-Equity-Alpha-Research.git
cd Systematic-Equity-Alpha-Research
```

Install the core dependencies:

```bash
pip install numpy pandas scipy scikit-learn matplotlib statsmodels yfinance requests jupyter
```

Launch the research notebook:

```bash
jupyter notebook Systematic_Equity_Alpha_Research.ipynb
```

Execute the notebook sections sequentially to reproduce the research pipeline.

Internet access is required to retrieve external financial datasets. Configure the SEC API user-agent with your own contact information before retrieving fundamental records.

Results may vary as external data sources are updated.

## Author

**Kartikay Gupta**

Master of Science in Computer Science  
University of Massachusetts Amherst

Research Interests:
Quantitative Finance, Systematic Investing, Machine Learning, Alpha Research, Portfolio Optimization, and Financial Data Engineering.

[GitHub](https://github.com/Kartikay77) | [LinkedIn](https://www.linkedin.com/in/kartikaygupta11/)

## Disclaimer

This independent project is intended exclusively for educational and quantitative research purposes. It is not affiliated with any investment management firm.

The reported results are hypothetical, subject to data and modeling limitations, and do not constitute investment advice or evidence of future investment performance.
