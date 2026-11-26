# Theory of Computer Science (TCS) – JFLAP Self-Learning Assignment
Student Name: Ritam
Roll No: 8
Class / Division: D12A
Subject: Theory of Computer Science (TCS) (26CMPC51)
Department: Department of Computer Engineering
Institution: Vivekanand Education Society's Institute of Technology (VESIT)
Faculty In-Charge: Mr. Sanjay Mirchandani

## Run it

Open `index.html` in a modern browser, or serve this folder locally:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The Google Fonts import is optional; the app uses local system fallbacks when offline.

## Lessons

1. **DFA:** recognize binary values divisible by 3.
2. **NFA:** recognize binary strings containing `101`.
3. **NFA to DFA:** subset construction for strings ending in `ab`.
4. **DFA minimization:** partition refinement for strings ending in `01`.
5. **Regular expression to DFA:** recognize `(a|b)*abb`.
6. **DFA to regular grammar:** strings that start with `0` and end with `1`.
7. **Mealy machine:** overlapping `101` sequence detector.
8. **Moore machine:** binary remainder modulo 3.
9. **Context-free grammar:** `S → aSbb | abb`, generating `aⁿb²ⁿ` for `n ≥ 1`.

Each lesson includes quick examples, an input runner, an outcome and trace, a machine map or production rules, a transition table, and a short conceptual note. On narrow screens, the topic navigation becomes a horizontal strip.

## Project structure

- `index.html` — application shell and semantic page layout
- `styles.css` — responsive visual design
- `app.js` — lesson data, machine definitions, simulators, and conversions


