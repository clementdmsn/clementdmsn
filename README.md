# Agent Runtime Portfolio

I work on the layer around language models that turns a response into controlled system behavior.

The projects below explore that layer at three different scales: a small runtime kernel, a larger developer-agent runtime, and an experimental action-boundary project built around NetHack.

## Projects

### agent-action-runtime

Minimal runtime kernel for structured agent actions.

Repository: https://github.com/clementdmsn/agent-action-runtime

It focuses on the basic control loop behind agent systems:

- typed action requests
- policy decisions outside prompt text
- workspace-limited filesystem access
- constrained shell execution
- structured observations and errors
- JSONL traces
- replay
- tests and CI

This is the shortest project to review. It is meant to show the core shape of the runtime without a model loop, memory, skills, Docker, or a UI.

Suggested reviewer path:

1. `src/aar/contracts.py`
2. `src/aar/policy.py`
3. `src/aar/sandbox.py`
4. `src/aar/runtime.py`
5. `tests/test_runtime.py`

### wallace-agent-runtime

Local-first AI agent runtime for developer workflows.

Repository: https://github.com/clementdmsn/wallace-agent-runtime

Wallace is the larger system. It combines model streaming, tool calls, skill routing, policy checks, sandboxed local execution, observability, Docker setup, and offline evals.

The main demo is an OWASP-assisted security review where the runtime selects a skill, enforces ordered tool use, requires OWASP reference retrieval before final findings, and records inspectable traces.

Suggested reviewer path:

1. `docs/design-decisions.md`
2. `docs/architecture.md`
3. `agent/agent.py`
4. `agent/agent_skill_policy.py`
5. `skills/selection.py`
6. `evals/offline_runner.py`

### nethack-agent-boundary

NetHack action-boundary experiment.

Repository: https://github.com/clementdmsn/nethack-agent-boundary

This project uses NetHack as a rough environment for studying grounded action choices. The runtime reads the terminal, builds a compact scene, generates valid high-level actions, tracks active procedures, handles repeated mechanics in code, and records traces for review.

The important part is the boundary between tactical judgment and mechanical control. The language model picks from a grounded action catalog. The surrounding code owns pathfinding, corridor following, door retries, pickup mechanics, interruption rules, and low-level keys.

Suggested reviewer path:

1. `docs/demo/corridor_follow_trace.md`
2. `docs/demo/hostile_interrupt_pickup_trace.md`
3. `prompting/action_catalog.py`
4. `model/action_contract.py`
5. `model/execution.py`
6. `procedures/corridor.py`

## Common Thread

All three projects are about making agent behavior inspectable and bounded.

The recurring pieces are:

- explicit action contracts
- narrow execution surfaces
- policy checks in ordinary code
- traces that explain what happened
- tests and offline scenarios for behavior that would otherwise be hard to reason about
- honest limits around sandboxing, determinism, and model quality

The goal is to build systems where language models can be useful without giving them an unlimited interface to the host environment.

## Systems Background

### Homelab-Writeup

Enterprise-style virtual lab with Proxmox, OPNsense, Active Directory, VLAN segmentation, DHCP relay, DMZ services, and WireGuard administration.

This project shows infrastructure and security thinking around network boundaries, service isolation, firewall policy, and operational tradeoffs.

Repository: https://github.com/clementdmsn/Homelab-Writeup

### Emulateur-CHIP-8

Small Python CHIP-8 emulator covering opcode execution, memory and register state, timers, display output, and keyboard input.

It is a compact project, but it still reflects useful runtime fundamentals: instruction dispatch, state transitions, and a clear execution loop.

Repository: https://github.com/clementdmsn/Emulateur-CHIP-8
