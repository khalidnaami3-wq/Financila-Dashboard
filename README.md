<h1 align="center">📈 Financial Toolkit Dashboard</h1>

<p align="center">
  <strong>A multi-page institutional investment management and quantitative analytics suite built with Streamlit, Financial Toolkit (<code>fintoolkit</code>), Yahoo Finance, and Kenneth French factor datasets — spanning global indices, Fama–French Carino attribution, portfolio optimization, peer benchmarking, and multi-leg options Greeks.</strong>
</p>

<p align="center">
  <a href="#-executive-overview"><b>Overview</b></a> •
  <a href="#-included-applications"><b>Applications</b></a> •
  <a href="#-interface-showcase"><b>Screenshots</b></a> •
  <a href="#-analytical--mathematical-models"><b>Methodology</b></a> •
  <a href="#-system-architecture"><b>Architecture</b></a> •
  <a href="#-repository-structure"><b>Structure</b></a> •
  <a href="#-installation--usage"><b>Setup</b></a> •
  <a href="#-license"><b>License</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B%20(DevContainer%203.11)-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/Streamlit-Multi--Page%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit Multi-Page App" />
  <img src="https://img.shields.io/badge/Analytics-fintoolkit%20%7C%20SciPy%20%7C%20Statsmodels-6366f1?style=for-the-badge" alt="fintoolkit SciPy Statsmodels" />
  <img src="https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge" alt="MIT License" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Market%20Data-Yahoo%20Finance%20%2B%20Kenneth%20French%20Library-0ea5e9?style=flat-square" alt="Yahoo Finance + Kenneth French" />
  <img src="https://img.shields.io/badge/Visualization-Altair%20%2B%20Streamlit%20Charts-f59e0b?style=flat-square" alt="Altair + Streamlit" />
  <img src="https://img.shields.io/badge/Optimization-Mean--Variance%20%26%20Risk%20Parity-14b8a6?style=flat-square" alt="Mean-Variance & Risk Parity" />
  <img src="https://img.shields.io/badge/Derivatives-Black--Scholes--Merton%2013%20Strategies-8b5cf6?style=flat-square" alt="Black-Scholes-Merton" />
</p>

---

## 📋 Executive Overview

**`Financial-Dashboard`** unifies five interactive investment management applications under a single `st.navigation` entrypoint (`main.py`), leveraging **`fintoolkit`** (`import toolkit as ftk`), **`yfinance`**, **`statsmodels`**, **`scipy`**, and **`altair`**.

Designed for portfolio managers, equity/fund analysts, and quantitative finance practitioners, the suite automates cross-currency global index monitoring, multi-factor return decomposition, constrained portfolio optimization, mutual fund peer attribution, and European option strategy Greeks visualization.

---

## 🧩 Included Applications

`main.py` organizes the five modules into three workspace categories:

| Category | Module | Page Title | Core Capabilities |
|---|---|---|---|
| **Market Analysis** | `indices.py` | **World Indices Monitor** | Tracks **47 global equity indices & FX rates** from `data/indices.csv` across `America` (7), `Asia` (13), `EMEA` (9), and `Currency` (18) tabs. Supports **Local** vs. any base-currency FX conversion (`ftk.convert_fx`), `As of` date selection, `MTD`/`QTD`/`YTD` Altair bar charts, country flag badges, and configurable `5–252` day sparklines. |
| **Market Analysis** | `factors.py` | **Fama–French Factor Analysis** | Regresses any Yahoo Finance ticker (default `ARKK`) against **Kenneth French factor datasets** (`ftk.get_famafrench_datasets`) with optional **Momentum (`WML`)** toggle. Searches all available datasets for **highest Adjusted $R^2$**, computes **Carino geometric factor attribution**, and plots cumulative wealth vs. factor-explained returns. |
| **Portfolio & Risk** | `portfolio.py` | **Portfolio Optimization** | Evaluates 10 multi-asset classes (`VFIAX`, `VSMAX`, `VTMGX`, `VEMAX`, `VBTLX`, `VWEAX`, `VTABX`, `VGSLX`, `IAU`, `BTC-USD`) across **7 weighting schemes** (`Equal Weight`, `Inverse Volatility`, bounded/no-short/unconstrained `Max. Sharpe`, `Min. Volatility`, `Risk Parity`), displays **Risk Contribution**, and overlays a 10-point **Efficient Frontier**. |
| **Portfolio & Risk** | `peers.py` | **Peer Group Analysis** | Benchmarks customizable fund lists (11 default funds vs. `^SP500TR`) over up to 20 years of monthly returns with URL query-parameter support (`?fund=...&benchmark=...`). Generates cumulative growth curves, Risk–Return & Tracking-Error scatters, `Rolling Period` / `By Year` / `By Quarter` / `By Month` / `By Fund` tables, and `ftk.summary` analytics. |
| **Derivatives** | `options.py` | **Option Strategies** | Interactive multi-leg strategy builder preloaded with **13 strategies** from `data/option_strategy.json` (`Covered Call`, `Protective Put`, `Collar`, `Bull Call/Put Spread`, `Bear Put Spread`, `Box Spread`, `Long/Short Straddle`, `Strangle`, `Iron Butterfly`, `Iron Condor`, `Put Call Parity`) plus live `st.data_editor` leg customization (`Call`, `Put`, `Stock`, `Debt`), payoff bounds, and `Delta`/`Gamma`/`Theta`/`Vega` curves. |

