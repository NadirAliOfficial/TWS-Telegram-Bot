# TWS Telegram Bot

A Telegram bot interface for Interactive Brokers TWS — receive alerts and control trades via Telegram commands.

## Description

This lightweight bot connects to Interactive Brokers' Trader Workstation (TWS) and exposes a set of Telegram commands that allow you to receive real‑time trade notifications and query account or position information directly from Telegram.

## Features
- Telegram command interface for TWS
- Real-time trade notifications
- Position and account status queries

## Requirements
```
pip install python-telegram-bot ib_insync
```

## Installation

The project consists of a single Python script. After installing the required packages, you can run the bot directly.

## Configuration
```python
TELEGRAM_TOKEN = "your_bot_token"
IB_HOST = "127.0.0.1"
IB_PORT = 7497
```

## Usage
```bash
python script.py
```

## Project Structure
```
README.md          # This file
Readme.md          # Detailed documentation (not used for the CLI)
script.py          # Main entry point (logic to be implemented)
LICENSE            # MIT license
```

## License
MIT
<!-- updated: 2025-12-23-r01 -->
