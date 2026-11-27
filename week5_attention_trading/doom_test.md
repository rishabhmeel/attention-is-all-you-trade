# Week 5 Optional Challenge: The Doom Test

> *"Your model survived the calm years. Cute. Now let's see what happens when Doom shows up."*
> Miss Minutes, probably

Your attention model looks great on ordinary test data. But markets sometimes break
completely: a crash, a panic, a regime nobody trained for. This challenge asks one
question: **does your model survive a market it has never seen anything like?**

This is optional. Do the core Week 5 task first. If your model only works in a
calm market, that's a finding, not a failure. Write it up.

---

## The setup

You will test the model you built in Week 5 on a **crash window**, and compare it with
the Sacred Timeline (buy-and-hold) and your Week 2 moving-average bot.

| Crash window | Dates (approx.) | What happened |
|---|---|---|
| COVID crash | 2020-02-19 to 2020-04-07 | Fast, violent drop and rebound |
| Financial crisis | 2008-09-01 to 2009-03-09 | Long, grinding bear market |

Pick **one** (or both, if you're feeling brave).

**The one rule:** the model may only train on data from **before** the crash window.
If any crash-period day leaks into training, you've contaminated the timeline and
the result means nothing. Miss Minutes will notice.

---

## Steps

### 1. Split the timeline

Train on everything before the window starts, test inside the window.

```python
import yfinance as yf

CRASH_START = "2020-02-19"
CRASH_END   = "2020-04-07"

df = yf.download("SPY", start="2015-01-01", end="2020-12-31")

train_df = ...  # TODO: all rows strictly BEFORE CRASH_START
doom_df  = ...  # TODO: rows from CRASH_START to CRASH_END

# Miss Minutes' self-check: no leakage allowed
assert train_df.index.max() < doom_df.index.min(), "Variant detected: training data overlaps the crash!"
```

### 2. Retrain and run your model

Reuse your Week 5 pipeline (30-day windows of returns, attention layer, linear output).
Train on `train_df` only, then predict on `doom_df`. Plug the predictions into your
Week 2 bot to get a daily portfolio value.

### 3. Measure the damage

Profit alone hides the pain. Compute **max drawdown**, the worst peak-to-trough drop.

```python
def max_drawdown(equity):
    """equity: 1D array of portfolio values over time.
    Return the worst peak-to-trough fall as a negative fraction, e.g. -0.34."""
    running_peak = ...  # TODO: np.maximum.accumulate(...)
    drawdowns = ...     # TODO: equity / running_peak - 1
    return ...          # TODO: the smallest value

# Self-check
import numpy as np
assert abs(max_drawdown(np.array([100, 120, 60, 90])) - (-0.5)) < 1e-9, "Recheck your drawdown math."
```

Fill in a table like this:

| Strategy | Final profit | Max drawdown |
|---|---|---|
| Buy-and-hold (Sacred Timeline) | | |
| Week 2 moving-average bot | | |
| Week 5 attention model | | |

### 4. Where did the model look?

Plot the attention heatmap for a few days **before the crash**, **during the fall** and
**during the rebound**. Use the same plotting code as the core task.

Things to look for:
- Did attention concentrate on the most recent days when volatility spiked?
- Did it spread out evenly (the model is "confused") or lock onto a few days?
- Did the pattern change at all between calm and crash? If not, the model may be
  ignoring the regime change entirely.

### 5. Write it up (half a page is enough)

Answer honestly:
1. Did your model beat buy-and-hold *inside the crash*? Did it beat it on max drawdown?
2. Did the attention pattern change during the crash?
3. If it looked good, could that be luck? (Hint: one crash is one sample.)
4. If it looked bad, why? What had it never seen in training?
5. What would you change to make it more robust?

---

## Bonus rounds

- **Both Dooms:** run the 2008 window too. Does the same model fail the same way?
- **A different stock:** try one that crashed harder or recovered faster than SPY.
- **Cost of panic:** add transaction costs (as in Week 2). Do they hurt more when the
  model flips signals constantly during volatile days?
- **Rolling retrain:** retrain every month during the crash window. Does adapting
  help, or does it chase noise?

---

## What a good answer looks like

There is no "winning" number. A strong submission:
- trains only on pre-crash data (the assert passes),
- reports both profit **and** drawdown against buy-and-hold,
- shows and interprets the attention heatmaps,
- says plainly what the result does and doesn't prove.

A model that gets shattered and a write-up that explains exactly why beats a lucky
result with no explanation.

*For learning only. Nothing here is financial advice.*
