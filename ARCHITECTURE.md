# Architecture Overview

## High-level flow

1. User turn arrives
2. Ingest and write candidates are evaluated
3. Short/session memory is updated
4. Memory layers are queried
5. Contradictions and open loops are surfaced
6. Pattern intuition emits early signals
7. Social and body-state layers contribute runtime markers
8. GlobalIntegrator builds `CognitiveState`
9. AdaptiveRouter selects route / skill weights
10. Response is generated
11. Fact and episode writes are committed
12. Trace, timeline, and debug-state are stored

## Main runtime objects

### CognitiveState
Per-turn integrated runtime object containing:
- active goal
- active topic
- active entities
- social profile
- body markers
- routing weights
- activated memories
- contradictions
- open loops
- dominant pattern
- confidence
- rationale

### Unified Cognitive Field (target architecture)
Planned stronger runtime workspace combining:
- reality
- memory
- goals
- risk
- simulation
- constraints
- situation

## Current implemented modules in EVA

- Fact Memory
- Episodic Memory
- Short / Session Memory
- Body State Layer
- Social Context Layer
- Pattern Intuition Layer
- Temporal Weight Layer
- Contradiction Resolver
- Global Integrator
- Adaptive Router
- Activation Manager
- Trace / Timeline / Debug Board

## Observability panels already present

- Overview
- Short Memory
- Facts
- Episodes
- Audit
- Cognitive
- Writes
- Retrieval
- Timeline
- Trace

## Why this matters

The architecture is designed to make the agent:
- more coherent across turns;
- more inspectable internally;
- better at handling conflicting memory;
- easier to debug and iterate.