---

## 🖼️ Interface Showcase

<p align="center">
  <img src="./images/indices.png" alt="World Indices Monitor" width="48%" />
  <img src="./images/factors.png" alt="Fama-French Factor Analysis" width="48%" />
</p>
<p align="center">
  <em>Left: <b>World Indices Monitor</b> (<code>indices.py</code>) with FX-adjusted MTD/QTD/YTD returns and sparklines. Right: <b>Fama–French Factor Analysis</b> (<code>factors.py</code>) with Carino contribution decomposition.</em>
</p>

<p align="center">
  <img src="./images/portfolio.png" alt="Portfolio Optimization" width="48%" />
  <img src="./images/peers.png" alt="Peer Group Analysis" width="48%" />
</p>
<p align="center">
  <em>Left: <b>Portfolio Optimization</b> (<code>portfolio.py</code>) comparing 7 allocation weights, risk contributions, and the Efficient Frontier. Right: <b>Peer Group Analysis</b> (<code>peers.py</code>) tracking cumulative returns and active risk.</em>
</p>

<p align="center">
  <img src="./images/options.png" alt="Option Strategies Builder" width="75%" />
</p>
<p align="center">
  <em><b>Option Strategies</b> (<code>options.py</code>): Interactive multi-leg European option valuation and Black–Scholes–Merton Greeks across spot price.</em>
</p>

---

## 🧮 Analytical & Mathematical Models

### 1. Fama–French Multi-Factor Regression & Carino Attribution (`factors.py`)

Daily Yahoo Finance returns are compounded to Month-End (`PeriodIndex('M')`) and regressed in excess of the monthly risk-free rate $R_f$:

$$R_{p,t} - R_{f,t} = \alpha + \sum_{i} \beta_i F_{i,t} + \varepsilon_t$$

To reconcile arithmetic period factor attributions $a_{i,t} = \beta_i F_{i,t}$ with geometric cumulative portfolio returns $R_{\text{total}}$, `factors.py` applies **Carino logarithmic smoothing** (`ftk.carino`):

$$k_t = \frac{\text{carino}(R_{p,t})}{\text{carino}(R_{\text{total}})}, \qquad \text{Contribution}_i = \sum_t k_t \cdot a_{i,t}$$

### 2. Multi-Asset Portfolio Optimization (`portfolio.py`)

Given annualized sample return vector $\mu$ (`ftk.compound_return`) and annualized covariance matrix $\Sigma$ (`ftk.covariance`), `portfolio.py` solves and compares:
- **Minimum Volatility**: $\min_w \, w^\top \Sigma w$ (also traced across 10 target returns $\mu_{\text{target}}$ via `ftk.min_vol_at` for the Efficient Frontier)
- **Maximum Sharpe Ratio**: $\max_w \, \frac{w^\top \mu - r_f}{\sqrt{w^\top \Sigma w}}$ under three constraint regimes (custom `[min, max]` bounds, long-only $w_i \ge 0$, and unconstrained)
- **Risk Parity**: Equalizes marginal risk contributions $w_i \frac{(\Sigma w)_i}{\sqrt{w^\top \Sigma w}}$ across selected asset classes

### 3. Black–Scholes–Merton Option Strategies & Greeks (`options.py`)

For `EuropeanCall` and `EuropeanPut` legs with dividend yield $q$, risk-free rate $r$, volatility $\sigma$, and time to expiration $\tau$:

$$\Delta_{\text{call}} = e^{-q\tau} \Phi(d_1), \qquad \Delta_{\text{put}} = -e^{-q\tau} \Phi(-d_1), \qquad \Gamma = e^{-q\tau}\frac{\varphi(d_1)}{S\sigma\sqrt{\tau}}$$

$$\mathcal{V} = S e^{-q\tau} \varphi(d_1)\sqrt{\tau}, \qquad \Theta_{\text{call}} = -e^{-q\tau}\frac{S\varphi(d_1)\sigma}{2\sqrt{\tau}} - rKe^{-r\tau}\Phi(d_2) + qSe^{-q\tau}\Phi(d_1)$$

