# Week 3: Neural Networks, Just Enough

### The Machine Behind the Magic

> **TVA CASE FILE:** 003 — THE MACHINE THAT LEARNS  
> **CLEARANCE:** Variant Intern  
> **STATUS:** Under observation

Your trading bot has been making decisions. Mostly reasonable ones. Occasionally, decisions that suggest it has the financial instincts of a raccoon.

Tony Stark wants to know whether we can build something that learns from data instead of relying on a couple of hand-written rules. JARVIS has already volunteered to help. He has also requested that nobody make him use Python loops.

This week, you'll look inside the machine: how neural networks represent patterns, how they learn, and why sequences such as stock returns need a little extra thought.

Shuri is dropping by to explain how models deal with information that arrives over time. Pay attention. The TVA has seen what happens when people ignore temporal structure.

**Your objective:** understand the basic machinery behind neural networks. You do not need to become a deep-learning researcher in seven days.

---

## Your posting

**Time estimate:** 2–3 hours  
**Level:** Beginner-friendly; basic Python and NumPy familiarity recommended  
**Tools:** Python, NumPy, Matplotlib, and optionally PyTorch

By the end of this week, you should be able to:

- Explain what a neuron does using weights, a bias, and an activation function.
- Understand how layers combine to form a neural network.
- Describe, at a high level, how a network learns using a loss function and gradient descent.
- Explain why sequential data can require models that account for order and context.
- Run a small neural-network experiment and interpret its results without pretending that a good-looking accuracy score means you've discovered the future.

---

## What to do (in order)

### Mission 1: How Does JARVIS Think?

**Notebook:** [`neural_networks.ipynb`](./neural_networks.ipynb)

Start with the basic building block: a neuron.

You'll work through:

1. **The neuron** — weighted inputs, a bias, and an output.
2. **Activation functions** — why a network needs non-linearity.
3. **Dense layers** — combining neurons using matrix multiplication.
4. **A forward pass** — passing data through a small network.
5. **Learning** — using a loss function and gradient descent to improve a simple model.

The notebook uses NumPy so you can see the mechanics rather than hiding everything behind a library call. Fill in the TODOs, run the checks, and inspect the plots.

> **JARVIS:** "I have completed the calculations. I would appreciate it if you did not call them magic."

### Mission 2: Shuri's Lecture — Data Has a Memory

A stock's returns arrive in order. Yesterday comes before today; tomorrow is, inconveniently, unavailable.

Watch the recommended explanations and focus on the intuition:

- **Recurrent neural networks (RNNs):** models designed to process sequences while carrying information forward.
- **Long short-term memory networks (LSTMs):** a type of RNN designed to preserve useful information over longer sequences.
- **Attention and Transformers:** a different way to let a model weigh which parts of its input are relevant to each other.

You do not need to implement an RNN or an LSTM this week. The goal is to understand the problem they are trying to solve and why attention is an interesting alternative. We'll get our hands dirty with attention next week.

### Optional mission: Let the Machine Make a Prediction

**Notebook:** [`pytorch_prediction.ipynb`](./pytorch_prediction.ipynb)

If you have time, run the PyTorch notebook. It trains a small neural network to classify whether the next day's AAPL return is positive or negative, using a short window of previous returns.

Try changing a hyperparameter and compare the result.

A few ground rules:

- The data is split chronologically: the model is tested on later observations than the ones it trains on.
- Preprocessing is fitted on the training portion, not the test portion.
- Compare the model against a simple baseline.
- Do not interpret a small accuracy improvement as evidence of a profitable trading strategy.

If the model performs around chance, that is not a broken notebook. Predicting tomorrow's market direction from a handful of recent returns is genuinely difficult.

---

## Resources

Use these as explanations, not as a checklist to speed-run.

- **Neural networks:** [3Blue1Brown — Neural Networks](https://www.3blue1brown.com/topics/neural-networks)
- **Attention and Transformers:** [3Blue1Brown — Transformers](https://www.3blue1brown.com/topics/transformers)
- **PyTorch beginner material:** [PyTorch Tutorials](https://pytorch.org/tutorials/)

You don't need to memorise every equation. Try to come away knowing what each part is doing and what problem it solves.

---

## Setup

The NumPy notebook only needs the usual scientific Python stack:

```bash
pip install numpy matplotlib
```

The optional prediction notebook also uses Pandas, yfinance, and PyTorch:

```bash
pip install pandas yfinance torch
```

You can run the notebooks locally in VS Code or use Google Colab. If installing PyTorch becomes a time sink, use Colab for the optional mission and move on. The point is to learn the ideas, not to spend your evening negotiating with package managers.

---

## Completion check

Before signing off, make sure you can answer these in your own words:

- What do the weights and bias of a neuron control?
- Why do we use an activation function?
- What is the difference between a forward pass and training?
- What does a loss function measure?
- Why might order matter when modelling stock returns?
- What does attention let a model do?

If you can explain those without simply repeating the notebook, you're good.

---

## A note from the TVA

Your Week 2 bot followed rules that you gave it. This week, you've seen how a model can learn parameters from examples.

But a sequence can contain a lot of information, and not every previous observation is equally useful. The next question is not just how to process data — it's how to decide what deserves attention.

The TVA has a file for that.

**Week 4: Attention Is All You Trade.**

> **JARVIS:** "I believe the next step is obvious."
>
> **TONY:** "You say that every time right before something expensive happens."

**For all time. Always.**
