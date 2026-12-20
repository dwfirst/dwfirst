[![COGNITIVE HAVEN](https://img.shields.io/badge/COGNITIVE_HAVEN-Flagship_Umbrella_Architecture-6F9E8E?style=for-the-badge&logo=github&logoColor=black)](https://github.com/dwfirst/COGNITIVE_HAVEN)

# Dwane Kimbrough (dwfirst)

**Audio Engineer · Hardware Tech · Systems & Local-AI Builder**

[![Shipped](https://img.shields.io/badge/Code-Shipped_Software-2ea44f?style=for-the-badge)](#1-shipped-software--active-builds) [![Specs](https://img.shields.io/badge/Blueprints-Hardware_&_Specs-0078D6?style=for-the-badge)](#2-engineering-specifications--hardware-blueprints) [![Concepts](https://img.shields.io/badge/Lab-Concepts_&_Essays-555555?style=for-the-badge)](#3-umbrella-architectures-design-fiction--hypotheses) [![HitHand Downloads](https://img.shields.io/github/downloads/dwfirst/HitHand-Audio/total?style=for-the-badge&label=HitHand%20Audio%20Downloads&color=1B3B6F)](https://github.com/dwfirst/HitHand-Audio/releases/latest) [![HitHand Master Downloads](https://img.shields.io/github/downloads/dwfirst/HitHand_master/total?style=for-the-badge&label=HitHand%20Master%20Downloads&color=1B3B6F)](https://github.com/dwfirst/HitHand_master/releases/latest)

My background is music production, audio engineering, and hands-on electronics repair. Because I've spent years fixing real hardware and mixing tracks, I hate bloated software, cloud lock-in, and unnecessary abstractions.

Everything here is built for practical use on constrained local machines: zero-latency C++17 audio plugins, tick-level trading tools, offline AI memory engines, and hardware blueprints grounded in real power and thermal limits. AI tools help me write and refactor faster, while I handle the architecture, compile every build, and stress-test it on live hardware.

### 1. Shipped Software & Active Builds

| Project | What It Is | Stack & Status |
| :--- | :--- | :--- |
| **[HitHand-Audio](https://github.com/dwfirst/HitHand-Audio)** | Boutique zero-latency VST3 audio suite (`Hithand1` channel strip, `Hithand2` vocal reverb, `Hithand3` psychoacoustic master/translation analyzer). Zero runtime bloat, no DRM. | C++17, CMake, Win x64 / macOS Universal VST3 · **Active Release (`v1.0`, MIT)** |
| **[HitHand_master](https://github.com/dwfirst/HitHand_master)** | Standalone 64-bit pure C++17 mastering workstation and waveform editor with zero external dependencies. | C++17, Direct2D / CoreAudio, Win x64 / macOS Universal · **Active Release (`v1.0.0`, MIT)** |
| **[bybit-hft-impulse-bot](https://github.com/dwfirst/bybit-hft-impulse-bot)** | Semi-automated HFT scalping terminal for Bybit perpetual futures catching micro-rebounds after liquidation cascades. Includes `RiskGuard`, throttled REST proxy, and server-side SL. | Python 3.11+, `asyncio`, `PyQt6`, `pybit` V5 · **Working Prototype (MIT)** |
| **IRIS (`v4.4`)** *(Private)* | Portable local-first AI brain running strictly on CPU without cloud dependencies. Features multi-layer memory (`rubert-tiny2` + Chroma), KV-cache rollback dream cycles, and sandboxed code self-inspection. | Python 3.12, `llama.cpp` (GGUF), Chroma, Native HTTP/SSE · **Active Private System** |

---

### 2. Engineering Specifications & Hardware Blueprints

*Full architectural specs, component topologies, power/thermal budgets, and maturity tags (`[COTS]`, `[PROTO]`, `[CONCEPT]`). No implementation code.*

| Repository | Scope | Maturity |
| :--- | :--- | :--- |
| **[daxsi-explorer](https://github.com/dwfirst/daxsi-explorer)** | Kinetic field-science lab on Cybertruck: 448 GB VRAM edge NVIDIA cluster, snapshot hyperspectral sensors, Starlink orbital validation. | Engineering Spec · **TRL 2–3** |
| [**optibolt-grid**](https://github.com/dwfirst/optibolt-grid) | Decentralized 5 km road neural cells combining screw-anchored optical markers, autonomous patrol drones, and cloud-free edge reflex loops. | System & HW Spec · **TRL 1–2** |
| **[simbiosis_homes](https://github.com/dwfirst/simbiosis_homes)** | Modular cold-climate residential habitat heated by waste heat from a hot-swappable AI compute spine with greenhouse integration. | Architectural Spec · **Concept** |
| **[mobile_server_book](https://github.com/dwfirst/mobile_server_book)** | Portable, fanless, off-grid server node for local hosting and storage. Includes BOM, thermal limits, and trade-offs. | Hardware Spec · **Concept** |
| **[law_nod](https://github.com/dwfirst/law_nod)** | Air-gapped local multi-tier LLM cluster (`14B` → `70B` → `120B`) with Qdrant RAG and Firecracker MicroVM airlock for confidential legal/domain auditing. | System Spec · **TRL 1–2** |
| **[cascade](https://github.com/dwfirst/cascade)** | Self-correcting multi-agent Telegram debate orchestration engine (`Decomposer` → `Advocate`/`Critic` → `Judge` → `Strategy Memory`). | Architecture Spec · **Concept** |
| **[strato_eye](https://github.com/dwfirst/strato_eye)** | High-altitude stratospheric HAPS platform with 360° edge NPU vision cluster and air-gapped local SLM core. | Aerospace Spec · **TRL 2** |
| **[cryo_quantum_node](https://github.com/dwfirst/cryo_quantum_node)** | Mobile, radiation-shielded 77 K NV-diamond hybrid compute and optical DC bridge unit. | Hardware Spec · **TRL 2** |
| **[Camera_multiverse](https://github.com/dwfirst/Camera_multiverse)** | 5-layer concentric cryogenic sensor array (77 K LN2 veto + solid-state CEvNS recoil core) for physical entropy harvesting. | Applied Physics Spec · **TRL 1–2** |
| **[quantum_sim](https://github.com/dwfirst/quantum_sim)** | Dual-track sim-to-real robotics curriculum and four-cluster entropy calibration blueprint for embodied AI. | System Spec · **TRL 1–2** |
| [**embodied-reasoning-bench**](https://github.com/dwfirst/embodied-reasoning-bench) | Adversarial multi-turn cognitive probes testing physical geometry, resource parasitism, and systemic duty vs. local empathy in embodied AI. | Cognitive Benchmark · **TRL 2** |
| **[ai_module_cyberpunk](https://github.com/dwfirst/ai_module_cyberpunk)** | Industrial and brand concept for a luxury 4-smartphone local compute swarm dock aimed at flagship OEM R&D (Google, Apple, Samsung). | Brand / HW Concept · **v0.1** |

---

### 3. Umbrella Architectures, Design Fiction & Hypotheses

| Repository | Scope | Maturity |
| :--- | :--- | :--- |
| **[COGNITIVE_HAVEN](https://github.com/dwfirst/COGNITIVE_HAVEN)** | Umbrella topology for grid-independent distributed operator nodes across four passport jurisdictions ("Matrices"). | Umbrella Blueprint · **TRL 1–2** |
| **[ARCH-MONOLITH](https://github.com/dwfirst/ARCH-MONOLITH)** | EMP-proof, self-powered underground computing bunker using passive mechanics, cryostat core, and FSOC laser uplinks. | Speculative Design · **Concept** |
| **[hexacore-monolith](https://github.com/dwfirst/hexacore-monolith)** | Six heterogeneous chiplets (`CPU`, `GPU`, `2× NPU`, `2× DDR7`) in hexagonal symmetry around a shared UCIe/L4 central hub. | Processor Concept · **Design Fiction** |
| **[AI-NATIVE-OS](https://github.com/dwfirst/AI-NATIVE-OS)** | Model-agnostic OS architecture separating an immutable Linux host, root-isolated container sandboxes, and an ephemeral Wayland UI. | OS Concept · **Outline** |
| **[matrix_v01](https://github.com/dwfirst/matrix_v01)** | Structured philosophical and economic hypothesis examining biological cognitive diversity as a binding constraint on ASI scaling. | Analytical Essay · **Hypothesis** |
| **[H-r](https://github.com/dwfirst/H-r)** | Exploratory repository in active development. | [**WIP**](https://github.com/dwfirst/WIP) |

### Stack & Tooling

| Domain | Technologies & Runtime |
| :--- | :--- |
| **Audio DSP & Native** | `C++17` · `CMake` · `VST3 SDK-free` · `Win32 / GDI+` |
| **Local AI & Memory** | `Python 3.12` · `llama.cpp (GGUF)` · `ChromaDB` · `rubert-tiny2` |
| **Execution & UI** | `asyncio` · `PyQt6` · `Bybit V5 API` · `Git` |


### How I Build

- **Fix first, abstract later:** Having repaired physical electronics, I look at heat, power, latency, and failure points before writing code.
- **Honest labels:** Every repo is clearly marked as working code, a lab prototype, or a conceptual spec—no vaporware.
- **Zero cloud dependency:** Everything is designed to run offline on local hardware you actually own.

### Licensing & Contact

* **Open-Source Software (`HitHand-Audio`, `bybit-hft-impulse-bot`):** Licensed under **MIT**.
* **Architectural Specifications & Design Fiction:** Licensed under **CC BY-NC-SA 4.0** (free for non-commercial study and prototyping with attribution; commercial deployment requires a separate agreement).
* **Contact:** Open an issue on any repository if you are working on low-latency audio DSP, local-first AI memory systems, or edge compute hardware.







