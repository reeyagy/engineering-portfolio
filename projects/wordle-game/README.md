# Wordle Game

**Language:** C++ | **Timeframe:** November 2024 – December 2024

## Overview

A fully functional Wordle-style word-guessing game built on an existing GUI framework, with word validation, color-coded feedback, and input validation.

## System Design

Three subsystems integrate into a single application loop:

```
┌──────────────────┐     ┌──────────────────┐     ┌───────────────────┐
│  Word List Module  │     │  Game State Module │     │  Feedback Renderer │
│ (validation, lookup)│ ◀──▶│ (guesses, attempts) │ ──▶ │ (color-coded tiles) │
└──────────────────┘     └──────────────────┘     └───────────────────┘
```

- **Word List Module** — validates guesses against a dictionary, rejects invalid words
- **Game State Module** — tracks guess count, remaining attempts, and win/loss conditions
- **Feedback Renderer** — computes per-letter status (correct / present / absent) and renders color feedback

## Test Cases Considered

| Scenario | Expected Behavior |
|---|---|
| Valid 5-letter word, not in dictionary | Reject, no guess consumed |
| Word with repeated letters (e.g., "ALLEY" vs guess "LEVEL") | Correct partial-match coloring per Wordle rules |
| Empty/short input | Reject, prompt for valid input |
| Final guess (6th attempt) incorrect | Game-over state, reveal answer |
| Correct guess on first attempt | Immediate win state |

Designing these test cases up front — before writing the feedback logic — caught a bug in how repeated letters were being colored, which is a common Wordle implementation pitfall.

## Key Engineering Decisions

- Used an existing GUI framework rather than building rendering from scratch, focusing engineering effort on game logic correctness
- Applied input validation at the boundary (before the word ever reaches game state) rather than scattering checks throughout
- Kept feedback computation as a pure function of (guess, answer) to make it independently testable
