# Entelgia – Overview

Entelgia is an experimental AI system exploring how internal structures such as memory, emotion, and reflection shape behavior through multi-agent dialogue.

This repository is not a finished product and not a production framework. It is a working, evolving architecture meant to be read, adapted, simplified, or reshaped for other purposes.

The project treats AI not only as an output generator, but as a system with internal state, history, self-referential processes, and **dialogue-driven reasoning**.

---

## 🆕 Recent Evolution (v2.2.0 - Development)

The latest development introduces **enhanced dialogue capabilities** that explore how varied cognitive strategies and dynamic interaction patterns affect emergent behavior:

**New capabilities in `main` branch:**
- **Dynamic speaker selection** - Context-aware turn-taking rather than mechanical alternation
- **Varied seed strategies** - 6 different cognitive approaches (analogy, disagreement, reflection, etc.)
- **Rich context enrichment** - Integration of dialogue history, thoughts, and memories
- **Need-based meta-cognition** - Fixy observer intervenes only when patterns warrant attention

These changes reflect an evolution from **mechanical dialogue** to **adaptive conversation** while maintaining the core philosophy of internal state as meaningful.

---

## Purpose of This Repository

The goal of Entelgia is not to simulate human intelligence or consciousness directly.

Instead, it aims to explore questions such as:

- How does **memory influence behavior over time**?
- What happens when **emotional or symbolic states** are treated as first-class components?
- How can **reflection and observation** be embedded into an AI system's core loop?
- **🆕 How do varied cognitive strategies** affect dialogue quality and emergence?
- **🆕 Can meta-cognitive intervention** be need-based rather than scheduled?

This repository is offered as a conceptual and practical starting point, not as a final answer.

---

## How This Code Is Meant to Be Used

You are encouraged to:

- Extract individual ideas or components
- Refactor, simplify, or redesign the architecture
- Use concepts rather than exact implementations
- Adapt parts of the system to your own projects or experiments
- **🆕 Experiment with dialogue strategies** - The new modular design makes this easier

You do not need to adopt the entire structure to make use of this repository.

If you only take one thing from this project, let it be the way **internal state is treated as meaningful**, not the specific code layout.

---

## High-Level Architecture

At a conceptual level, the system is organized around a small number of core ideas:

**Agent**  
The main loop that drives perception, decision-making, and action through dialogue.

**Memory**  
Structures for short-term and long-term information, including persistence and change over time.

**Emotion / Internal State**  
Symbolic or weighted signals that influence behavior and interpretation.

**Observer / Reflection**  
Mechanisms that log, monitor, or reinterpret the system's own activity.

**🆕 Dialogue Engine**  
Dynamic speaker selection and varied seed generation that enable richer, less predictable conversations.

**🆕 Context Manager**  
Smart integration of dialogue history, thoughts, and memories into agent prompts.

Names, boundaries, and implementations may change as the project evolves.

---

## Project Status

**Current stable release:** v2.1.1 (Production-ready)  
**Development branch:** v2.2.0 (Enhanced dialogue - `main` branch)  
**Status:** Intentionally experimental

Entelgia is intentionally experimental.

Classes, file structure, and concepts may shift as understanding deepens. This instability is part of the process, not a flaw.

The recent addition of **modular dialogue components** (`entelgia/` package) reflects an architectural maturation while preserving experimental flexibility.

Feedback, questions, and independent adaptations are welcome, but there is no obligation to contribute back.

---

## Repository Structure

**Core system:**
- `Entelgia_production_meta.py` - Main orchestrator (~2,600 lines)

**🆕 Enhanced dialogue module:**
- `entelgia/dialogue_engine.py` - Dynamic speakers & varied seeds
- `entelgia/enhanced_personas.py` - Rich character definitions
- `entelgia/context_manager.py` - Smart context enrichment
- `entelgia/fixy_interactive.py` - Need-based meta-cognition

**Testing & demonstration:**
- `test_enhanced_dialogue.py` - 5 dialogue system tests
- `demo_enhanced_dialogue.py` - Quick 10-turn demonstration
- `tests/` - 19 memory security tests

**Documentation:**
- `README.md` - Main documentation
- `Changelog.md` - Version history
- `whitepaper.md` - Theoretical foundation
- Wiki pages - Conceptual documentation

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/sivanhavkin/Entelgia.git
cd Entelgia

