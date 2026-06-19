# Paint Application

**Language:** C++ | **Timeframe:** April 2025 – May 2025

## Overview

A real-time interactive drawing application supporting freeform scribbles and geometric shapes (lines, rectangles, circles), built with a focus on clean object-oriented architecture and responsive rendering.

## System Design

The application is split into independently testable components:

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Input Handler   │ ──▶ │   Tool Manager    │ ──▶ │  Shape Renderer  │
│  (mouse/keyboard) │     │ (active tool state)│     │ (draws to canvas)│
└─────────────────┘     └──────────────────┘     └─────────────────┘
                                  │
                                  ▼
                          ┌──────────────┐
                          │ Canvas State  │
                          │  (undo/redo)  │
                          └──────────────┘
```

- **Input Handler** — captures raw mouse/keyboard events, decoupled from drawing logic
- **Tool Manager** — tracks which tool is active (pen, line, rectangle, circle) and routes input accordingly
- **Shape Renderer** — handles the actual rendering math for each shape type
- **Canvas State** — maintains the drawing history for undo/redo support

This separation meant any single component (e.g., adding a new shape type) could be modified without touching the others — the same interface-driven design philosophy used in larger multi-component systems.

## Key Engineering Decisions

- Chose an object-oriented hierarchy (`Shape` base class → `Line`, `Rectangle`, `Circle` subclasses) to keep rendering logic extensible
- Implemented real-time rendering that updates on every mouse-move event without perceptible lag
- Validated behavior across edge cases: drawing off-canvas, rapid tool switching, and overlapping shapes

## What I'd Do Differently

With more time, I'd add a formal test suite (this project predates my exposure to systematic test-case design from later coursework and the Tesla/Verizon-style validation work) and a serialization layer to save/load drawings.
