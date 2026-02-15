# 🏠 Entelgia – Overview

_Entelgia is an experimental AI system exploring how internal structure—memory, emotion, reflection—shapes behavior via multi-agent dialogue._

This repository iד a **working, evolving architecture** — meant to be read, adapted, simplified, or reshaped for your own research and development.

**Entelgia’s approach:**
AI is not just about generating output, but about _internal state_, _history_, _self-reference_, and _dialogue-driven reasoning_.

---

## 🆕 Recent Evolution (v2.2.0)

Latest developments introduce:

- **Dynamic speaker selection:** Context-aware turn-taking instead of mechanical alternation
- **Varied seed strategies:** Six cognitive approaches (analogy, disagreement, reflection, etc.)
- **Rich context enrichment:** Integration of dialogue history, thoughts, and memories
- **Need-based meta-cognition:** The Fixy observer only intervenes when patterns actually warrant it

These reflect Entelgia’s evolution from mechanical dialogue to **adaptive conversation**, while always maintaining _meaningful internal state_.

---

## 🎯 Purpose

**Entelgia does _not_ aim to simulate human intelligence or consciousness.**  
Rather, it seeks to explore questions such as:

- How does **memory** influence behavior over time?
- What if emotional/symbolic states are _first-class_ citizens in computation?
- How can **reflection and observation** be embedded into a core AI loop?
- 🆕 How do varied cognitive strategies affect dialogue quality and emergence?
- 🆕 Can meta-cognitive intervention be _need-based_ instead of scheduled?

This repository is a **conceptual and practical starting point** – not a final answer.

---

## 👩‍💻 How to Use This Code

You are encouraged to:

- Extract ideas or components
- Refactor, simplify, or redesign the architecture
- Use _concepts_ rather than exact implementation
- Adapt parts of the system to your own projects or experiments
- Experiment with dialogue strategies (the modular design makes this easy)

> You do **not** need to adopt the entire structure to benefit.  
> If you only take one thing: **treat internal state as meaningful**—not just code layout.

---

## 🏗️ High-Level Architecture

**Conceptual core ideas:**

- **Agent:** The main loop for perception, decision, and action via dialogue
- **Memory:** Short- and long-term info (with persistence and change over time)
- **Emotion / Internal State:** Symbolic/weighted signals influencing behavior and interpretation
- **Observer / Reflection:** Logs, monitors, or reinterprets the system's own activity
- **Dialogue Engine:** Dynamic speakers and varied seed generation for richer conversations
- **Context Manager:** Smart integration of dialogue history, thoughts, and memories into agent prompts

> _Names, boundaries, and implementations may change as the project evolves._

---

## 🚦 Project Status

| Branch           | Description            | Status           |
| ---------------- | --------------------- | ---------------- |
| **v2.1.1**       | Stable Release         | ✅ Stable        |
| **v2.2.0 (main)**| Enhanced Dialogue      | 🚧 In Development|

- Experimental and intentionally unstable.
- Modular dialogue (under `entelgia/`) reflects architectural maturation and flexibility.
- Feedback and independent adaptations are welcome. There’s no obligation to contribute back.

---

## 📂 Repository Structure

```text
Entelgia/
├── Entelgia_production_meta.py      # Main system orchestrator (~2,600 lines)
│
├── entelgia/                        # 🆕 Enhanced dialogue module
│   ├── dialogue_engine.py           # Dynamic speakers + varied seeds
│   ├── enhanced_personas.py         # Character definitions
│   ├── context_manager.py           # Context enrichment
│   └── fixy_interactive.py          # Need-based observer
│
├── demo_enhanced_dialogue.py        # Quick 10-turn demonstration
├── test_enhanced_dialogue.py        # Dialogue tests (5)
│
├── tests/                           # Memory security tests (19)
│
├── README.md                        # Main documentation
├── Changelog.md                     # Version history
├── whitepaper.md                    # Theoretical foundation
└── requirements.txt                 # Dependencies
```

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/sivanhavkin/Entelgia.git
cd Entelgia

# Install dependencies
pip install -r requirements.txt
ollama pull phi3

# Run enhanced dialogue demo (recommended for first run)
python demo_enhanced_dialogue.py

# Run full system
python Entelgia_production_meta.py

# Run enhanced dialogue tests (5)
python test_enhanced_dialogue.py

# Run memory security tests (19)
pytest tests/ -v
```

---

## 🧠 Philosophy

> _"Internal state is not noise—it is signal."_

- 💾 Memory shapes behavior over time  
- 💭 Emotions are **functional signals** (not simulations)  
- 👁️ Self-observation enables improvement  
- 🆕 Structure enables emergence (patterns can’t be forced)  
- 🆕 Variety prevents stagnation (single templates limit growth)

---

## 📞 Getting Help

- 🐛 Issues: [GitHub Issues](https://github.com/sivanhavkin/Entelgia/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/sivanhavkin/Entelgia/discussions)
- 📧 Contact: Open an issue for questions

---

## 📜 Final Note

This project is offered openly.  
The architecture reflects research by Sivan Havkin and is always evolving.

Recent enhancements (v2.2.0) continue to explore how dialogue structure and cognitive variety shape emergent system behavior.

> _Use what is useful. Change what does not fit. Let the rest go._

---

👤 **Maintainer:** Sivan Havkin  
📊 **Quick Stats:**  
Version: v2.2.0 (dev)  
Tests: 24/24 passing ✅  
License: MIT  
Status: Research / Production Hybrid  
_Last Updated: 15 February 2026_