# Install dependencies
pip install -r requirements.txt
ollama pull phi3

# 🆕 Run enhanced dialogue demo (recommended first run)
python demo_enhanced_dialogue.py

# Run full system
python Entelgia_production_meta.py

Testing-
# 🆕 Enhanced dialogue tests (5 tests)
python test_enhanced_dialogue.py

# Memory security tests (19 tests)
pytest tests/ -v
```

📂 Repository Structure
Entelgia/
├── 📄 Entelgia_production_meta.py    # Main system (~2,600 lines)
│
├── 📁 entelgia/                      # 🆕 Enhanced dialogue module
│   ├── dialogue_engine.py            # Dynamic speakers + seeds
│   ├── enhanced_personas.py          # Character definitions
│   ├── context_manager.py            # Context enrichment
│   └── fixy_interactive.py           # Need-based observer
│
├── 🎬 demo_enhanced_dialogue.py      # Quick 10-turn demo
├── 🧪 test_enhanced_dialogue.py      # Dialogue tests (5)
├── 📁 tests/                         # Security tests (19)
│
├── 📖 README.md                      # Main documentation
├── 📋 Changelog.md                   # Version history
├── 📜 whitepaper.md                  # Theoretical foundation
└── ⚙️ requirements.txt               # Dependencies


📚 Wiki Navigation
Explore detailed documentation:

Conceptual Foundation
🎯 [Philosophy & Motivation](https://github.com/copilot/c/Philosophy-&-Motivation) – Why Entelgia exists
🏗️ [Architecture (High Level)](https://github.com/copilot/c/Architecture-(High-Level)) – System design
📊 [Status & Evolution](https://github.com/copilot/c/Status-&-Evolution) – Roadmap & history
Practical Guides
🚀 [How to Use This Repository](https://github.com/copilot/c/How-to-Use-This-Repository) – Installation & usage
External Resources
📄 [README](https://github.com/sivanhavkin/Entelgia/blob/main/README.md) – Main docs
📋 [Changelog](https://github.com/sivanhavkin/Entelgia/blob/main/Changelog.md) – Versions
📜 [Whitepaper](https://github.com/sivanhavkin/Entelgia/blob/main/whitepaper.md) – Theory
🌟 Key Features
Core System
🤖 Multi-agent dialogue (Socrates, Athena, Fixy)
💾 Persistent memory (STM + LTM)
🔐 Memory security (HMAC-SHA256)
💭 Emotion tracking with intensity metrics
🌙 Dream cycles (memory promotion)
👁️ Meta-cognition (observer-based)
🆕 Enhanced Dialogue (v2.2.0)
🎭 Dynamic speakers (context-aware)
🌱 6 seed strategies (varied prompts)
🧠 Rich context (8 turns + 6 thoughts + 5 memories)
🔍 Smart Fixy (need-based intervention)

💡 Philosophy
"Internal state is not noise—it is signal."

Entelgia believes that:

💾 Memory shapes behavior over time
💭 Emotions are functional signals (not simulations)
👁️ Self-observation enables improvement
🆕 Structure enables emergence (patterns cannot be forced)
🆕 Variety prevents stagnation (single templates limit growth)
📞 Getting Help
🐛 Issues: [GitHub Issues](https://github.com/sivanhavkin/Entelgia/issues)
💬 Discussions: [GitHub Discussions](https://github.com/sivanhavkin/Entelgia/discussions)
📧 Contact: Open an issue for questions
📜 Final Note
This project is offered openly.

The architectural outline reflects research by Sivan Havkin as part of the Entelgia project.

Recent enhancements (v2.2.0) continue exploring how dialogue structure and cognitive variety influence emergent system behavior.

These pages describe evolving concepts—exploratory documentation, not fixed specifications.

👤 Maintainer
Created and maintained by [Sivan Havkin](https://github.com/sivanhavkin)

📊 Quick Stats
Version: v2.1.1 (stable) | v2.2.0 (dev)
Tests: 24/24 passing ✅
License: MIT
Status: Research / Production Hybrid
Last Updated: February 2026
Entelgia is an open, experimental system.

Feedback, questions, and independent adaptations are welcome—but there is no obligation to contribute back.

"Use what is useful. Change what does not fit. Let the rest go."