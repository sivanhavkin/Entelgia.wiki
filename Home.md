# 🏠 Entelgia – Overview

_Entelgia is an experimental AI project exploring how internal structures—such as memory, emotion, and reflection—shape behavior through multi-agent dialogue._

This repository is **not a finished product** and **not a production framework**.  
It is a working, evolving architecture to be **read, adapted, simplified, or reshaped** for your own purpose.

The project treats AI not just as an output generator, but as a system with _internal state_, _history_, _self-referential processes_, and _dialogue-driven reasoning_.

---

## 🆕 Recent Evolution (v2.2.0 – Development)

The latest development phase brings:

- **Dynamic speaker selection:** context-aware turn-taking (beyond fixed alternation)
- **Varied seed strategies:** 6 different cognitive approaches (analogy, disagreement, reflection, etc.)
- **Rich context enrichment:** dialogue history, agent thoughts, and memory integration
- **Need-based meta-cognition:** Observer “Fixy” intervenes only when patterns trigger

These advances represent a shift from mechanical dialogue to adaptive conversation—while keeping internal state at the heart of the system.

---

## 🎯 Purpose

Entelgia does **not** aim to simulate human intelligence or consciousness.  
Instead, it explores key questions:

- **How does memory influence behavior over time?**
- **What happens when symbolic or emotional states are treated as first-class?**
- **How can reflection/observation be built into the core loop?**
- 🆕 **How do cognitive strategy and dialogue variety affect emergence?**
- 🆕 **Can meta-cognitive intervention be “need-based”?**

This repo is a _conceptual and practical starting point_, not a final answer.

---

## 👩‍💻 How YOU Can Use This Code

- **Extract ideas or components**
- **Refactor, simplify, and redesign** as you see fit
- **Build from concepts, not implementation details**
- **Adapt parts of the system for your own projects or research**
- **Experiment easily with dialogue structures (the modular design makes this simple)**
- **You do NOT need the whole architecture to benefit**

> If you take only one thing: _Treat internal state as meaningful, not just code._

---

## 🏗️ High-Level Architecture

- **Agent:** Main loop driving perception, decision, and action through dialogue
- **Memory:** Short/long-term information, persistent and evolving
- **Emotion / Internal State:** Symbolic or weighted signals biasing behavior
- **Observer / Reflection:** Logs, monitors, and reinterprets system activity
- **Dialogue Engine:** Dynamic speaker and seed selection for richer conversations
- **Context Manager:** Smart integration of history, thoughts, and memory into prompts

_Names, boundaries, and implementations may change as the project evolves._

---

## 🚦 Project Status

| Branch       | Description            | Status       |
| ------------ | --------------------- | ------------ |
| v2.1.1       | Current Stable Release | ✅ Stable    |
| v2.2.0 (main)| Enhanced Dialogue      | 🚧 In Dev    |

- **Intentional instability/experimentation.** Classes, structure, and concepts may shift as understanding deepens.
- Modular dialogue components in `entelgia/` reflect an architectural evolution.
- Feedback and adaptation are welcome—**no obligation to contribute back.**

---

## 📂 Repository Structure

```text
Entelgia/
├── Entelgia_production_meta.py      # Main orchestrator (~2,600 lines)
│
├── entelgia/                        # 🆕 Enhanced dialogue module
│   ├── dialogue_engine.py           # Dynamic speakers & varied seeds
│   ├── enhanced_personas.py         # Character definitions
│   ├── context_manager.py           # Context enrichment
│   └── fixy_interactive.py          # Need-based observer
│
├── demo_enhanced_dialogue.py        # Quick 10-turn demo
├── test_enhanced_dialogue.py        # Dialogue tests (5)
│
├── tests/                           # Security tests (19)
│
├── README.md                        # Main documentation
├── Changelog.md                     # Version history
├── whitepaper.md                    # Theoretical foundation
└── requirements.txt                 # Dependencies
```
---


## 🔎 Quick Start

```bash
# Clone repository
git clone https://github.com/sivanhavkin/Entelgia.git
cd Entelgia

# Install dependencies
pip install -r requirements.txt
ollama pull phi3

# Run enhanced dialogue demo (recommended)
python demo_enhanced_dialogue.py

# Run full system
python Entelgia_production_meta.py

# Run enhanced dialogue tests (5)
python test_enhanced_dialogue.py

# Run memory security tests (19)
pytest tests/ -v
```

---

## 💡 Philosophy

> _"Internal state is not noise—it is signal."_

- 💾 Memory shapes behavior over time
- 💭 Emotions are **functional signals** (not mere simulation)
- 👁️ Self-observation enables improvement
- 🆕 Structure enables emergent patterns
- 🆕 Variety prevents stagnation

---

## 📞 Getting Help

- 🐛 **Issues:** [GitHub Issues](https://github.com/sivanhavkin/Entelgia/issues)
- 💬 **Discussions:** [GitHub Discussions](https://github.com/sivanhavkin/Entelgia/discussions)
- 📧 **Contact:** Open an issue for any question

---

## 📝 Final Note

This project is offered openly.<br>
_The outline and research reflect work by Sivan Havkin as part of Entelgia._

Recent enhancements push forward the exploration of dialogue structure and emergent intelligence.

> _Use what is useful. Change what does not fit. Let the rest go._

---

👤 **Maintainer:** Sivan Havkin  

📊 **Quick Stats:**  
Version: v2.2.0 (stable)  
Tests: 24/24 passing ✅  
License: MIT  
Status: Research / Production Hybrid  
_Last Updated: 15 February 2026_