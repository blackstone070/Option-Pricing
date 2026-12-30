# Option Pricing: Three Models Compared

Prices European options with Black-Scholes, a binomial tree and Monte Carlo simulation, using stock data from Yahoo Finance. A Streamlit app lets you switch between the models.

## Results

Spot 100, strike 100, one year, 10% risk-free rate, 20% volatility:

| Model | Call | Put |
|---|---|---|
| Black-Scholes | 13.270 | 3.753 |
| Binomial tree, 1,000 steps | 13.268 | 3.751 |
| Monte Carlo, 10,000 paths | 13.237 | 3.680 |

The binomial tree lands within 0.003 of the closed-form price. Monte Carlo is further away because of sampling error, and because its paths take one step fewer than the days to maturity.

## Run it

```bash
git clone https://github.com/blackstone070/Option-Pricing.git
cd Option-Pricing
pip install numpy scipy pandas matplotlib yfinance streamlit
streamlit run streamlit_app.py
```

## Code

| Path | Contents |
|---|---|
| `option_pricing/base.py` | Shared model interface |
| `option_pricing/BlackScholesModel.py` | Closed-form price |
| `option_pricing/BinomialTreeModel.py` | Binomial tree |
| `option_pricing/MonteCarloStimulation.py` | Simulated price paths |
| `option_pricing/ticker.py` | Yahoo Finance data |
| `streamlit_app.py` | Web interface |

For Greeks and implied volatility, see [BSM_OPTION_PRICING_MODEL](https://github.com/blackstone070/BSM_OPTION_PRICING_MODEL).
