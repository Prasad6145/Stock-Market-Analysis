# 📈 Stock Market Analysis with Technical Indicators

This project is an interactive web application for analyzing stocks using popular **technical indicators** such as SMA, EMA, MACD, RSI, Bollinger Bands, Stochastic Oscillator, CMF, and CCI.  
It is built with **Python, Gradio, Plotly, and Yahoo Finance API** and deployed on **Render**.  

👉 **Live Demo**: [Stock Market Analysis App](https://stock-market-analysis-4les.onrender.com/)

---

## 🚀 Features
- Fetch stock data directly from Yahoo Finance (`yfinance`)
- Interactive plots using **Plotly**
- Technical indicators implemented:
  - Simple Moving Average (SMA)
  - Exponential Moving Average (EMA)
  - MACD (Moving Average Convergence Divergence)
  - RSI (Relative Strength Index)
  - Bollinger Bands
  - Stochastic Oscillator
  - Chaikin Money Flow (CMF)
  - Commodity Channel Index (CCI)
- Customizable **signal sensitivity slider (1–10)**:
  - Lower values = more signals (short-term trading)
  - Higher values = fewer, stronger signals (long-term investing)
- Beautiful **Gradio UI** with checkboxes for selecting indicators
- Buy/Sell signals displayed directly on the price chart
- Time range navigation with zoom and filters

---

## 🛠️ Tech Stack
- **Python 3.9+**
- [Gradio](https://gradio.app/) - Interactive UI
- [Plotly](https://plotly.com/python/) - Interactive charts
- [yfinance](https://pypi.org/project/yfinance/) - Stock market data
- **Numpy, Pandas** - Data analysis

---

## 📦 Installation

Clone the repo:

```bash
git clone https://github.com/<your-username>/stock-market-analysis.git
cd stock-market-analysis
python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows

Create a virtual environment and install dependencies:

pip install -r requirements.txt

Run locally:

python app.py

🌐 Deployment

This app is deployed on Render.
Render automatically detects Python projects with requirements.txt and runs the app.
Make sure to bind Gradio to the correct host and port:

demo.launch(server_name="0.0.0.0", server_port=int(os.environ.get("PORT", 7860)))


📊 Usage

Enter a stock ticker symbol (e.g., AAPL, NVDA, MSFT)

Select a date range

Choose which indicators you want to analyze

Adjust Signal Sensitivity (1 = short-term, 10 = long-term)

Click Analyze Stock

View interactive chart with buy/sell signals

🎯 Example Strategies

Day Trading: Sensitivity 1–3 with multiple indicators

Swing Trading: Sensitivity 4–6 with 3–4 indicators

Long-term Investing: Sensitivity 7–10 focusing on trend indicators

📌 Live Demo

🔗 Stock Market Analysis App
