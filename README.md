# Polymarket LLM Trading Bot

An intelligent, adaptive trading bot for Polymarket prediction markets that learns and evolves from experience using Large Language Models.

## Features

- **Intelligent Market Analysis**: Uses LLMs to analyze market conditions, sentiment, and patterns
- **News Integration**: Real-time news collection and analysis using Adjacent API
- **Advanced Sentiment Analysis**: Multi-layered sentiment analysis with market correlation
- **Adaptive Learning**: Learns from trading outcomes, news impact, and market changes
- **Risk Management**: Sophisticated risk controls and position sizing
- **Real-time Trading**: Live market data integration and automated order execution
- **Performance Tracking**: Comprehensive metrics and learning analytics
- **Modular Architecture**: Extensible design for custom strategies and models

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Data Layer   │    │   LLM Engine    │    │ Trading Engine  │
│                 │    │                 │    │                 │
│ • Market Data   │◄──►│ • Analysis      │◄──►│ • Order Mgmt    │
│ • News/Events   │    │ • Predictions   │    │ • Risk Control  │
│ • Historical    │    │ • Learning      │    │ • Execution     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │ Learning System │
                    │                 │
                    │ • Performance   │
                    │ • Adaptation    │
                    │ • Memory        │
                    └─────────────────┘
```

## Quick Start

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure Environment**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and configuration
   ```

3. **Set up Database**
   ```bash
   alembic upgrade head
   ```

4. **Run the Bot**
   ```bash
   python main.py
   ```

## Configuration

### Required API Keys
- **Polymarket**: Private key and funder address for trading
- **OpenAI/Anthropic**: For LLM analysis and decision making
- **Adjacent News API**: For news collection and analysis (optional but recommended)

### Trading Parameters
- `MAX_POSITION_SIZE`: Maximum position size per trade
- `MAX_DAILY_LOSS`: Daily loss limit
- `RISK_TOLERANCE`: Risk tolerance level (0.0-1.0)
- `MIN_MARKET_VOLUME`: Minimum market volume to trade

### Learning Parameters
- `LEARNING_RATE`: How quickly the bot adapts (0.0-1.0)
- `MEMORY_SIZE`: Number of past experiences to remember
- `UPDATE_FREQUENCY`: How often to update strategies (seconds)

### News & Sentiment Parameters
- `ADJACENT_API_KEY`: API key for Adjacent News service
- `SENTIMENT_ANALYSIS_ENABLED`: Enable/disable sentiment analysis
- `SENTIMENT_WEIGHT`: Weight of sentiment in trading decisions (0.0-1.0)
- `NEWS_UPDATE_FREQUENCY`: How often to collect news (seconds)
- `NEWS_TOPICS`: Comma-separated list of news topics to monitor

## Usage

### Basic Trading
```python
from polymarket_bot import TradingBot

bot = TradingBot()
await bot.start_trading()
```

### Custom Strategy
```python
from polymarket_bot.strategies import BaseStrategy

class MyStrategy(BaseStrategy):
    async def analyze_market(self, market_data, news_articles=None, sentiment_analysis=None):
        # Your custom analysis logic with news context
        return trading_decision

bot = TradingBot(strategy=MyStrategy())
```

### News Integration
```python
from polymarket_bot.data.news_collector import NewsCollector
from polymarket_bot.data.sentiment_analyzer import SentimentAnalyzer

# Collect news
news_collector = NewsCollector(config)
articles = await news_collector.get_latest_news(['politics', 'economics'])

# Analyze sentiment
sentiment_analyzer = SentimentAnalyzer(config)
sentiment = await sentiment_analyzer.analyze_sentiment(articles)
```

### Monitoring
```python
# View performance metrics
metrics = await bot.get_performance_metrics()

# Get learning insights
insights = await bot.get_learning_insights()
```

## Safety Features

- **Position Limits**: Automatic position sizing based on risk tolerance
- **Loss Limits**: Daily and per-trade loss limits
- **Circuit Breakers**: Automatic trading halt on unusual conditions
- **Manual Override**: Emergency stop and manual control capabilities

## Development

### Running Tests
```bash
pytest tests/
```

### Code Quality
```bash
black .
flake8 .
mypy .
```

### Database Migrations
```bash
alembic revision --autogenerate -m "Description"
alembic upgrade head
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Disclaimer

This software is for educational and research purposes. Trading involves risk of loss. Use at your own risk and never trade with money you cannot afford to lose.# polymarketapiresource
