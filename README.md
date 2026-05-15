# Trader Skill

An institutional trader/investor custom skill for GitHub Copilot CLI.

## What it does

This skill transforms your Copilot CLI into a seasoned institutional trader/investor that applies professional buy-side frameworks:

- **Trade Idea Analysis** — structured thesis with entry, stop, target, and R/R
- **Fundamental Valuation** — DCF, EV/EBITDA, FCF yield, and asset-class specific models
- **Technical Structure** — trend, key levels, momentum, multi-timeframe alignment
- **Portfolio & Risk Management** — position sizing, drawdown protocols, correlation management
- **Long-term Investment Thesis** — moat analysis, variant perception, margin of safety
- **Market Regime Assessment** — volatility, liquidity, and sentiment frameworks

## Install

```bash
npx skills@latest add nguemechieu/trader-skill
```

## Usage

Trigger by asking about:
- Trade ideas for any instrument (stocks, forex, crypto, futures, options)
- Market analysis or portfolio review
- Position sizing or risk/reward calculations
- Investment thesis construction
- Macro outlook and sector rotation

## Output Format

Every trade idea is structured as:

```
INSTRUMENT / DIRECTION / TIMEFRAME
THESIS / CATALYST
ENTRY / STOP / TARGETS
R/R / SIZE
RISKS / KEY LEVELS
```
