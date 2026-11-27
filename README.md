# Attention Is All You Trade
### From zero Python to a tiny attention model on stock data

> Ever wondered if a bot could trade better than you? Let's find out.

A beginner-friendly, 6-week guided project for **WiDS 6.0** (Analytics Club, IIT Bombay).
You start with no Python, build a rule-based trading bot, learn how neural networks work, and finish by implementing **attention**, the idea behind modern AI, and testing it on real price data.

---

## Who is this for?

Anyone. First-years, juniors and seniors are all welcome.

**Prerequisites:** nothing but enthusiasm.
If you can write `int main() { return 0; }`, you're already overqualified. In Python that program is an empty file, and you'll have to survive without semicolons and curly braces. Bring your own emotional support.

No prior Python, finance or machine learning experience is needed. We teach all of it.

---

## Time commitment

| Level | Hours per week |
|---|---|
| Core tasks only | about 5 |
| Core + optional challenges | up to 8 |

Every week has a short **core** task that everyone should finish, and **optional** challenges for those who want to go further. Skipping the optional ones is completely fine. Skipping the core ones is how you end up lost in Week 4, so don't.

---

## Timeline

### Week 1: Python for C++ people
- Python syntax mapped to C++ (variables, loops, functions, lists vs vectors, dicts vs maps)
- NumPy, Pandas, Matplotlib basics
- **Core:** load a stock CSV and plot the price with a 20-day moving average
- **Optional:** extra practice problems

### Week 2: The 2D-array bot
- What OHLCV data is, and what moving averages and RSI tell you
- Treat the price table as a 2D array and walk down it day by day
- Buy and sell using a moving-average rule
- **Core:** your bot's final profit, compared with buy-and-hold
- **Optional:** add an RSI rule, add transaction costs, try a second stock

### Week 3: Neural networks, just enough
- What a neural network is, using a ready-made PyTorch notebook
- A 30-minute story about LSTMs, and why people looked for something better
- **Core:** train a tiny model to predict next-day up or down, using earlier years for training and later years for testing
- **Optional:** tune the window size and number of epochs

### Week 4: Attention
- Why attention was invented
- Queries, keys and values, and the formula `softmax(QKᵀ / √d) V`
- **Core:** write `attention()` in NumPy and plot a heatmap on a toy sequence
- **Optional:** multi-head attention, positional encoding

### Week 5: A tiny attention model on prices
- A small model that reads the last 30 days of returns and predicts up or down
- Attention layer written by hand, plus a linear output layer
- Plot which days the model looked at
- Plug the model into your Week 2 bot and compare it with the baselines
- **Core:** results plus a short write-up of what worked and what didn't
- **Optional:** a full Transformer block, several stocks

### Week 6: Buffer and showcase
- Catch up on anything you missed
- Present your bot, your attention heatmap and your results
- **Optional:** a peek at reinforcement learning, or Andrej Karpathy's "Let's build GPT"

---

## What to expect

- **Starter code:** Colab notebooks with fill-in-the-blank cells, so there are no install problems.
- **Self-checks:** quick `assert` tests tell you whether your code is right without waiting for a mentor.
- **Honest testing:** you always test on data the model has never seen, and always compare against buy-and-hold.
- **Near coin-flip results:** don't be surprised. Predicting markets is very hard, and learning *why* strategies that look brilliant on paper fall apart is one of the main goals of this project.

---

## Tech stack

- Python
- NumPy
- Pandas
- Matplotlib
- yfinance
- PyTorch
- Google Colab

---

## Learning resources

| Topic | Resource |
|---|---|
| Python | Python official tutorial, plus the Week 1 cheat sheet |
| NumPy and Pandas | Official "10 minutes to pandas" and the NumPy beginner guide |
| Neural networks | 3Blue1Brown's neural network series |
| Attention | 3Blue1Brown's transformer videos |
| Attention | Jay Alammar, "The Illustrated Transformer" |
| Attention | "Attention Is All You Need" (Vaswani et al., 2017), read Section 3.2 together |
| Going further | Andrej Karpathy, "Let's build GPT" |

---

## Basic GitHub workflow

1. **Fork** this repository using the Fork button on GitHub.
2. **Clone** your fork:
   ```bash
   git clone <your-fork-link>
   cd <project-folder>
   ```
3. **Add the upstream remote:**
   ```bash
   git remote add upstream <original-repository-link>
   ```
4. **Create a branch** for your work:
   ```bash
   git checkout -b <your-name>-week1
   ```
5. **Make changes, then stage and commit:**
   ```bash
   git status
   git add .
   git commit -m "Meaningful commit message"
   ```
6. **Push** and open a **Pull Request**:
   ```bash
   git push origin <your-name>-week1
   ```
7. **Sync your fork** before starting the next week:
   ```bash
   git checkout main
   git pull upstream main
   git push origin main
   ```

---

## Repository structure

```
.
├── week1_python/
├── week2_bot/
├── week3_neural_nets/
├── week4_attention/
├── week5_attention_trading/
├── week6_showcase/
└── README.md
```

Each week's folder has its own notebook and a short instructions file.

---

## Mentor

- **Mentor:** `<your name>`
- **Contact:** `<email or Discord/WhatsApp group>`

---

## Disclaimer

This project is for learning only. Nothing here is financial advice, and no model in this repository should be used to trade real money.

---

Have fun, and may your bot beat buy-and-hold, or at least teach you why it didn't.
