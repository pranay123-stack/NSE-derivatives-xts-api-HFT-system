> ### ⚠️ Design specification — not implemented
>
> **This repository contains a design document only. There is no source code here.**
>
> Everything below describes an intended architecture. Any performance figure, benchmark,
> latency target, throughput number or Sharpe ratio in this document is a **design target
> that has never been measured**, not a result. Installation and usage instructions
> describe files that do not exist in this repository.
>
> It is published as a specification and planning artefact. For systems that are actually
> built and tested, see
> **[low-latency-execution-systems](https://github.com/pranay123-stack/low-latency-execution-systems)**.

---

# NSE Derivatives XTS API HFT System

[![C++](https://img.shields.io/badge/C++-20-00599C?style=flat&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![XTS](https://img.shields.io/badge/XTS-Symphony-00A86B?style=flat)](https://symphonyfintech.com/)
[![NSE](https://img.shields.io/badge/NSE-F&O-FF6600?style=flat)](https://www.nseindia.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

High-frequency trading system for NSE F&O segment using Symphony XTS API with institutional-grade latency and throughput.

---

## Overview

| Metric | Target |
|--------|--------|
| **Latency** | < 100 microseconds |
| **Throughput** | 5,000+ orders/sec |
| **API** | Symphony XTS (IIFL, 5Paisa, etc.) |
| **Instruments** | NIFTY, BANKNIFTY, Stock F&O |

---

## Features

- **XTS API Integration** - Native Symphony Fintech XTS connectivity
- **Low Latency** - Optimized C++ core with Python strategy layer
- **Multi-Broker** - Works with IIFL, 5Paisa, and other XTS brokers
- **Options Trading** - Full F&O support with Greeks calculation
- **Market Data** - Real-time tick data and order book depth
- **Smart Execution** - Slice orders, iceberg, bracket orders
- **Co-location Support** - Optimized for broker co-lo environments

---

## XTS API Features

| Feature | Description |
|---------|-------------|
| **Interactive API** | Order placement, modification, cancellation |
| **Market Data API** | Real-time quotes, depth, OHLC |
| **WebSocket** | Streaming market data |
| **Historical Data** | OHLC candles for backtesting |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    NSE DERIVATIVES XTS HFT SYSTEM                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        XTS API LAYER                                   │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │ │
│  │  │ Interactive │  │  Market     │  │  WebSocket  │                   │ │
│  │  │    API      │  │  Data API   │  │   Stream    │                   │ │
│  │  │  (Orders)   │  │  (Quotes)   │  │  (Real-time)│                   │ │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                   │ │
│  │         └────────────────┴────────┬───────┘                          │ │
│  └──────────────────────────────────┬┴──────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                         CORE ENGINE                                    │ │
│  │                                                                        │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │   Message    │  │   Order      │  │   Position   │                │ │
│  │  │   Parser     │  │   Manager    │  │   Tracker    │                │ │
│  │  │  (C++ Core)  │  │              │  │              │                │ │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘                │ │
│  │         └─────────────────┴─────────────────┘                        │ │
│  │                           │                                           │ │
│  │  ┌────────────────────────▼───────────────────────────────────────┐  │ │
│  │  │                   STRATEGY LAYER (Python)                       │  │ │
│  │  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐ │  │ │
│  │  │  │   Scalping │  │  Momentum  │  │   Options  │  │  Delta   │ │  │ │
│  │  │  │            │  │            │  │   Selling  │  │  Neutral │ │  │ │
│  │  │  └────────────┘  └────────────┘  └────────────┘  └──────────┘ │  │ │
│  │  └────────────────────────────────────────────────────────────────┘  │ │
│  └──────────────────────────────────┬───────────────────────────────────┘ │
│                                     ▼                                      │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                          RISK LAYER                                    │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │ │
│  │  │  Pre-Trade   │  │   Margin     │  │    Kill      │                │ │
│  │  │  Validation  │  │   Monitor    │  │   Switch     │                │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘                │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
NSE-derivatives-xts-api-HFT-system/
│
├── src/
│   ├── core/                      # C++ Core
│   │   ├── xts_client.hpp
│   │   ├── message_parser.hpp
│   │   ├── order_manager.hpp
│   │   └── utils/
│   │
│   ├── api/                       # XTS API Wrapper
│   │   ├── interactive.py
│   │   ├── marketdata.py
│   │   └── websocket.py
│   │
│   ├── strategy/
│   │   ├── base_strategy.py
│   │   ├── scalping.py
│   │   ├── momentum.py
│   │   └── options_selling.py
│   │
│   ├── risk/
│   │   ├── pre_trade.py
│   │   ├── margin.py
│   │   └── kill_switch.py
│   │
│   └── utils/
│       ├── config.py
│       └── logger.py
│
├── config/
│   └── config.yaml
│
├── tests/
├── CMakeLists.txt
├── requirements.txt
└── README.md
```

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/pranay123-stack/NSE-derivatives-xts-api-HFT-system.git
cd NSE-derivatives-xts-api-HFT-system

# Install Python dependencies
pip install -r requirements.txt

# Build C++ core (optional, for lowest latency)
mkdir build && cd build
cmake .. && make -j$(nproc)

# Configure XTS credentials
cp config/config.example.yaml config/config.yaml

# Run
python -m src.main --strategy scalping --mode paper
```

---

## Configuration

```yaml
# config/config.yaml
xts:
  broker: IIFL  # IIFL, 5Paisa, etc.
  api_key: ${XTS_API_KEY}
  api_secret: ${XTS_API_SECRET}
  source: WEBAPI

market_data:
  instruments:
    - NIFTY
    - BANKNIFTY
  depth_level: 5

trading:
  segment: NSEFO
  product_type: NRML
  order_type: LIMIT

strategy:
  name: scalping
  params:
    tick_size: 0.05
    target_ticks: 10
    stop_loss_ticks: 5

risk:
  max_order_value: 5000000
  max_position_lots: 100
  daily_loss_limit: 100000
```

---

## XTS Broker Setup

1. Open account with XTS-supported broker (IIFL, 5Paisa, etc.)
2. Apply for API access
3. Get API credentials
4. Configure in config.yaml

---

## Coming Soon

- [ ] XTS API integration
- [ ] C++ message parser
- [ ] Scalping strategy
- [ ] Options selling module
- [ ] Risk management
- [ ] Performance dashboard

---

## Risk Warning

**HFT and F&O trading involves extreme risk.** Requires significant capital, infrastructure, and expertise. Not suitable for retail traders. Only for qualified participants.

---

## License

MIT License

---

## Contact

**Pranay** - HFT Developer

[![GitHub](https://img.shields.io/badge/GitHub-pranay123--stack-181717?style=flat&logo=github)](https://github.com/pranay123-stack)
