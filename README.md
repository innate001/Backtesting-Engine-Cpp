# Event-Driven Backtesting Engine

A high-performance, modular simulation framework developed in C++ for the rigorous testing of quantitative trading strategies. Unlike vectorized backtesting, this engine utilizes an event-driven architecture to eliminate look-ahead bias and simulate the realistic temporal flow of market data, signal generation, and order execution.

## 🏛️ Architecture Overview
The engine is built on a decoupled, state-machine architecture where components communicate via a centralized Event Queue. This design ensures that the strategy only "sees" data as it would arrive in a live trading environment.

* Event Loop: A central dispatcher managing the lifecycle of Market, Signal, Order, and Fill events.
* Data Handler: An extensible interface for streaming historical OHLCV data into the system bar-by-bar, ensuring no future data is leaked to the strategy.
* Strategy Engine: A modular sandbox for implementing quantitative signals (e.g., Mean Reversion, Momentum) by consuming market events and emitting trade signals.
* Portfolio Manager: Tracks positions, calculates equity curves, and applies risk management logic (Position Sizing, Stop-Loss) before routing orders.
* Execution Handler: A simulated "Broker" layer that converts orders into fills, allowing for the integration of slippage and transaction cost models.

## 🚀 Technical Highlights
* Low-Latency Design: Engineered in C++ to minimize computational overhead during large-scale historical simulations across multiple symbols.
* Deterministic Simulation: Designed to ensure that backtest results are perfectly reproducible, a critical requirement for institutional alpha research.
* Technical Indicator Integration: Built-in support for TA-Lib, enabling high-speed calculation of technical overlays and oscillators.
* Object-Oriented Design: Utilizes Polymorphism and Inheritance to allow for hot-swappable strategy modules and custom data providers.

## 🛠️ Tech Stack
* Language: C++
* Libraries: TA-Lib (Technical Analysis), custom CSV parsing logic.
* Build Tools: GNU Make
* Environment: Linux/G++

## 📊 Quantitative Capabilities
* Real-time PnL Attribution: Continuous tracking of realized and unrealized gains throughout the simulation.
* Risk Metrics Framework: Provides the foundation for calculating Sharpe Ratio, Max Drawdown, and Win/Loss ratios.
* Extensibility: Modular code structure allows for future integration of Level 2 (Order Book) data and Monte Carlo stress testing.

## ⚙️ Getting Started

### Prerequisites
* C++ Compiler (GCC/Clang)
* TA-Lib installed on your system

### Installation
```
git clone https://github.com/your-username/event-driven-backtester.git
cd event-driven-backtester
```

# Build the project
```
make
```
### Usage
Define your strategy by inheriting from the Strategy base class and execute:
```
./backtest --data data/market_data.csv --strategy MyAlphaStrategy
```
