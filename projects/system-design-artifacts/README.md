# System Design Artifacts — Walmart Advanced Software Engineering Simulation

**Tools:** Java, UML, ER Modeling | **Completed:** June 2026

## Overview

These artifacts were produced as part of Walmart's Advanced Software Engineering Virtual Experience Program (Forage), simulating real engineering tasks across system design, algorithms, and database modeling for Walmart's shipping and pet departments.

## 1. Heap Data Structure (Java)

Designed and implemented a custom heap data structure to optimize a shipping-department data-processing workflow.

- Solved a priority-queue-style problem where shipment items needed efficient retrieval by priority
- Validated correctness against edge cases: empty heap, single-element heap, and worst-case insertion order
- Focused on algorithmic efficiency — O(log n) insertion and extraction

## 2. UML Class Diagram — Multi-Mode Data Processor

```
┌─────────────────────────┐
│     DataProcessor         │
├─────────────────────────┤
│ - mode: ProcessingMode     │
│ - dbConnection: DBConnector│
├─────────────────────────┤
│ + process(data): Result    │
│ + setMode(mode)            │
│ + connect(): boolean        │
└─────────────────────────┘
            │
            ├──────────────┐
            ▼              ▼
┌─────────────────┐  ┌──────────────────┐
│  BatchMode        │  │  RealTimeMode      │
│ (scheduled jobs)   │  │ (live data stream)  │
└─────────────────┘  └──────────────────┘
```

This diagram modeled a data processor that needed to support two distinct operating modes (batch and real-time) while sharing a common database connection interface. Defining this up front — before any code was written — surfaced a design question early: should mode-switching be allowed mid-run? (Resolved: no, mode is fixed at initialization to avoid race conditions.)

## 3. Entity Relationship Diagram — Pet Department Database

```
┌───────────┐       ┌────────────────┐       ┌───────────┐
│  Product   │──────▶│  InventoryStock  │◀──────│  Warehouse │
└───────────┘  1:N  └────────────────┘  N:1   └───────────┘
      │
      │ 1:N
      ▼
┌───────────┐
│  OrderItem │
└───────────┘
```

Modeled the data relationships needed to support Walmart's pet department: products, warehouse inventory levels, and order tracking. Captured all stated business requirements (multi-warehouse stock tracking, per-product order history) while keeping the schema normalized to avoid data duplication.

## Why This Matters for Systems Work

These three artifacts represent the same workflow used in systems engineering: **translate ambiguous requirements → produce a verifiable design artifact → validate the design before implementation.** The UML and ER diagrams in particular are direct examples of defining system architecture and interfaces before integration begins.
