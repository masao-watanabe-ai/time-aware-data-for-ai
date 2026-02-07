# Time-Aware Decisions  
## Designing AI and Decision Systems with Bitemporal Databases

---

## 1. Introduction

Many AI and data-driven projects fail not because
their predictions are inaccurate,
but because they cannot explain **why a decision was made**.

PoCs work.
Models achieve acceptable accuracy.
Yet months later, the assumptions, rules, and context
behind past decisions are lost.

The system gradually turns into a black box.

The core problem is not AI itself,
but the absence of a data foundation
that preserves the **temporal structure of knowledge and decisions**.

---

## 2. Why History Matters in Decision Systems

Most conventional systems are designed to answer:
“What is true *now*?”

However, real-world decision-making requires answers to questions like:
- What was considered true at that time?
- Which rules were in effect when the decision was made?
- What knowledge did the system have access to?

Without these answers, accountability disappears.

---

## 3. Bitemporal Databases as a Foundation

XTDB approaches this problem from a fundamentally different angle:
**treating history as a first-class concept.**

It natively supports two independent time axes:
- **Valid Time** — when a fact is true in the real world
- **Transaction Time** — when the fact was recorded in the system

This bitemporal model makes it possible to
reconstruct past worlds *exactly as they were seen at the time*.

---

## 4. XTDB Beyond a Database

In this context, XTDB is not merely a storage engine.

It functions as:
- A foundation for preserving AI decision rationales
- An auditable knowledge base for contracts, rules, and design decisions
- An infrastructure for preventing PoCs from becoming intellectual dead ends

By combining immutability with bitemporality,
XTDB enables decision systems to retain memory over time.

---

## 5. Why XTDB Works Well with AI

AI systems constantly evolve:
- Models are updated
- Prompts change
- Rules are revised
- Knowledge bases expand

XTDB allows these changes to coexist historically,
instead of overwriting the past.

This makes it possible to:
- Track which knowledge informed each AI decision
- Reproduce outputs from previous system states
- Design explainability *from the beginning*, not as an afterthought

---

## 6. Representative Use Cases

Bitemporal data models are particularly effective in domains requiring accountability:

- Contract, legal, and compliance management
- Government regulations and retroactive rule application
- AI agent decision history tracking
- Web3, NFT, and user behavior analysis
- Knowledge graphs for reusing technical assets

---

## 7. System Architecture and Design Principles

Key architectural ideas include:
- Immutable data design
- Single Source of Truth (SSOT)
- Clear separation of responsibilities between AI, APIs, and UIs

Rather than optimizing for immediate updates,
the system is optimized for *reconstructability*.

---

## 8. Minimal Implementation Overview

A practical implementation can include:
- XTDB nodes as the authoritative data store
- Web APIs for PUT / GET operations
- Queries that retrieve system state at arbitrary past times

The focus is not performance tuning,
but preserving the integrity of decision history.

---

## 9. Design Considerations

Adopting a bitemporal database requires a shift in mindset:
- Moving away from RDB-centric thinking
- Accepting immutability as a feature, not a limitation
- Designing rule and model updates as historical events

This shift is essential for moving from PoC to production.

---

## 10. Conclusion

XTDB is not simply a database for storing data.
It is a foundation for **preserving decisions over time**.

By enabling precise reconstruction of past system states,
XTDB supports accountability in AI,
governance in organizations,
and long-term reuse of intellectual assets.

This document positions bitemporal databases
as a core design principle
for AI systems operating in domains where explanations matter.

## About This Document

This repository contains generalized and abstracted design notes
based on real-world system development experience.
All examples are intentionally anonymized.
This is not a production implementation.

## System Map

This repository is one component of a broader
**contract-first AI decision system architecture**.

For the overall structure, layer definitions, and reading paths,
see the system-level map:

👉 **AI Decision System Map**  
https://github.com/masao-watanabe-ai/ai-decision-system-map
