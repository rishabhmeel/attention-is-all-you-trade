# Week 1: Python for C++ People
### TVA Orientation

> **TVA case file, Earth-616.** New Variants have to clear orientation before the TVA lets them touch a trading bot. Good news, orientation is just python.

This week is python, numpy, pandas and matplotlib. No finance knowledge needed, the notebooks explain whatever you need (and nothing more, trust me).

**Time:** around 6-7 hours depending on how noob you are.

---

## Your posting

So the TVA has posted you to **Stark Industries** for onboarding. Two problems are waiting for you.

**Mission 1: JARVIS Needs an Intern**
Peter swung into a crane last night and destroyed his suit. Tony isn't mad, he's *disappointed* (which is worse, ask your parents). JARVIS is fixing it and dumping all the boring parts on the new intern, aka you. JARVIS does all its maths in numpy and refuses to write loops, you'll see why.

**Mission 2: Rent Is Due**
Suit's fixed, Peter's bank account is not. Aunt May's rent is due on Friday, and Flash won't shut up about how he "bought Apple years ago, bro". Ned somehow found 11 years of Apple's stock data. Help Peter figure out if Flash is lying, and if buy-and-hold would've paid the rent.

---

## What to do (in order)

1. **Learn basic python.** Variables, loops, functions, lists and dicts. If you know C++ this is one evening max. Use W3Schools (links below), skip whatever looks boring.
2. **`NumPy_Assignment.ipynb`** (Mission 1): arrays, reshaping, slicing, broadcasting, and why loops are slow. *(Core)*
3. **`Matplotlib_and_pandas.ipynb`** (Mission 2): load the Apple data, plot it, moving averages, daily returns, and find out what ₹10,000 of buy-and-hold turns into. *(Core, the Optional / Bonus parts are actually optional)*

---

## Setup (once, for the whole project)

Everyone uses the same setup: **VS Code + venv + Jupyter inside VS Code.** If your setup is same as mine, your errors will also be same as mine, and i can actually help you. Doing something fancy? you're on your own bro.

### 1. Install stuff
- [VS Code](https://code.visualstudio.com/), then in Extensions (`Ctrl+Shift+X`) get:
  - **Python** + **Jupyter** (Microsoft). They pull in Pylance, debugger and notebook stuff on their own.
  - **WSL** if you're on Windows. (will keep saying it)
  - Optional: **Rainbow CSV** to read `AAPL.csv`, **Git History** for when merges go weird.

**Turn off AI autocomplete.** Basic hints are fine, AI writing your notebook is not (the TVA will know). Disable Copilot, Codeium, opencode etc. for this workspace, then paste this into settings JSON (`Ctrl+Shift+P` → *Open User Settings (JSON)*):

```jsonc
"editor.inlineSuggest.enabled": false,        // no grey ghost text. ghost busted.
"chat.disableAIFeatures": true,               // no AI chat
"editor.snippetSuggestions": "none",          // no code templates
"editor.suggest.showSnippets": false,         // seriously, none
"editor.wordBasedSuggestions": "off",         // no random words from your file
"python.analysis.autoImportCompletions": false, // write your imports like a big boy
"editor.inlayHints.enabled": "off",           // less clutter
"editor.suggestOnTriggerCharacters": true,    // keep: np. shows numpy functions
"editor.parameterHints.enabled": true         // keep: shows function arguments
```
Typing `np.` shows a list but nothing writes whole lines? You're set. Let's goooo.

### 2. Make the venv (in the repo root, NOT inside week1-python)
Open the repo folder in VS Code, open a terminal (`` Ctrl+` ``):

```bash
python3 -m venv .venv
source .venv/bin/activate
cd week1-python
pip install -r requirements.txt
```

If you see `(.venv)` at the start of your terminal line, it worked. Yayyy

> `python3 -m venv` failing on Ubuntu/WSL? run `sudo apt install python3-venv` and try again.

Every new terminal, run `source .venv/bin/activate` again. VS Code does it on its own if it detects the kernel, but sometimes it gets high idk.

### 3. Pick the kernel
Open any `.ipynb` → **Select Kernel** (top right) → **Python Environments** → **.venv**.

Run the first cell, if it imports without errors you're in.

> Don't commit `.venv`. It's already in `.gitignore` so you'd have to try really hard.

---

## How the notebooks work

- Write your code **only between `<START>` and `<END>`**.
- Run the cell. If an `assert` below it fails, your answer is wrong. If nothing complains, you're good.
- Stuck? docs first, then ask on the group. AI is fine for syntax but if you can't explain your own code, the TVA will know. (they always know)

---

## Resources

Don't read all of these, open them when you're stuck.

W3Schools is nice, documentation is bhagvad gita (mene bhi nhi padhi aaj tk).

| Topic | W3Schools | Official docs |
|---|---|---|
| Python | [Python Tutorial](https://www.w3schools.com/python/) | [Python Tutorial](https://docs.python.org/3/tutorial/) |
| NumPy | [NumPy Tutorial](https://www.w3schools.com/python/numpy/default.asp) | [NumPy Quickstart](https://numpy.org/doc/stable/user/quickstart.html) |
| Pandas | [Pandas Tutorial](https://www.w3schools.com/python/pandas/default.asp) | [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) |
| Matplotlib | [Matplotlib Intro](https://www.w3schools.com/python/matplotlib_intro.asp) | [Pyplot tutorial](https://matplotlib.org/stable/tutorials/pyplot.html) |

---

## Orientation complete?

Suit fixed. Flash fact-checked. Rent... still due.

Save your work:

```bash
git add week1-python
git commit -m "orientation complete"
git push origin <your-name>
```

Then go touch grass or play GTA 6, grass in gta6 perhaps.
Week 2, Peter builds a bot to beat Flash.