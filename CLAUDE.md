# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python-based modular trading bot that supports multiple cryptocurrency exchanges including EdgeX, Backpack, Paradex, Aster, and Lighter. The bot implements automated trading strategies focused on high-frequency, low-profit trades to generate trading volume.

## Development Commands

### Environment Setup
```bash
# Standard environment for most exchanges
python3 -m venv env
source env/bin/activate  # Windows: env\Scripts\activate
pip install -r requirements.txt

# Special Paradex environment (required for Paradex exchange only)
python3 -m venv para_env
source para_env/bin/activate  # Windows: para_env\Scripts\activate
pip install -r para_requirements.txt
```

### Running the Bot
```bash
# Basic usage
python runbot.py --exchange edgex --ticker ETH --quantity 0.1 --take-profit 0.02

# Common development command with typical parameters
python runbot.py --exchange edgex --ticker ETH --quantity 0.1 --take-profit 0.02 --max-orders 40 --wait-time 450
```

### Code Quality
```bash
# Linting (configured in .flake8)
flake8 .

# Run tests
python -m pytest tests/
```

## Architecture

### Core Components

- **runbot.py**: CLI entry point that parses arguments and initializes the trading bot
- **trading_bot.py**: Main trading logic containing `TradingBot` class and `TradingConfig` dataclass
- **exchanges/**: Modular exchange implementations using factory pattern
  - **base.py**: Abstract base class `BaseExchangeClient` defining the exchange interface
  - **factory.py**: `ExchangeFactory` for dynamic exchange client creation
  - **Individual exchange implementations**: edgex.py, backpack.py, paradex.py, aster.py, lighter.py
- **helpers/**: Utility modules for logging and notifications
  - **logger.py**: Trading logging functionality
  - **telegram_bot.py**: Telegram notification integration
  - **lark_bot.py**: Lark (Feishu) notification integration

### Exchange Plugin Architecture

The bot uses a modular plugin architecture where each exchange inherits from `BaseExchangeClient`. New exchanges can be added by:
1. Creating a new client class inheriting from `BaseExchangeClient`
2. Implementing all abstract methods (place_open_order, place_close_order, etc.)
3. Registering the exchange in `ExchangeFactory._registered_exchanges`

### Configuration Management

- **Environment Variables**: Configured via `.env` file (see `env_example.txt`)
- **Multiple Account Support**: Use separate `.env` files with `--env-file` parameter
- **Exchange Selection**: Use `--exchange` parameter to select between supported exchanges

### Trading Strategy

The bot implements a grid-like strategy:
1. Places limit orders near market price
2. Monitors order fills via WebSocket
3. Automatically places close orders at take-profit levels
4. Manages position sizes and active order limits
5. Uses grid-step control to prevent order clustering

## Key Parameters

- **quantity**: Order size per trade
- **take-profit**: Profit target as percentage (e.g., 0.02 = 0.02%)
- **max-orders**: Maximum concurrent active orders (risk management)
- **wait-time**: Cooldown period between orders (seconds)
- **grid-step**: Minimum distance between close orders (percentage)
- **stop-price/pause-price**: Price-based trading controls

## Configuration Files

- **.env**: Environment variables for API keys and settings
- **.flake8**: Code linting configuration (max-line-length = 129)
- **requirements.txt**: Standard Python dependencies
- **para_requirements.txt**: Paradex-specific dependencies

## Testing

- **tests/**: Test directory with basic test structure
- **test_query_retry.py**: Tests for retry mechanism functionality

## Dependencies

- Standard trading dependencies (asyncio, aiohttp, websockets, cryptography)
- Exchange-specific SDKs (EdgeX Python SDK, BPX-py for Backpack, Lighter Python SDK)
- Git dependencies for forked/custom SDKs
- Notification libraries for Telegram and Lark integration

## Important Notes

- Each exchange may require different virtual environments (especially Paradex)
- The bot is designed for educational/research purposes with proper risk disclaimers
- WebSocket connections are used for real-time order monitoring
- All monetary values use Python's Decimal type for precision
- The factory pattern allows for easy exchange integration without modifying core logic

## Development Workflow

When adding new features or exchanges:
1. Understand the existing BaseExchangeClient interface
2. Follow the established patterns in existing exchange implementations
3. Use the retry decorator (`query_retry`) for API calls
4. Maintain proper error handling and logging
5. Test with small quantities first
6. Check flake8 compliance before committing