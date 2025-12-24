# GraphicTermux Architecture

GraphicTermux is designed as a modular, Termux-based graphics system.
The architecture is intentionally language-agnostic and headless.

This document describes *principles and responsibilities*, not directory listings.

---

## Core Principles

- **Termux-first runtime**
  GraphicTermux relies on the Termux environment as its primary runtime layer.
  This is a design decision, not an implementation detail.

- **Headless by default**
  No GUI or windowing system is required.
  Rendering, transformation and inspection are performed without graphical dependencies.

- **Deterministic outputs**
  Given the same input and configuration, outputs must be reproducible.

- **Explicit state**
  Cache, logs and runtime state are separated from source code.

---

## Subsystems Overview

### Core
Responsible for:
- internal scene representation
- rendering pipeline
- format-agnostic processing

### CLI
Provides:
- user-facing command-line interface
- orchestration of rendering and inspection tasks

### Runtime
Handles:
- environment detection (Termux, OS, platform)
- runtime capabilities and constraints

### Cache
Manages:
- intermediate artifacts
- rendered outputs
- controlled cleanup and inspection

### Logging
Provides:
- structured logging
- debug and trace capabilities
- reproducible execution diagnostics

---

## Non-Goals

GraphicTermux intentionally does **not** include:
- a graphical windowing system
- a standalone GUI application
- platform-specific UI abstractions

---

## Evolution

This architecture is expected to evolve.
Subsystem boundaries are considered stable, implementations are not.
