# Trading Bot Logic and Key Configurations

## Table of Contents
1. [Core Trading Strategy](#core-trading-strategy)
2. [Key Configurations](#key-configurations)
3. [Risk Management Features](#risk-management-features)
4. [Examples and Scenarios](#examples-and-scenarios)
5. [Configuration Guidelines](#configuration-guidelines)

---

## Core Trading Strategy

### Overview
This bot implements a **grid-like market-making strategy** designed to generate high trading volume through continuous small-profit trades. It's particularly suited for:
- Earning exchange rebates
- Accumulating trading volume for rewards/airdrops
- Capitalizing on ranging/sideways markets

### Trading Flow

#### Long Strategy (`--direction buy`)
```
1. Place BUY limit order slightly above market price
   → Example: Market $2000, place buy at $2000.20
2. Order fills → Bot holds long position
3. Immediately place SELL limit order at profit target
   → Example: Sell at $2000.60 (0.02% profit)
4. When SELL fills → Profit realized
5. Repeat cycle
```

#### Short Strategy (`--direction sell`)
```
1. Place SELL limit order slightly below market price
   → Example: Market $2000, place sell at $1999.80
2. Order fills → Bot holds short position
3. Immediately place BUY limit order at profit target
   → Example: Buy at $1999.40 (0.02% profit)
4. When BUY fills → Profit realized
5. Repeat cycle
```

---

## Key Configurations

### 1. Core Trading Parameters

#### `--quantity` (Order Size)
**What it does:** Sets the fixed size for each order
**Default:** 0.1
**Example:** `--quantity 0.05`

```
Example with quantity = 0.1 ETH:
- Order 1: BUY 0.1 ETH → SELL 0.1 ETH
- Order 2: BUY 0.1 ETH → SELL 0.1 ETH
- Max exposure: 0.1 × max_orders
```

**Why it's important:**
- Controls risk per trade
- Determines maximum capital exposure
- Affects profit per successful cycle
- Should be sized based on account balance and risk tolerance

#### `--take-profit` (Profit Target)
**What it does:** Sets the percentage profit target for close orders
**Default:** 0.02 (0.02%)
**Example:** `--take-profit 0.03`

```
Example calculations:
Entry price: $2000
Take-profit 0.02%:
- Long: Close at $2000 × 1.0002 = $2000.40
- Short: Close at $2000 × 0.9998 = $1999.60

Take-profit 0.05%:
- Long: Close at $2000 × 1.0005 = $2001.00
- Short: Close at $2000 × 0.9995 = $1999.00
```

**Why it's important:**
- Must cover exchange fees + spread
- Too low = losses after fees
- Too high = orders won't fill
- Typical range: 0.02% - 0.10%

### 2. Order Management

#### `--max-orders` (Maximum Concurrent Orders)
**What it does:** Limits the maximum number of active close orders
**Default:** 40
**Example:** `--max-orders 20`

```
Example with max-orders = 20:
- Maximum position: 20 × 0.1 ETH = 2.0 ETH
- Maximum capital at risk: 2.0 ETH × current_price
- When limit reached: Bot stops placing new orders
```

**Why it's important:**
- Primary risk control mechanism
- Prevents unlimited position accumulation
- Defines maximum capital exposure
- Should match account size and risk tolerance

#### `--wait-time` (Base Wait Time)
**What it does:** Sets the base interval between placing orders (in seconds)
**Default:** 450 seconds (7.5 minutes)
**Example:** `--wait-time 360`

```
Adaptive Wait Time Calculation with base = 360 seconds:

Active Orders | % of Max | Multiplier | Actual Wait Time
0-6 orders    | 0-15%    | ÷4         | 90 seconds
7-13 orders   | 18-32%   | ÷2         | 180 seconds
14-26 orders  | 35-65%   | ×1         | 360 seconds
27-39 orders  | 68-97%   | ×2         | 720 seconds
40 orders     | 100%     | paused     | 1 second

Special case: When orders close (profit realized) → 0 second wait
```

**Why it's important:**
- Controls order placement frequency
- Prevents rapid position accumulation
- Adapts to inventory levels
- Balances volume generation with risk

### 3. Grid Control

#### `--grid-step` (Minimum Price Distance)
**What it does:** Ensures minimum percentage distance between close orders
**Default:** -100 (no restriction)
**Example:** `--grid-step 0.5`

```
Example with grid-step = 0.5%:

Current close orders:
- SELL 0.1 ETH at $2010
- SELL 0.1 ETH at $2005
- SELL 0.1 ETH at $2000 ← Nearest close order

New order calculation:
- Market price: $1996
- Potential close price: $1996 × 1.0002 = $1996.40
- Distance to nearest: ($2000 - $1996.40) / $2000 = 0.18%
- 0.18% < 0.5% → Order blocked (too close)

Bot waits until market moves lower, creating sufficient distance
```

**Why it's important:**
- Prevents order clustering at similar prices
- Improves profit realization probability
- Reduces competition between your own orders
- Creates better price distribution

---

## Risk Management Features

### 1. Price-Based Controls

#### `--stop-price` (Exit Trigger)
**What it does:** Exits the bot when price reaches this level
**Default:** -1 (disabled)
**Example:** `--stop-price 5500`

```
Buy direction example (--direction buy --stop-price 5500):
- Current ETH: $5000
- Bot operates normally
- Price rises to $5500
- Bot exits immediately (prevents buying at highs)

Sell direction example (--direction sell --stop-price 4500):
- Current ETH: $5000
- Bot operates normally
- Price falls to $4500
- Bot exits immediately (prevents selling at lows)
```

**Why it's important:**
- Prevents entering positions at unfavorable levels
- Protects against extreme market moves
- Acts as a circuit breaker
- Essential for capital preservation

#### `--pause-price` (Temporary Halt)
**What it does:** Pauses trading when price reaches this level (resumes when price returns)
**Default:** -1 (disabled)
**Example:** `--pause-price 5400`

```
Buy direction example (--direction buy --pause-price 5400):
Time 10:00: ETH at $5300 → Trading active
Time 10:30: ETH at $5450 → Trading paused
Time 11:00: ETH at $5420 → Still paused
Time 11:30: ETH at $5380 → Trading resumes

The bot continues monitoring but doesn't place new orders while paused
```

**Why it's important:**
- Temporary protection during price spikes
- Automatically resumes when favorable
- Less drastic than stop-price
- Good for volatile markets

### 2. Position Safety Mechanisms

#### Automatic Position Mismatch Detection
**Built-in feature:** Bot monitors position vs. close orders balance

```
Safety Check Every 60 Seconds:
Position: +2.5 ETH
Active close orders: 2.5 ETH
Status: ✅ Balanced

Danger Scenario:
Position: +2.5 ETH
Active close orders: 1.8 ETH
Difference: 0.7 ETH (> 2 × quantity)
Action: 🛑 Bot shuts down with alert
```

**Why it's important:**
- Detects order execution problems
- Prevents runaway positions
- Alerts to exchange issues
- Critical safety mechanism

#### Order Timeout Protection
**Built-in feature:** 10-second timeout for order fills

```
Order Placement Flow:
1. Place order
2. Wait 10 seconds for fill
3. If not filled:
   - Check if price moved unfavorably
   - Cancel order if needed
   - Place new order at better price
```

---

## Examples and Scenarios

### Conservative Configuration (Low Risk)
```bash
python runbot.py --exchange backpack --ticker ETH \
  --quantity 0.02 \           # Small position size
  --take-profit 0.05 \         # Higher profit target
  --max-orders 10 \            # Limited concurrent orders
  --wait-time 600 \            # Long wait periods
  --grid-step 1.0 \            # Wide grid spacing
  --stop-price 5500            # Exit protection
```
**Maximum exposure:** 0.02 × 10 = 0.2 ETH
**Profit per cycle:** 0.05% (after fees ~0.03%)
**Orders per hour:** ~6-10

### Moderate Configuration (Balanced)
```bash
python runbot.py --exchange backpack --ticker ETH \
  --quantity 0.05 \
  --take-profit 0.03 \
  --max-orders 20 \
  --wait-time 450 \
  --grid-step 0.5 \
  --pause-price 5400
```
**Maximum exposure:** 0.05 × 20 = 1.0 ETH
**Profit per cycle:** 0.03% (after fees ~0.01%)
**Orders per hour:** ~8-15

### Aggressive Configuration (High Volume)
```bash
python runbot.py --exchange backpack --ticker ETH \
  --quantity 0.1 \
  --take-profit 0.02 \
  --max-orders 40 \
  --wait-time 300 \
  --grid-step 0.3
```
**Maximum exposure:** 0.1 × 40 = 4.0 ETH
**Profit per cycle:** 0.02% (minimal after fees)
**Orders per hour:** ~12-24

### Market Condition Adaptations

#### Ranging Market (Ideal)
```bash
# Tighter profits, faster cycling
--take-profit 0.02 --wait-time 300 --grid-step 0.3
```

#### Trending Market (Risky)
```bash
# Wider profits, slower placement, protection
--take-profit 0.05 --wait-time 600 --grid-step 1.0 --stop-price [level]
```

#### High Volatility
```bash
# Wider grids, pause protection
--take-profit 0.04 --grid-step 0.8 --pause-price [spike_level]
```

---

## Configuration Guidelines

### Starting Recommendations

1. **Test Phase** (First Week)
   - Start with minimum quantity (0.01-0.02)
   - Use conservative max-orders (10-15)
   - Set wider take-profit (0.04-0.05%)
   - Enable stop-price protection

2. **Scale-Up Phase** (After Testing)
   - Gradually increase quantity
   - Expand max-orders to 20-30
   - Optimize take-profit based on fill rates
   - Adjust wait-time based on market activity

3. **Production Phase** (Experienced)
   - Size according to account balance
   - Use full max-orders capacity
   - Fine-tune all parameters
   - Monitor continuously

### Key Metrics to Monitor

1. **Fill Rate**: What % of close orders fill within 24h?
   - Low fill rate → Reduce take-profit
   - High fill rate → Can increase slightly

2. **Position Balance**: Position size vs. close orders
   - Should always be equal (±1 order)
   - Mismatch indicates problems

3. **Profit After Fees**: Actual profit per cycle
   - Must be positive after all fees
   - Target: 0.01-0.02% net

4. **Maximum Drawdown**: Largest unrealized loss
   - Occurs in trending markets
   - Should not exceed risk tolerance

### Risk Considerations

⚠️ **Critical Warnings:**
1. **No Stop Loss**: This strategy has no stop-loss mechanism
2. **Trend Risk**: Can accumulate large losing positions in strong trends
3. **Fee Impact**: Small profits can become losses with high fees
4. **Technical Issues**: Requires stable connection and monitoring
5. **Exchange Risk**: Subject to exchange downtime and API issues

### Fee Calculation Example

```
Trade Size: 0.1 ETH at $2000 = $200
Maker Fee: 0.02% = $0.04
Taker Fee: 0.05% = $0.10

Scenario 1: Both orders fill as maker
Cost: $0.04 + $0.04 = $0.08
Profit needed: 0.04% to break even

Scenario 2: Open as maker, close as taker
Cost: $0.04 + $0.10 = $0.14
Profit needed: 0.07% to break even

→ This is why take-profit must exceed total fees
```

---

## Quick Reference

### Essential Commands

**Basic Long Strategy:**
```bash
python runbot.py --exchange backpack --ticker ETH --quantity 0.05 --take-profit 0.03
```

**Basic Short Strategy:**
```bash
python runbot.py --exchange backpack --ticker ETH --direction sell --quantity 0.05 --take-profit 0.03
```

**Full Configuration:**
```bash
python runbot.py --exchange backpack --ticker ETH \
  --direction buy \
  --quantity 0.05 \
  --take-profit 0.03 \
  --max-orders 20 \
  --wait-time 450 \
  --grid-step 0.5 \
  --stop-price 5500 \
  --pause-price 5400 \
  --env-file account1.env
```

### Parameter Ranges

| Parameter | Conservative | Moderate | Aggressive |
|-----------|-------------|----------|------------|
| quantity | 0.01-0.02 | 0.05-0.1 | 0.1-0.5 |
| take-profit | 0.04-0.06% | 0.03-0.04% | 0.02-0.03% |
| max-orders | 5-10 | 15-25 | 30-50 |
| wait-time | 600-900s | 400-600s | 200-400s |
| grid-step | 0.8-1.5% | 0.4-0.8% | 0.2-0.4% |

### Monitoring Checklist

- [ ] Position matches close orders (±1 order tolerance)
- [ ] Fill rate > 50% within reasonable time
- [ ] Profit after fees is positive
- [ ] No excessive position accumulation
- [ ] API connection stable
- [ ] Price within acceptable range

Remember: Start small, monitor closely, and scale gradually based on performance.