$$\Theta_{\text{put}} = -e^{-q\tau}\frac{S\varphi(d_1)\sigma}{2\sqrt{\tau}} + rKe^{-r\tau}\Phi(-d_2) - qSe^{-q\tau}\Phi(-d_1)$$

`options.py` also models linear **Stock** legs ($S e^{-q\tau}$) and risk-free **Debt** legs ($K e^{-r\tau}$) to demonstrate **Put–Call Parity** and covered/protective structures.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Sources["External & Local Data Sources"]
        YF["Yahoo Finance\n(via fintoolkit / yfinance)"]
        KF["Kenneth French Library\n(Fama-French Factors)"]
        CSV["data/indices.csv\n(47 Global Indices & FX)"]
        JSON["data/option_strategy.json\n(13 Preset Option Strategies)"]
    end

    subgraph Entry["Unified Router"]
        Main["main.py\nst.navigation Multi-Page Shell"]
    end

    subgraph Pages["Analytical Modules"]
        P1["indices.py\nFX Conversion & MTD/QTD/YTD"]
        P2["factors.py\nOLS Betas & Carino Attribution"]
        P3["portfolio.py\n7 Optimizers & Frontier"]
        P4["peers.py\nRolling Stats & Tracking Error"]
        P5["options.py\nMulti-Leg Greeks & Payoffs"]
    end

    CSV --> P1
    YF --> P1
    YF --> P2
    KF --> P2
    YF --> P3
    YF --> P4
    JSON --> P5

    Main --> P1
    Main --> P2
    Main --> P3
    Main --> P4
    Main --> P5
```

---

## 📂 Repository Structure

```text
Financial-Dashboard/
├── .devcontainer/
│   └── devcontainer.json          # Python 3.11 DevContainer configuration (port 8501)
├── data/
│   ├── indices.csv                # 47 tickers grouped by America, Asia, EMEA, and Currency
│   ├── option_strategy.json       # 13 multi-leg derivatives & parity templates
│   └── signature.md               # Page footer attribution snippet
├── images/
│   ├── factors.png                # Fama-French Factor Analysis screenshot
│   ├── indices.png                # World Indices Monitor screenshot
│   ├── options.png                # Option Strategies screenshot
│   ├── peers.png                  # Peer Group Analysis screenshot
│   └── portfolio.png              # Portfolio Optimization screenshot
├── .gitattributes                 # Git line-ending configuration
├── .gitignore                     # Python / venv / Jupyter ignore rules
├── LICENSE                        # MIT License
├── README.md                      # Project documentation
├── factors.py                     # Fama-French factor regression & Carino attribution page
├── indices.py                     # World indices & FX-adjusted performance monitor
├── main.py                        # Unified st.navigation multi-page entrypoint
├── options.py                     # Multi-leg Black-Scholes option strategy builder
├── peers.py                       # Mutual fund & ETF peer group benchmarking
├── portfolio.py                   # Multi-asset portfolio optimization & efficient frontier
├── requirements.txt               # Dependencies (streamlit, yfinance, fintoolkit, numpy, pandas, altair, statsmodels, scipy)
└── run.bat                        # Windows convenience launcher activating venv and running main.py
```

---

## 🚀 Installation & Usage

### Prerequisites

- **Python**: `3.9+` (Python `3.11` configured in `.devcontainer/devcontainer.json`)
- Active internet connection for Yahoo Finance and Kenneth French dataset downloads

### 1. Clone the Repository

```bash
git clone https://github.com/khalid-naami/Financial-Dashboard.git
cd Financial-Dashboard
```

### 2. Create a Virtual Environment & Install Dependencies

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Run the Unified Dashboard

```bash
streamlit run main.py
```

On Windows, once `venv` is created and dependencies are installed, you can also run `.\run.bat` (or double-click `run.bat`), which activates `venv` and executes `python -m streamlit run main.py`.

Individual pages can also be launched standalone if desired (for example, `streamlit run factors.py`, which is the default command in `.devcontainer/devcontainer.json`).

---

## 📡 Data Providers & Disclaimer

- **Market Prices & Historical Series**: Yahoo Finance (`yfinance` / `fintoolkit`)
- **Asset Pricing Factors**: Kenneth R. French Data Library (`ftk.get_famafrench_datasets`)
- **Country Flags**: Flagpedia (`flagpedia.net`) for index table thumbnails

> **Disclaimer**: All metrics, factor regressions, portfolio weights, and option valuations are provided strictly for analytical, research, and educational purposes and do not constitute financial or investment advice.

---

## 📜 License

Released under the **MIT License**. See [LICENSE](LICENSE) for full terms.
