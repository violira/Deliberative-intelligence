# Deliberative Intelligence for Memory-Centered Agents

An engineering hypothesis, prototype architecture, and early implementation evidence from EVA.

## What this is

This repository proposes a practical architectural direction for long-running agents:

**use an explicit per-turn integration step over memory, context, contradiction signals, internal state, and behavior-shaping pressures before generating a response.**

We call that step a **cognitive tick**.

The claim is intentionally narrow:

- this is **not** a claim of solved intelligence;
- this is **not** a claim of human-equivalent cognition;
- this **is** a claim that agents become more coherent, adaptive, and inspectable when memory and behavior are organized as an integrated runtime state instead of a single opaque prompt-response stream.

## Core idea

Standard prompt-response systems are powerful, but they hide too much:

- why one memory was activated instead of another;
- why a contradiction mattered;
- why the tone changed;
- why the system became more cautious or more direct;
- why a previous fact was treated as outdated.

Our approach makes those pressures explicit.

## Main concepts

- **Cognitive Tick** — the synchronized runtime step that assembles active signals before response generation.
- **Unified Cognitive Field** — a shared workspace for reality, memory, goals, risk, internal state, and situational context.
- **Internal Councils** — a modeling abstraction for specialized pressures such as memory, risk, social adaptation, and pragmatic action.
- **CognitiveState** — the explicit per-turn runtime object used by the prototype.
- **Observability** — traces, timelines, fact writes, episode writes, retrieval inspection, and debug panels are part of the architecture.

## Prototype evidence: EVA

The ideas in this repository are not purely conceptual. They are already partially implemented in **EVA**, a working prototype with:

- fact memory with versioning and current-truth handling;
- episodic memory;
- short/session memory;
- body-state markers;
- social context;
- pattern intuition;
- temporal memory weighting;
- contradiction handling;
- traceability and debug board;
- automated tests and sandbox-style validation.

Recent internal runs show clear qualitative improvement over earlier versions:
the system now maintains topics longer, uses memory more actively, and exposes much more of its internal behavior through the board.

That does **not** prove general intelligence.
It does show that the architecture is producing observable behavioral gains.

## Repository structure

- `WHITEPAPER.md` — full engineering note
- `ARCHITECTURE.md` — architecture overview
- `PROTOTYPE_STATUS.md` — what EVA already implements
- `ROADMAP.md` — next implementation steps
- `LICENSE` — MIT

## Short formula

**Deliberative intelligence is not the output of a single prompt-response stream, but the result of integrating memory, context, conflict, state, and behavioral pressures within an explicit cognitive tick.**
