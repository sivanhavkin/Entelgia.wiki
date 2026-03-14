# Architecture — High-Level Overview

Entelgia is organized as a set of **loosely coupled cognitive components** interacting through a **shared execution loop**.

The system is intentionally structured for **clarity of roles** and **architectural experimentation**, rather than strict modular boundaries or rigid interfaces.

**Goal:** explore how internal structure — **memory**, **signals**, **dialogue**, and **observation** — shapes system behavior over time.

---

## 🌟 Core Architectural Concepts

At a high level, the system revolves around several key building blocks.

---

## 1) Agent

The **Agent** represents the central execution loop of the system.

**Responsibilities include:**
- receiving input or contextual information
- consulting internal state and memory
- generating actions or dialogue responses
- advancing the system through time

Agents are **stateful** entities — their behavior is shaped by:
- stored memories
- internal signals
- prior dialogue history

> In Entelgia, reasoning primarily unfolds through **multi-agent dialogue**.

---

## 2) Memory

Memory is treated as a **behavioral driver**, not merely storage.

The architecture supports **layered memory**:

- **Short-Term Memory (STM)** — stores recent dialogue turns and internal thoughts  
- **Long-Term Memory (LTM)** — persistent storage (SQLite) for significant experiences

**Memory mechanisms include:**
- selective recall
- emotional importance thresholds
- contextual relevance filtering
- dream-cycle resurfacing of suppressed memories

**Result:** past experience actively influences future behavior.

---

## 3) Internal State / Emotional Signals

Internal signals represent symbolic or weighted state variables that **bias reasoning**.

These signals influence:
- attention allocation
- interpretation of dialogue
- response tendencies
- memory persistence

**Examples include:**
- emotional intensity
- conceptual conflict
- internal pressure metrics

> Emotion is treated as a **functional computational signal**, not a simulation of human feelings.

---

## 4) Dialogue Engine

Dialogue is the **primary reasoning structure** in Entelgia.  
Multiple agents interact to develop ideas through conversation.

**Core agents include:**
- **Socrates** — conceptual questioning and analytical probing  
- **Athena** — synthesis and structured reasoning  
- **Fixy** — observer agent responsible for diagnostics and meta-cognitive oversight  

**The dialogue system includes:**
- dynamic speaker selection
- multiple cognitive seed strategies
- topic-aware style modulation
- conflict and stagnation tracking

**Result:** conversation becomes the mechanism through which reasoning evolves.

---

## 5) Observer / Reflection

The observer layer enables the system to treat its own behavior as **data**.

**Key responsibilities:**
- monitoring dialogue dynamics
- detecting circular reasoning
- identifying stagnation or deadlock
- triggering meta-cognitive intervention when needed

Observation occurs **within** the execution loop, not only externally.

---

## 6) Research System

When dialogue uncertainty increases, the system can trigger **external research**.

This subsystem provides:
- topic-grounded web search
- compact query rewriting
- controlled context injection
- cooldown between research operations

External information is integrated **only when relevant** to the active topic.

---

## 🔄 Conceptual Execution Flow

A simplified view of the system loop:

1. Input (or contextual state) is received  
2. Memory and internal signals are consulted  
3. Dialogue agents generate responses  
4. Observer analyzes dialogue dynamics  
5. Memory and internal state are updated  
6. The loop repeats — allowing behavior to evolve across time  

This cycle creates **continuity** between interactions.

---

## 🧠 CoreMind (Cognitive Module Structure)

In Entelgia **3.x**, the architecture is conceptually organized as a set of cognitive modules:

```text
CoreMind
├── ConsciousCore
├── MemoryCore
├── EmotionCore
├── LanguageCore
├── BehaviorCore
└── ObserverCore
```

These modules coordinate the system’s reasoning, memory handling, emotional regulation, and reflective observation.

---

## 🧭 Design Principles

### Concepts over Implementation
The focus is on architectural ideas rather than rigid structures.

### Loose Coupling
Components can be replaced, simplified, or removed without breaking the system.

### Emergence over Prescription
Behavioral patterns should emerge from structure, not be forced by templates.

### Evolution over Stability
The architecture evolves as new ideas are tested.

---

## 🚫 Not a Classical Framework

Entelgia is not:
- a reusable AI library
- a stable API platform
- a production-ready framework

Instead, it is a **research architecture** for exploring structured AI cognition.

---

## 📝 Closing Note

The architecture is intentionally incomplete.

Its purpose is not to prescribe a final solution, but to provide a structure within which new ideas about **memory**, **dialogue**, and **internal state** can be explored.

---

**Last updated:** March 2026  
**Version:** Entelgia 3.0.0