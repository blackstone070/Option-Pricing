# 📈 Option Pricing Engine & Visualizer

A quantitative finance tool built in **Python** to calculate the fair market value of European options. This project combines mathematical finance with a modern web interface to visualize how different market factors (The Greeks) impact option premiums.

##  Live Dashboard
The project includes a **Streamlit** web application for real-time Greeks calculation and price sensitivity analysis.

##  Key Features
*   **Black-Scholes Implementation:** Accurate pricing for European Call and Put options.
*   **Greeks Calculation:** Real-time computation of **Delta, Gamma, Theta, Vega, and Rho** to measure portfolio risk.
*   **Interactive Visualizations:** Dynamic heatmaps and line charts showing how Volatility ($\sigma$) and Time to Expiry ($T$) affect premiums.
*   **Sensitivity Analysis:** Understand "What-If" scenarios for different underlying asset prices.

##  Tech Stack
*   **Language:** Python 3.x
*   **Mathematics:** NumPy, SciPy (for cumulative distribution functions)
*   **Web Framework:** Streamlit
*   **Data Viz:** Matplotlib / Seaborn

##  Project Structure
*   `option_pricing/`: Core mathematical engine and logic.
*   `streamlit_app.py`: Interactive dashboard for user input and visualization.
*   `option_pricing_test.py`: Unit tests to ensure pricing accuracy against market benchmarks.

##  Installation & Usage
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd Option-Pricing
