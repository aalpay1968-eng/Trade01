# Trade01 Trading Platform

A professional trading platform built with FastAPI and React, following the Antigravity otonom development strategy.

## Features
- **TradingView-like UI**: High-performance charts using `lightweight-charts`.
- **Real-time Data**: Integrated with Yahoo Finance via `yfinance`.
- **Technical Indicators**: SMA, RSI, and more calculated on the fly.
- **Watchlist**: Interactive watchlist with live-ish updates.

## Tech Stack
- **Backend**: Python, FastAPI, yfinance, pandas-ta
- **Frontend**: React (Vite), lightweight-charts, Lucide-React

## How to Run
1. **Backend**:
   ```bash
   cd backend
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   python main.py
   ```
2. **Frontend**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## Development Strategy
This project is developed using the **Antigravity** strategy:
- Research-First approach.
- Autonomous agent-driven development.
- Performance-optimized Financial UI.
