# Ishan Parihar — Agentic Infrastructure & Forward-Deployed Engineering

I design and operate the infrastructure autonomous agents run on: MCP servers, agent runtimes, memory systems, and protocol layers — in Rust, TypeScript, Python and Go.

**Global remote · IST overlap** · [ishanparihar.com](https://ishanparihar.com) · [LinkedIn](https://www.linkedin.com/in/ishan-parihar/) · [Email](mailto:contact@ishanparihar.com)

## Core Systems

| System | What it is | Agent surface |
|---|---|---|
| [artificial-route](https://github.com/ishan-parihar/artificial-route) | Minimal-RAM LLM gateway — one OpenAI-compatible endpoint over 276 providers, 19 routing strategies, static musl binary | OpenAI-compatible HTTP |
| [memory-wire](https://github.com/ishan-parihar/memory-wire) | Agent memory in a single static binary — retain / recall / reflect | HTTP + MCP stdio |
| [scorestrata](https://github.com/ishan-parihar/scorestrata) | Contract-first audio compiler — brief in, mastered WAV out, fully deterministic | CLI + MCP |
| [operant](https://github.com/ishan-parihar/operant) | Terminal-native ReAct agent runtime — 60+ tools, hybrid memory, channels | CLI + channels |
| [holon](https://github.com/ishan-parihar/holon) | Harness-agnostic agentic OS — a self-healing organization of persistent AI employees | 56 commands + MCP |
| [switchpost](https://github.com/ishan-parihar/switchpost) | Multi-platform publishing engine — registry-verified platform tiers behind one surface | MCP + REST |
| [tdg-rust](https://github.com/ishan-parihar/tdg-rust) | Secondary R&D: teleological memory graph — every memory a (content, embedding, telos) node | MCP, 50 tools |

## Engineering Principles

- **Static binaries.** Zero-dependency musl builds; services run on constrained hosts with no runtime to install.
- **PII redaction at the boundary.** Personal data is redacted before it enters any store or prompt path.
- **Bank isolation.** Memory and data are partitioned per principal — no cross-bank reads.
- **MCP/TOON surfaces.** Every system exposes an agent-facing interface: MCP tools or AXI-style CLIs with structured, token-efficient output.

## Working with me

Forward-deployed and fractional engagements: embed with the team, ship the agent infrastructure, leave the gates green. [Get in touch](mailto:contact@ishanparihar.com).

**Verified CI** (checked 2026-12-21): [artificial-route](https://github.com/ishan-parihar/artificial-route) 2,857/0 local, CI green 2026-12-07 · [scorestrata](https://github.com/ishan-parihar/scorestrata) 944/0 local, CI green 2026-12-05 · [tdg-rust](https://github.com/ishan-parihar/tdg-rust) 626/0 local, CI green 2026-12-05 · [memory-wire](https://github.com/ishan-parihar/memory-wire) 687/0, merged to `main` 2026-12-20. operant, holon and switchpost carry no CI badge until their suites run green.
