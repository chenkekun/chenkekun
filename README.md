# Hi, I'm Kekun Chen 👋

Independent researcher building reference implementations for **multimodal representation**, **sparse-MoE serving**, and **decentralized device coordination**.

[![Repositories](https://img.shields.io/badge/repositories-4-256991?style=flat-square)](https://github.com/chenkekun?tab=repositories)
[![License](https://img.shields.io/badge/license-Research-256991?style=flat-square)](https://github.com/chenkekun/OmniRep/blob/main/LICENSE)
[![Verified](https://img.shields.io/badge/claims-CI--verified-2ea44f?style=flat-square)](https://github.com/chenkekun/OmniRep/actions)

**English** | [简体中文](README.zh-CN.md)

---

## Focus

- **Multimodal representation** — one shared discrete token space across text, image, video, audio, sensor streams and control signals.
- **Sparse-MoE serving** — scheduling, prefix caching, and prefill/decode disaggregation for inference.
- **Decentralized coordination** — stable device identity, WAN-aware liveness, and speed-weighted multipath transport.
- **Reproducible methodology** — every published number is produced by a repository script and asserted in CI.

---

## Projects

### [OmniRep](https://github.com/chenkekun/OmniRep) · [中文](https://github.com/chenkekun/OmniRep/blob/main/README.zh-CN.md)

A unified discrete representation architecture for efficient long-sequence multimodal modeling. Text, image, video, audio, sensor streams and control signals share one token space with symmetric encode/decode. The numerical properties — streaming equivalence, sparse routing, memory decay, shared codebook, deterministic round trip — are verified with NumPy alone and asserted by CI.

`Python` · `NumPy` · `multimodal` · `sparse MoE` · `state space`

### [moe-serving-sim](https://github.com/chenkekun/moe-serving-sim) · [中文](https://github.com/chenkekun/moe-serving-sim/blob/main/README.zh-CN.md)

A pure-Python simulator for MoE inference serving: cache-aware routing, layered prefill, incremental expert transfer, speculative sparse prefill, and PD disaggregation. Every technique is a configurable switch; the ablation matrix attributes each gain to its mechanism.

`Python` · `serving` · `scheduling` · `ablation`

### [multipath-transport](https://github.com/chenkekun/multipath-transport) · [中文](https://github.com/chenkekun/multipath-transport/blob/main/README.zh-CN.md)

Zero-dependency Node.js building blocks for multi-device clusters: stable device fingerprints, WAN liveness probing that never mistakes a failed probe for absence, and speed-weighted multipath fragment transport that keeps slow links alive.

`Node.js` · `networking` · `fault tolerance`

### [evolve-loop](https://github.com/chenkekun/evolve-loop) · [中文](https://github.com/chenkekun/evolve-loop/blob/main/README.zh-CN.md)

A closed-loop framework for reproducible self-evaluation, agenda generation and rollback-safe iteration. Criteria are recomputed externally; promotion and rollback are explicit recorded decisions, never inferred from a threshold.

`Python` · `methodology` · `experiment tracking`

---

## Working principles

- **Claims must be checkable.** Every published number is produced by a script in the repository and asserted in CI.
- **Reproducible results.** Every claim is checkable in a single command.
- **Falsifiable design.** Each technique is a switch, each gain is attributed, each regression is detected.

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=chenkekun&show_icons=true&hide_title=true&theme=dark&bg_color=0b1220&border_color=1e2b47&text_color=dbe4f0&icon_color=4da3ff)](https://github.com/chenkekun)

## Contact

- GitHub: [@chenkekun](https://github.com/chenkekun)
- Website: [chenkekun.github.io/chenkekun](https://chenkekun.github.io/chenkekun/)
- Projects: [OmniRep](https://github.com/chenkekun/OmniRep) · [moe-serving-sim](https://github.com/chenkekun/moe-serving-sim) · [multipath-transport](https://github.com/chenkekun/multipath-transport) · [evolve-loop](https://github.com/chenkekun/evolve-loop)
